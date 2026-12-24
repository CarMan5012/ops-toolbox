# 告警阈值基线与校准

本地磁盘和 NFS 容量规则采用已确认的分级策略；其他资源阈值仍是没有线上历史数据时的初始基线。`critical` 用于需要值班人员及时处理的故障或迫近风险；`warning` 用于工作时间内排查和容量规划。投产前核对告警路由、抑制规则、业务 SLA 和设备类型。

## 当前规则阈值

下表的时间为条件需持续满足的 `for` 时间；“立即”表示不等待。所有 `rate`、`increase` 和预测条件的统计窗口均写在触发条件中。

节点 CPU、内存、本地磁盘容量和 I/O 规则统一存放在 `node（服务器基础资源）/node-resource-alerts.yaml`，按资源类型分为 4 个规则组。

### 节点 CPU

| 指标 | warning | critical |
| --- | --- | --- |
| CPU 计算使用率 | 近 5 分钟 ≥85%，10m | 近 5 分钟 ≥95%，5m |
| CPU Steal 时间占比 | — | 近 5 分钟 ≥10%，5m |

节点 CPU 保留 3 条规则：计算使用率 warning/critical、Steal critical。平均负载和 Steal 5% 可作为排查指标。Steal 告警主要适用于虚拟化节点。

### 本地磁盘容量

| 指标 | warning | critical |
| --- | --- | --- |
| 使用率 | ≥85%，5m | ≥95%，2m |
| 剩余空间 | — | <20 GiB 且使用率 ≥90%，2m |
| 预计耗尽 | 使用率 ≥85%，按近 6 小时趋势预计 4 小时内耗尽，10m | — |

本地磁盘容量保留 4 条规则：使用率 warning/critical、剩余空间 critical、预计耗尽 warning。预计耗尽使用近 6 小时可用空间的线性趋势。批量写入或清理会改变预测结果，处理前应核对实际增长趋势；预测告警按普通预警路由。同一磁盘可能同时触发多条规则，投产时应在 Alertmanager 按节点、设备和挂载点聚合通知，并让该磁盘的 critical 抑制 warning。仓库不包含 Alertmanager 配置，这部分需在线上配置中核对。

### 本地磁盘 I/O

| 指标 | warning | critical |
| --- | --- | --- |
| 平均读取延迟 | 近 5 分钟 ≥50ms 且读请求数 ≥20；10m | 近 5 分钟 ≥100ms 且读请求数 ≥20；2m |
| 平均写入延迟 | 近 5 分钟 ≥30ms 且写请求数 ≥20；5m | 近 5 分钟 ≥100ms 且写请求数 ≥20；2m |

本地磁盘 I/O 保留 4 条读写延迟规则，告警计算排除 `dm-*`、`sr*`、`fd*`、`loop*`、`ram*` 设备，原始指标仍保留。现有节点已确认过滤后仍有磁盘读指标；新增多路径等特殊存储节点时需重新核对覆盖范围。I/O 利用率、队列长度和 CPU iowait 可作为排查指标，不再单独告警。CPU iowait 是节点级指标，不能据此确定具体磁盘；读写延迟阈值应按 HDD、SSD、云盘及业务类型分别校准。

### 节点内存

| 指标 | warning | critical |
| --- | --- | --- |
| 物理内存使用率 | ≥85%，10m | ≥95%，3m |
| OOM Kill | — | 近 10 分钟计数增加，立即 |

节点内存保留 3 条规则：物理内存使用率 warning/critical、OOM Kill critical。Swap 换出和主缺页可作为排查指标在看板中观察，不再单独告警。OOM Kill 的近 10 分钟计数增量由 `increase` 估算，可能出现小数。

### NFS 共享存储容量（`storage-nfs-capacity-alerts.yaml`）

| 指标 | warning | critical |
| --- | --- | --- |
| 使用率 | ≥85%，5m | ≥95%，2m |
| 剩余空间 | — | <50 GiB 且使用率 ≥90%，2m |
| 预计耗尽 | 使用率 ≥80%，按近 6 小时趋势预计 24 小时内耗尽，30m | — |

