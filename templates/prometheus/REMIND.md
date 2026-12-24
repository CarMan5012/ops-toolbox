# Prometheus 告警规则存放方式

```text
templates/prometheus/
├── node（服务器基础资源）/
│   └── node-resource-alerts.yaml       # 节点 CPU、内存、磁盘容量、磁盘 I/O
├── storage（存储服务）/
│   ├── storage-nfs-capacity-alerts.yaml     # NFS 共享存储容量
│   └── storage-nfs-availability-alerts.yaml # NFS 服务端探测
├── middleware（中间件）/
│   └── README.md                            # 中间件规则目录说明
├── istio（服务网格）/
│   └── istio-gdbhsh-alerts.yaml         # Istio 入口与服务
├── monitoring（监控系统）/
│   └── monitoring-targets-alerts.yaml  # 采集目标健康
├── THRESHOLDS.md                       # 阈值和投产校准说明
└── REMIND.md                           # 本目录说明
```

节点资源使用一个 `PrometheusRule`（`metadata.name: node-resource-alerts`），在 `spec.groups` 下分为 CPU、内存、磁盘容量、磁盘 I/O 四组。NFS 容量与服务端探测分别使用独立的 `PrometheusRule`；Istio 和监控系统也各自独立，便于按监控对象维护。NFS Probe 清单只保留本地，不纳入版本库；部署探测告警前先确认目标集群已配置 Probe。

上线合并后的节点规则时，还要从集群删除原有的 `node-cpu-alerts`、`node-memory-alerts`、`node-disk-capacity-alerts`、`node-disk-io-alerts` 四个 `PrometheusRule` 对象。仅删除仓库里的旧 YAML 不会自动删除已部署的对象；新旧对象同时存在会产生重复告警。切换后核对 Prometheus Rules 页面中的规则组和告警状态。
