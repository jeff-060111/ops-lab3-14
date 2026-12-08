# Part 2、选做 O2/O3：云服务器现场演示指令

本手册在本地终端连接 `ssh web2-server` 后执行。云服务器仓库为 `/root/lab3`，当前登录用户为 `root`，因此以下服务器内命令不加 `sudo`。**每段 Bash 代码都在云服务器的 Bash 终端执行，不在本地 PowerShell 执行。**

## 0. 时间与当前状态

2026-12-03 检查时，服务器提交为 `a06d03c`，Prometheus 和 `lbd` 已启动；`scaler` 正在以任务 C 的固定 3 台配置运行，8101～8103 均就绪；没有发现正在运行的 `loadgen`。`node_exporter` 尚未运行。当前有任务 C 的未跟踪手动实验目录，以下命令不删除它们。

正式曲线每轮 **630 秒**。B1～B3、O2 两轮、O3 四轮合计十轮，单压测时间 **105 分钟**，加上 B0 两次、实例预热和切换，完整重做应预留 **约两小时以上**。如果答辩时间较短，按第 8 节展示已有原始结果，并现场重跑其中一轮；其余命令用于回答“如何从头复现”。新运行目录一律带 `TAG`，不覆盖已有证据。

## 1. 打开三个终端，检查与切换环境

本地打开三个终端，各执行一次：

```bash
ssh -t web2-server
cd /root/lab3
export PATH=/usr/local/go/bin:$PATH
```

终端 A 用于环境和服务；终端 B 前台运行 `scaler`；终端 C 运行压测和查看结果。先在终端 A 检查：

```bash
pwd
git status --short --branch
go version
stat -fc %T /sys/fs/cgroup
cat /sys/fs/cgroup/cgroup.controllers
nproc
findmnt -T data -o TARGET,SOURCE,FSTYPE
command -v iostat
pgrep -af '^bin/loadgen ' || true
curl -fsS http://127.0.0.1:9090/-/ready
curl -fsS http://127.0.0.1:8090/config
curl -fsS http://127.0.0.1:8091/config
```

预期为 Go 1.26.9、`cgroup2fs`、4 个逻辑核，`data` 在 `/dev/vda1` 的 ext4 上。停止旧 `scaler` **前确认没有正在进行的压测**。终端 A 执行：

```bash
old_scaler=$(pgrep -f '^bin/scaler ' | head -n 1)
if [ -n "$old_scaler" ]; then
  kill -INT "$old_scaler"
  while kill -0 "$old_scaler" 2>/dev/null; do sleep 1; done
fi
curl -fsS http://127.0.0.1:8090/backends
systemctl list-units --type=service --state=running 'lab3-inst-*' --no-pager
```

旧 `scaler` 收到 SIGINT 后会停止自己创建的实例。确认 8091 无监听、旧实例不再运行，然后归档累计实例和决策日志，避免历史实例影响本次“实例·分钟”统计：

```bash
archive="data/demo-archive-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$archive"
for f in instances.csv decisions.csv; do
  if [ -f "data/$f" ]; then mv "data/$f" "$archive/$f"; fi
done
echo "旧事件已归档到 $archive"
make build test
```

**只在第一次启动本次演示前归档一次；各轮之间不要清空事件文件。** 保留运行中的 `lbd` 和 Prometheus。如果某项没有运行，在终端 A 用相应命令补启动；已经运行的服务不要再启动第二份：

```bash
# 仅在 8080/8090 无监听时启动 lbd
nohup taskset -c 0-1 bin/lbd > data/lbd-demo.log 2>&1 </dev/null &

# 仅在 9090 无监听时启动 Prometheus
nohup taskset -c 0-1 tools/prometheus \
  --config.file=deploy/prometheus.yml \
  --storage.tsdb.path=/dev/shm/lab3-prom \
  --web.listen-address=127.0.0.1:9090 \
  > data/prometheus-demo.log 2>&1 </dev/null &

curl -fsS http://127.0.0.1:9090/-/ready
curl -fsS http://127.0.0.1:8090/config
```

本机 `node_exporter` 当前未运行；若 9100 无监听，在终端 A 启动它，供 Prometheus 采集磁盘等资源指标：

```bash
nohup taskset -c 0-1 tools/node_exporter \
  --web.listen-address=127.0.0.1:9100 \
  > data/node_exporter-demo.log 2>&1 </dev/null &
curl -fsS http://127.0.0.1:9100/metrics > /dev/null
```

终端 C 定义共同变量和就绪检查函数。每次重新登录都要重新定义：

