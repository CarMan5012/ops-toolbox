# 告警阈值基线与校准

本地磁盘和 NFS 容量规则采用已确认的分级策略；其他资源阈值仍是没有线上历史数据时的初始基线。`critical` 用于需要值班人员及时处理的故障或迫近风险；`warning` 用于工作时间内排查和容量规划。投产前核对告警路由、抑制规则、业务 SLA 和设备类型。

## 当前规则阈值

下表的时间为条件需持续满足的 `for` 时间；“立即”表示不等待。所有 `rate`、`increase` 和预测条件的统计窗口均写在触发条件中。

### 节点 CPU（`node-cpu-alerts.yaml`）

| 指标 | warning | critical |
| --- | --- | --- |
| CPU 计算使用率 | 近 5 分钟 ≥85%，10m | 近 5 分钟 ≥95%，5m |
| 每逻辑 CPU 的 5 分钟平均负载 | ≥2，15m | — |
| CPU Steal 时间占比 | 近 5 分钟 ≥5%，10m | 近 5 分钟 ≥10%，5m |
| CPU 调度等待时间占比（PSI） | 近 5 分钟 ≥10%，10m | — |

### 本地磁盘容量（`node-disk-capacity-alerts.yaml`）

| 指标 | warning | critical |
| --- | --- | --- |
| 使用率 | ≥85%，5m | ≥95%，2m |
| 剩余空间 | <50 GiB 且使用率 ≥80%，5m | <20 GiB 且使用率 ≥90%，2m |
| 预计耗尽 | 使用率 ≥80%，按近 6 小时趋势预计 24 小时内耗尽，30m | 使用率 ≥85%，按近 6 小时趋势预计 4 小时内耗尽，10m |

### 本地磁盘 I/O（`node-disk-io-alerts.yaml`）

| 指标 | warning | critical |
| --- | --- | --- |
| I/O 利用率 | 近 5 分钟 ≥80%，且读或写平均延迟 ≥30ms、同方向请求数 ≥20；10m | 近 5 分钟 ≥95%，且读或写平均延迟 ≥100ms、同方向请求数 ≥20；5m |
| 平均读取延迟 | 近 5 分钟 ≥30ms 且读请求数 ≥20；5m | 近 5 分钟 ≥100ms 且读请求数 ≥20；2m |
| 平均写入延迟 | 近 5 分钟 ≥30ms 且写请求数 ≥20；5m | 近 5 分钟 ≥100ms 且写请求数 ≥20；2m |
| 平均 I/O 队列长度 | 近 5 分钟 >10，且读或写平均延迟 ≥30ms、同方向请求数 ≥20；15m | 近 5 分钟 >10，且读或写平均延迟 ≥100ms、同方向请求数 ≥20；5m |
| CPU iowait | 近 5 分钟 ≥10%，10m | — |

### 节点内存（`node-memory-alerts.yaml`）

| 指标 | warning | critical |
| --- | --- | --- |
| 物理内存使用率 | ≥85%，10m | ≥95%，3m |
| Swap 换出 | 近 5 分钟 ≥10 页/秒，且可用内存占比 <15%；10m | — |
| 主缺页 | 近 5 分钟 >500 次/秒，且可用内存占比 <15%；15m | — |
| OOM Kill | — | 近 10 分钟计数增加，立即 |
| 内存完全阻塞时间占比（PSI） | 近 5 分钟 ≥5%，10m | 近 5 分钟 ≥10%，5m |

### NFS 共享存储容量（`storage-nfs-capacity-alerts.yaml`）

| 指标 | warning | critical |
| --- | --- | --- |
| 使用率 | ≥85%，5m | ≥95%，2m |
| 剩余空间 | <100 GiB 且使用率 ≥80%，5m | <50 GiB 且使用率 ≥90%，2m |
| 预计耗尽 | 使用率 ≥80%，按近 6 小时趋势预计 24 小时内耗尽，30m | 使用率 ≥85%，按近 6 小时趋势预计 4 小时内耗尽，10m |

### 采集健康（`monitoring-targets-alerts.yaml`）

| 指标 | warning | critical |
| --- | --- | --- |
| 监控目标抓取失败 | `up == 0`，5m | — |
| Node Exporter 核心采集器失败 | `node_scrape_collector_success{collector=~"cpu|diskstats|filesystem|meminfo|vmstat"} == 0`，5m | — |

容量告警把使用率、剩余空间和耗尽预测拆成独立规则。预测规则使用近 6 小时 `node_filesystem_avail_bytes` 的线性趋势，仅作为独立提示；缺少足够历史样本时预测规则不会产生结果。批量写入、清理或挂载变化可能影响预测，应按实际增长趋势核实。`monitoring-targets-alerts.yaml` 对所有 `up == 0` 的抓取目标给出 warning，并监控核心 Node Exporter 采集器失败；若目标从服务发现中被删除，`up` 不再存在，需由目标清单或服务发现监控补充覆盖。

`pressure` 和 `mountstats` 是按环境启用的采集器，不纳入通用失败告警。生产查询显示部分外部节点的 `pressure` 采集状态为 0；这些节点的 CPU/内存 PSI 告警可能没有数据，需检查 `/proc/pressure`、Node Exporter 配置与运行日志。生产查询未发现 `node_mountstats_nfs_*` 指标，因此当前不部署 NFS I/O 告警；NFS 容量告警继续保留。

同一对象的 warning 与 critical 可同时成立。仓库不包含 Alertmanager 配置；投产时须在外部 Alertmanager 中按告警名及对象标签配置 critical 对 warning 的抑制，并核对磁盘利用率、延迟、队列告警的通知聚合。不要通过在 warning 表达式中提前排除 critical 条件来代替抑制，以免 critical 的 `for` 尚未满足时出现通知空档。

## 投产校准

1. 用至少一周、覆盖业务高峰的历史数据检查告警次数、持续时间、处置动作和漏报。
2. 按 HDD、SSD、云盘及业务类型分别校准本地磁盘 I/O 延迟和队列阈值。
3. 按卷大小和增长速度校准容量绝对空间门槛；检查大卷、小卷是否有漏报或误报。
4. 校验所有 PrometheusRule，并在接入的 Prometheus 和 Alertmanager 上验证规则状态、告警路由及 warning/critical 抑制。