NFS 容量保留 4 条规则：使用率 warning/critical、剩余空间 critical、预计耗尽 warning。预计耗尽使用近 6 小时可用空间的线性趋势。批量写入或清理会改变预测结果，处理前应核对实际增长趋势；预测告警按普通预警路由。

NFS 告警通知只展示共享地址、使用率或剩余空间及触发条件。排查时，先用告警中的共享地址在 Prometheus 查询挂载节点及实际挂载点：

```promql
count by (cluster, job, instance, mountpoint) (
  node_filesystem_size_bytes{fstype=~"nfs|nfs4", device="<告警中的 NFS 共享地址>"}
)
```

在查询结果对应的节点上，用 `df -hT <实际挂载点>` 核对容量。需要定位空间增长时，优先查看存储端的容量与目录统计；对大型共享运行 `du` 可能遍历大量文件，应按需安排。

### NFS 服务端探测（`storage-nfs-availability-alerts.yaml`）

| 指标 | warning | critical |
| --- | --- | --- |
| TCP/2049 探测失败 | — | 连续 2m |
| 探测采集异常 | 连续 5m | — |

探测目标由集群内 `monitoring/nfs-server-tcp` Probe 提供。Probe 清单仅保留本地；部署本告警规则前须确认生产集群已存在该 Probe 且 `probe_success` 有数据。告警规则按 `job` 匹配，后续更换 IP 或增加目标只需更新 Probe。若从 Probe 中删除单个目标且其他目标仍在，Prometheus 无法仅凭现有时间序列判断这是意外遗漏；需要另有目标清单才能对此告警。TCP 探测只验证端口连接，不能证明 NFS 读写正常。

### 采集健康（`monitoring-targets-alerts.yaml`）

| 指标 | warning | critical |
| --- | --- | --- |
| 监控目标抓取失败 | `up == 0`，5m | — |
| Node Exporter 核心采集器失败 | `node_scrape_collector_success{collector=~"cpu|diskstats|filesystem|meminfo|vmstat"} == 0`，5m | — |

### Istio 服务网格（`istio-gdbhsh-alerts.yaml`）

范围为 `gdbhsh`。入口流量指 `istio-ingressgateway` 直达该命名空间目标工作负载的请求；`front`、`h5mall`、`api-gateway` 等都按实际 `destination_workload` 分别统计，新服务无需修改规则。内部 5xx 规则统计发往 `gdbhsh`、且 `source_workload!="istio-ingressgateway"` 的请求；来源命名空间不限，也可能包含 `unknown` 来源。Gateway 的域名和路径未成为默认 Istio 指标标签，规则不按域名或 URL 路径区分。

| 指标 | warning | critical |
| --- | --- | --- |
| 入口目标服务 5xx 比例 | — | 近 5 分钟 >5%，至少 50 次请求和 10 次 5xx；10m |
| 内部目标服务 5xx 比例 | 近 10 分钟 >10%，至少 30 次请求和 5 次 5xx；10m | — |
| 入口目标服务 P95 延迟 | 近 5 分钟 >3000ms，且至少 50 次请求；10m；排除 `web-socket` | — |
| 入口目标服务流量突增 | 近 5 分钟 ≥6000 次请求，且超过此前 1 小时每 5 分钟平均请求量的 4 倍；5m | — |
| 入口目标服务 404 异常激增 | 近 5 分钟 ≥100 次 404，且占入口请求 >30%；10m | — |
| 入口目标服务 429 响应激增 | 近 5 分钟 ≥50 次 429，且占入口请求 >5%；5m | — |
| 入口网关转发异常 | 已识别目标服务为 `gdbhsh`、近 5 分钟带 `response_flags` 的 5xx ≥10 次且占该服务入口请求 >5%；5m | — |
| gdbhsh 的 Istio Proxy 采集目标全部消失 | `absent(up{job="monitoring/istio-proxy-metrics",namespace="gdbhsh"})`；10m | — |