```bash
cd /root/lab3
export GEN_CPUS=0 SLO=0.2
TAG="defense-$(date +%Y%m%d-%H%M%S)"
B_PLAN=$(scripts/plan.sh 32 320)
CPU='avg(rate(cgroup_cpu_usage_seconds_total{job="instances"}[15s])) / ${quota}'
QPS='sum(rate(lb_requests_total{backend!="none"}[15s])) / count(up{job="instances"} == 1)'
printf 'TAG=%s\nB_PLAN=%s\n' "$TAG" "$B_PLAN"

wait_up() {
  local expected=$1 n
  while :; do
    n=$(curl -fsS http://127.0.0.1:8090/backends |
      python3 -c 'import json,sys; print(sum(x["up"] for x in json.load(sys.stdin)))') || return 1
    printf '就绪实例 %s/%s\n' "$n" "$expected"
    [ "$n" -eq "$expected" ] && return 0
    sleep 2
  done
}
```

以后每轮遵守同一规则：**终端 B 前台启动指定 `scaler` → 终端 C 执行 `wait_up N` → 终端 C 跑压测 → 查 `summary.md` → 回到终端 B 按 Ctrl-C，等其停止实例后再启动下一轮。** 不要在负载仍运行时停止 `scaler`。终端 B 首次运行前也要 `cd /root/lab3`。

## 2. B0：单实例容量标定

终端 B：

```bash
taskset -c 0-1 bin/scaler -mode fixed -replicas 1 -quota 25 -cpus 2
```

终端 C：

```bash
wait_up 1
scripts/run3.sh "$TAG-b0-one" \
  -url http://127.0.0.1:8080/api/courses/1 \
  -rates 20,40,60,80,100 -step 20s
scripts/table.sh "runs/$TAG-b0-one" ok_rps error_rate p99_ms lag_p99_ms

scripts/run3.sh "$TAG-b0-cap" \
  -url http://127.0.0.1:8080/api/courses/1 \
  -rates 110,120,130,140,150 -step 20s
scripts/table.sh "runs/$TAG-b0-cap" ok_rps error_rate p99_ms lag_p99_ms
```

历史数据中首次出错前最高无错误成功吞吐是 113.7/s，容量线 `C=0.7×113.7≈79.6/s`；据此取峰值 320/s、平时 32/s。本手册固定使用这组历史参数，以便和已有运行对照；现场 B0 重跑用于核对环境，数值可能略有波动。如果差异明显，应重新计算 `C`、峰值和平时速率，并对后续全部 B/O2 轮次统一使用新计划，同时记录与历史数据不再是同一负载。结束后在终端 B 按 Ctrl-C。

## 3. Part 2：B1、B2-CPU、B2-QPS、B3

**B1 固定四台。** 终端 B：

```bash
taskset -c 0-1 bin/scaler -mode fixed -replicas 4 -quota 25 -cpus 2
```

终端 C：

```bash
wait_up 4
scripts/run3.sh "$TAG-b1" -url http://127.0.0.1:8080/api/courses/1 -plan "$B_PLAN"
cat "runs/$TAG-b1/summary.md"
```

终端 B 按 Ctrl-C，等待实例全部停止。

**B2-CPU，目标为 CPU 配额利用率 0.7。** 终端 B 需单独定义变量，因为终端 C 的变量不会跨 SSH 会话：

```bash
CPU='avg(rate(cgroup_cpu_usage_seconds_total{job="instances"}[15s])) / ${quota}'
taskset -c 0-1 bin/scaler -mode reactive -min 2 -max 4 \
  -target 0.7 -sync 15s -quota 25 -cpus 2 -signal "$CPU"
```

终端 C：

```bash
wait_up 2
scripts/run3.sh "$TAG-b2-cpu" -url http://127.0.0.1:8080/api/courses/1 -plan "$B_PLAN"
cat "runs/$TAG-b2-cpu/summary.md"
```

展示首次 `create`、新实例 `created/started/ready`、缺口与 `lbd` 的 `down/up`。终端 B 按 Ctrl-C。

**B2-QPS，目标为 B0 的 79.6 请求/秒/实例。** 终端 B：

```bash
QPS='sum(rate(lb_requests_total{backend!="none"}[15s])) / count(up{job="instances"} == 1)'
taskset -c 0-1 bin/scaler -mode reactive -min 2 -max 4 \
  -target 79.6 -sync 15s -quota 25 -cpus 2 -signal "$QPS"
```

终端 C：

```bash
wait_up 2
scripts/run3.sh "$TAG-b2-qps" -url http://127.0.0.1:8080/api/courses/1 -plan "$B_PLAN"
cat "runs/$TAG-b2-qps/summary.md"
```

本手册保持 `-target 79.6` 与固定的 `B_PLAN` 配套；若按上一节决定重新标定，则这两者和后续 O2 的到达曲线都须一起更新。终端 B 按 Ctrl-C。

**B3 定时预热加 CPU 信号。** 终端 B：

