# Prometheus 告警规则目录结构

## 目录树

```text
prometheus-rules/
├── node/                         # 服务器基础资源
│   ├── node-cpu.yaml             # CPU 告警
│   ├── node-memory.yaml          # 内存告警
│   ├── node-disk-capacity.yaml   # 本地磁盘容量告警
│   ├── node-disk-io.yaml         # 本地磁盘 I/O 告警
│   ├── node-network.yaml         # 网络告警
│   └── node-system.yaml          # 系统状态告警
├── storage/                      # 存储服务
│   └── storage-nfs-capacity.yaml # NFS 容量告警
├── kubernetes/                   # 容器集群
│   ├── k8s-node.yaml             # 节点状态告警
│   ├── k8s-pod.yaml              # Pod 状态告警
│   ├── k8s-workload.yaml         # 工作负载告警
│   ├── k8s-pvc.yaml              # 持久化存储告警
│   ├── k8s-control-plane.yaml    # 控制平面告警
│   └── k8s-certificate.yaml      # 证书有效期告警
├── middleware/                   # 中间件
│   ├── middleware-nacos.yaml
│   ├── middleware-redis.yaml
│   ├── middleware-rabbitmq.yaml
│   ├── middleware-mysql.yaml
│   └── middleware-nginx.yaml
├── application/                  # 业务应用
│   ├── application-http.yaml     # HTTP 服务告警
│   ├── application-jvm.yaml      # JVM 告警
│   └── application-endpoint.yaml # 接口可用性告警
├── monitoring/                   # 监控系统自身
│   ├── monitoring-prometheus.yaml
│   ├── monitoring-alertmanager.yaml
│   ├── monitoring-exporter.yaml
│   └── monitoring-grafana.yaml
└── security/                     # 安全监控
    ├── security-ssl.yaml         # SSL 证书告警
    └── security-login.yaml       # 异常登录告警
```

## 维护约定

- 目录名、文件名不带数字前缀，按监控对象语义命名。
- 同一类监控对象优先放在同一个 YAML 文件中，分级告警使用相同 `alertname`、不同 `severity`。
- 新增规则前先确认归属目录，避免与已有规则重复。
- 部署前核对 `namespace`、`ruleSelector` 和 Alertmanager 抑制规则。