`istio_requests_total` 的 `reporter="destination"` 和 `destination_workload_namespace="gdbhsh"` 已在生产查询中出现；入口来源 `source_workload="istio-ingressgateway"` 已在 `api-gateway` 的 sidecar 指标中出现。生产查询已确认 `istio_request_duration_milliseconds_bucket{reporter="destination",destination_workload_namespace="gdbhsh"}` 存在，截图当时返回 36660 条时间序列；该数值不是请求量。入口来源的单次 5 分钟 P95 截图显示 `api-gateway` 约 847ms、`h5mall` 约 89ms、`front` 约 1.3ms；`hshright-gateway`、`merchant-admin`、`rightsgrid` 返回 `NaN`，当时没有可计算的 P95，需结合请求量确认原因。当前 3000ms 是统一的保守告警线，对前端服务较宽松；应按至少一周的业务高峰数据校准服务类型阈值。流量突增规则仅提示异常，不能仅凭请求量判定攻击；正常促销或发布也可能触发。该规则需要至少一小时的历史数据作为基线，当前 6000 次/5m 和 4 倍阈值仍需按业务流量校准。低于请求量门槛的服务不会触发比例告警；单个采集目标 `up == 0` 继续由 `monitoring-targets-alerts.yaml` 负责。网关自身产生、未转发到 gdbhsh sidecar 的错误无法被这些目标侧规则统计。不配置外部域名探测。

404 和 429 阈值为初始值，需按各服务正常响应码分布校准；这两条规则判断的是当前窗口的次数和占比，并未与历史基线比较。如果限流发生在前置 WAF，目标侧指标不会出现相应 429。生产查询已观察到入口网关的 `reporter="source"`、`destination_service_namespace="gdbhsh"` 和 `response_flags` 组合，其中有 `DC`、`URX` 等标记；当时近 1 小时符合条件的 5xx 增量为 0，尚未实测该告警触发。无路由且目的服务未知的请求无法归属 `gdbhsh`，需要网关访问日志。按 IP、URL 路径或登录行为识别攻击还需日志平台、WAF 或业务事件指标；当前仓库没有可用的日志告警数据源，不应在 PrometheusRule 中引用不存在的指标。403 在生产中有正常返回，目前不新增通用 403 告警。

## 通用说明

容量告警把使用率、剩余空间和耗尽预测拆成独立规则。预测规则使用近 6 小时 `node_filesystem_avail_bytes` 的线性趋势，仅作为独立提示；缺少足够历史样本时预测规则不会产生结果。批量写入、清理或挂载变化可能影响预测，应按实际增长趋势核实。`monitoring-targets-alerts.yaml` 对所有 `up == 0` 的抓取目标给出 warning，并监控核心 Node Exporter 采集器失败；若目标从服务发现中被删除，`up` 不再存在，需由目标清单或服务发现监控补充覆盖。

`pressure` 和 `mountstats` 是按环境启用的采集器，不纳入通用失败告警。生产查询未发现任何 `node_pressure_*` 指标，因此当前不配置 CPU/内存 PSI 告警；后续打通采集后可重新评估。生产查询也未发现 `node_mountstats_nfs_*` 指标，因此当前不部署 NFS I/O 告警；NFS 容量告警继续保留。

同一对象的 warning 与 critical 可同时成立。仓库不包含 Alertmanager 配置；投产时须在外部 Alertmanager 中按告警名及对象标签配置 critical 对 warning 的抑制，并核对磁盘读写延迟告警的通知聚合。不要通过在 warning 表达式中提前排除 critical 条件来代替抑制，以免 critical 的 `for` 尚未满足时出现通知空档。

## 投产校准

1. 用至少一周、覆盖业务高峰的历史数据检查告警次数、持续时间、处置动作和漏报。
2. 按 HDD、SSD、云盘及业务类型分别校准本地磁盘 I/O 延迟阈值。
3. 按卷大小和增长速度校准容量绝对空间门槛；检查大卷、小卷是否有漏报或误报。
4. 校验所有 PrometheusRule，并在接入的 Prometheus 和 Alertmanager 上验证规则状态、告警路由及 warning/critical 抑制。