```bash
CPU='avg(rate(cgroup_cpu_usage_seconds_total{job="instances"}[15s])) / ${quota}'
taskset -c 0-1 bin/scaler -mode reactive -min 2 -max 4 \
  -target 0.7 -sync 15s -quota 25 -cpus 2 \
  -schedule '+20s=4,+480s=2' -signal "$CPU"
```

终端 C：

```bash
wait_up 2
scripts/run3.sh "$TAG-b3" -url http://127.0.0.1:8080/api/courses/1 -plan "$B_PLAN"
cat "runs/$TAG-b3/summary.md"
```

**不要在开跑前等四台：** 定时表从 `run3.sh` 写入负载开始时刻算起；开跑前应只有初始两台就绪。观察第 20 秒后的决策何时创建两台、是否在第 120 秒爬升前就绪。终端 B 按 Ctrl-C。

四轮汇总：

```bash
for n in b1 b2-cpu b2-qps b3; do
  echo "===== $TAG-$n ====="
  scripts/table.sh "runs/$TAG-$n" ok_rps error_rate p99_ms timeout codes lag_p99_ms
  sed -n '1,18p' "runs/$TAG-$n/summary.md"
done
```

## 4. 选做 O2：先无节点等待，后开启节点等待

两轮沿用 B2-CPU 信号与完全相同的 `B_PLAN`。尽管 B2-CPU 已跑过，O2 仍单独做一轮无等待对照，便于保持本次两组相邻且条件一致。

**O2 对照。** 终端 B：

```bash
CPU='avg(rate(cgroup_cpu_usage_seconds_total{job="instances"}[15s])) / ${quota}'
taskset -c 0-1 bin/scaler -mode reactive -min 2 -max 4 \
  -target 0.7 -sync 15s -quota 25 -cpus 2 -signal "$CPU"
```

终端 C：

```bash
wait_up 2
scripts/run3.sh "$TAG-o2-base" -url http://127.0.0.1:8080/api/courses/1 -plan "$B_PLAN"
cat "runs/$TAG-o2-base/summary.md"
```

终端 B 按 Ctrl-C。**O2 等节点。** 终端 B：

```bash
taskset -c 0-1 bin/scaler -mode reactive -min 2 -max 4 \
  -target 0.7 -sync 15s -quota 25 -cpus 2 -signal "$CPU" \
  -wait-node -node-slots 2 -node-delay 240s
```

终端 C：

```bash
wait_up 2
scripts/run3.sh "$TAG-o2-wait" -url http://127.0.0.1:8080/api/courses/1 -plan "$B_PLAN"
cat "runs/$TAG-o2-wait/summary.md"
scripts/table.sh "runs/$TAG-o2-wait" ok_rps error_rate p99_ms timeout codes
```

重点展示 `summary.md` 的 `创建 → 节点可用 → 启动 → 就绪` 四列、`instances.csv` 中第 3/4 台共享的 `node-ready` 时刻，以及 `timeline.csv` 的缺口。历史实测为无等待缺口 102 秒、等节点 336 秒；本轮不能预设必然得到相同数字。终端 B 按 Ctrl-C。

## 5. 选做 O3：`POST /api/enroll`，逐笔 `fsync`

终端 C 设置写负载。这里选择历史 **1400/s** 的 630 秒曲线：固定两台在该曲线下未发生 OOM，但持续峰值仍违反 SLO；固定四台无缺口。`scripts/run_o3.sh` 会同时保存 `iostat.log` 与每台实例末次指标。

```bash
export O3_PLAN=$(scripts/plan.sh 150 1400)
export O3_DISK=vda
printf '%s\n' "$O3_PLAN"
findmnt -T data -o TARGET,SOURCE,FSTYPE
```

**固定两台。** 终端 B：

```bash
taskset -c 0-1 bin/scaler -mode fixed -replicas 2 \
  -quota 25 -cpus 2 -memory 512M \
  -args '-warmup 60s -work 1000000 -sync each'
```

终端 C：

```bash
wait_up 2
scripts/run_o3.sh "$TAG-o3-fixed2"
cat "runs/$TAG-o3-fixed2/summary.md"
```

终端 B 按 Ctrl-C。**固定四台。** 终端 B：

```bash
taskset -c 0-1 bin/scaler -mode fixed -replicas 4 \
  -quota 25 -cpus 2 -memory 512M \
  -args '-warmup 60s -work 1000000 -sync each'
```

终端 C：

```bash
wait_up 4
scripts/run_o3.sh "$TAG-o3-fixed4"
cat "runs/$TAG-o3-fixed4/summary.md"
```

终端 B 按 Ctrl-C。**CPU 反应式。** 终端 B：

