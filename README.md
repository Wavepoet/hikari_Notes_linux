# Linux 运维与云原生技术笔记

本目录收录 Linux 系统运维、云原生容器化、自动化部署、监控告警及分布式中间件的笔记。

---

# 目录

目录结构如下：

```text
Linux/
│
├── 容器技术/                            # 云原生核心技术
│   ├── docker/                          # Docker 基础架构、镜像构建与 Docker Compose
│   └── k8s/                             # Kubernetes 集群架构、Pod 生命周期、Service & Ingress
│
├── 自动化/                              # CI/CD 管道与配置管理
│   ├── Ansible.md                       # Playbook 编写、Roles 模块化与 Inventory 管理
│   ├── Jenkins.md                       # Jenkins 流水线配置、凭据管理与自动化构建
│   └── CI_CD.md                         # 持续集成/持续交付通用设计规范与最佳实践
│
├── 消息队列/                            # 分布式消息系统
│   └── kafka.md                         # Kafka 架构（Broker, Topic, Partition）、Producer/Consumer 优化
│
├── 监控服务/                            # 系统与业务监控
│   ├── prometheus/                      # Prometheus 架构、PromQL 查询、Exporter 部署与 Grafana 看板
│   └── zabbix安装(只看这个就行).md      # Zabbix Server/Agent 安装指南与模版配置
│
├── 存储服务/                            # 数据持久化与数据库
│   ├── NFS.md                           # 网络文件系统服务搭建、挂载与性能参数优化
│   └── 数据库/                          # 关系型与非关系型数据库运维与备份策略
│
├── 云/                                  # 云计算平台实践
│   └── AWS/                             # AWS 核心服务（EC2, S3, IAM, VPC 等）知识点
│
└── 其他/                                # 运维工具与常用配置
    ├── EPEL.md                          # CentOS/RHEL EPEL 软件源配置
    ├── JumpServer堡垒机.md               # 开源堡垒机部署与权限审计
    ├── bash-completion.md               # Linux 命令自动补全配置
    ├── mihomo内核安装及使用.md          # Mihomo (Clash) 代理内核服务化配置
    ├── sudo无密码.md                    # sudoers 免密提权最佳配置
    └── 宝塔面板.md                      # 宝塔面板部署与安全配置
```

---