```bash
CPU='avg(rate(cgroup_cpu_usage_seconds_total{job="instances"}[15s])) / ${quota}'
taskset -c 0-1 bin/scaler -mode reactive -min 2 -max 4 \
  -target 0.7 -sync 15s -quota 25 -cpus 2 -memory 512M \
  -args '-warmup 60s -work 1000000 -sync each' -signal "$CPU"
```

终端 C：

```bash
wait_up 2
scripts/run_o3.sh "$TAG-o3-cpu"
cat "runs/$TAG-o3-cpu/summary.md"
```

终端 B 按 Ctrl-C。**QPS 反应式补充对照。** 阈值 420/s/实例来自短时写负载标定，是探索值，并非已测得的长时稳定容量。终端 B：

```bash
QPS='sum(rate(lb_requests_total{backend!="none"}[15s])) / count(up{job="instances"} == 1)'
taskset -c 0-1 bin/scaler -mode reactive -min 2 -max 4 \
  -target 420 -sync 15s -quota 25 -cpus 2 -memory 512M \
  -args '-warmup 60s -work 1000000 -sync each' -signal "$QPS"
```

终端 C：

```bash
wait_up 2
scripts/run_o3.sh "$TAG-o3-qps"
cat "runs/$TAG-o3-qps/summary.md"
```

四轮均**不要** 传 `-wait-node`。检查结果：

```bash
for n in o3-fixed2 o3-fixed4 o3-cpu o3-qps; do
  echo "===== $TAG-$n ====="
  scripts/table.sh "runs/$TAG-$n" ok_rps error_rate p99_ms timeout codes slo_good
  sed -n '1,18p' "runs/$TAG-$n/summary.md"
done
grep -E 'enroll_commits_total|enroll_fsync_duration_seconds_count' \
  "runs/$TAG-o3-fixed4"/inst-*-metrics-end.txt
sed -n '1,18p' "runs/$TAG-o3-fixed4/iostat.log"
```

答辩表述：`ok_rps` 是客户端**收到成功确认** 的速率；超时请求可能稍后仍提交。四台改善本次写负载的确认吞吐；CPU 信号可能因等待刷盘而不触发扩容；本次没有证据表明共享磁盘已成为瓶颈。

## 6. 每轮最重要的核对命令

以下以 B2-CPU 为例，均在终端 C；其他轮次只需改 `dir`：

```bash
dir="runs/$TAG-b2-cpu"
cat "$dir/meta.txt"              # 版本、命令、scaler 与 lbd 配置
cat "$dir/summary.md"            # 缺口、实例·分钟和有动作的决策
head -n 4 "$dir/steps.csv"       # 阶段目标、成功吞吐、p99、错误
head -n 12 "$dir/decisions.csv"  # signal/current/ready/computed/desired/action
head -n 15 "$dir/instances.csv"  # created/node-ready/started/ready
head -n 12 "$dir/lbd-events.csv" # 后端上下线与健康检查
```

`lbd-metrics-end.txt` 是从 `lbd` 启动起的累计值，不一定只覆盖本轮；优先用 `steps.csv` 和本轮 `summary.md` 汇报客户端结果。每轮的 `meta.txt` 中若显示“未提交的改动”，应口头说明；历史目录不因现场新运行而改变。

## 7. 演示结束

终端 B 在最后一轮结束后按 Ctrl-C；等待 `scaler` 停掉自己的实例。保留 `runs/$TAG-*` 和 `data/demo-archive-*`，不要覆盖或删除历史目录。检查：

```bash
curl -fsS http://127.0.0.1:8090/backends
systemctl list-units --type=service --state=running 'lab3-inst-*' --no-pager
git status --short
```

## 8. 答辩时间短时：现场展示历史数据的顺序

以下只读命令不依赖正在运行的 `scaler`，可在终端 C 使用，约几分钟即可讲完整个机制：

```bash
cd /root/lab3
scripts/table.sh runs/b0-cap-110-150 ok_rps error_rate p99_ms
for n in b1-fixed-rerun b2-cpu b2-qps b3-sched; do
  echo "===== $n ====="
  sed -n '1,18p' "runs/$n/summary.md"
done
cat runs/b2-cpu/summary.md
cat runs/b3-sched/summary.md
cat runs/o2-base/summary.md
cat runs/o2-node-wait/summary.md
for n in o3-fixed2-p1400 o3-fixed4-p1400 o3-reactive-cpu-p1400 o3-reactive-qps-p1400; do
  echo "===== $n ====="
  scripts/table.sh "runs/$n" ok_rps error_rate p99_ms slo_good
  sed -n '1,18p' "runs/$n/summary.md"
done
```

历史对照数字和边界条件分别见 `LAB3.md` 第 3、9、10 节；现场新运行只与其**方向和机制** 对照，随机到达与共享主机状态可能使具体数值波动。
