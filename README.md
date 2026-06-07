# Kiro 新版本域名解析问题 — 根因分析与解决方案

> **适用场景**：企业内网通过 AWS PrivateLink 接入 Kiro/Amazon Q，升级 Kiro IDE 至 0.12.x 后无法选择 Claude 模型。

---

## 问题现象

Kiro IDE 升级至最新版本（0.12.292+）后，**无法正常选择 Claude 模型**。旧版本仍可正常使用。

![image-20260607084558294](./assets/image-20260607084558294.png)

![image-20260607084511761](./assets/image-20260607084511761.png)

## 根因说明

AWS 将 Q Developer / Kiro 的服务端点从旧域名迁移至新域名：

| 变更项 | 旧域名（仍有效） | 新域名（新增） |
|--------|------------------|----------------|
| 服务 API | `q.us-east-1.amazonaws.com` | `runtime.us-east-1.kiro.dev` |
| 配置管理 | `q.us-east-1.amazonaws.com` | `management.us-east-1.kiro.dev` |
| 遥测数据 | `q.us-east-1.amazonaws.com` | `telemetry.us-east-1.kiro.dev` |

**企业内网现状**：
- 旧域名已通过集团 DNS 条件转发 → R53 Inbound Endpoint → PrivateLink 正常工作
- 新域名 `*.kiro.dev` **未在集团 DNS 中配置转发规则**，导致解析走公网失败

## 流程对比图

```mermaid
flowchart LR
    subgraph 正常["✅ 旧域名（已配置 - 正常工作）"]
        direction LR
        A1["Kiro IDE"] -->|"q.us-east-1.amazonaws.com"| B1["集团 DNS"]
        B1 -->|"条件转发"| C1["R53 Inbound EP"]
        C1 -->|"PHZ 解析"| D1["PrivateLink ENI"]
        D1 -->|"私有通道"| E1["AWS Kiro 后端"]
    end

    subgraph 异常["❌ 新域名（未配置 - 解析失败）"]
        direction LR
        A2["Kiro IDE"] -->|"runtime.us-east-1.kiro.dev"| B2["集团 DNS"]
        B2 -->|"无匹配规则<br/>走公网递归"| C2["公网 DNS"]
        C2 -->|"返回公网 IP"| D2["被防火墙拦截"]
        D2 -.-x|"连接超时"| E2["无法到达 AWS"]
    end

    style 正常 fill:#e8f5e9,stroke:#4CAF50
    style 异常 fill:#ffebee,stroke:#f44336
```

## 根因总结

```mermaid
graph TD
    ROOT["🔴 根因：集团 DNS 缺少 *.kiro.dev 条件转发规则"]
    
    ROOT --> EFFECT1["新域名解析走公网递归"]
    EFFECT1 --> EFFECT2["返回公网 IP 地址"]
    EFFECT2 --> EFFECT3["内网防火墙拦截出站流量"]
    EFFECT3 --> RESULT["Kiro IDE 无法连接服务端 → 无法选择模型"]
    
    style ROOT fill:#ff5252,color:#fff
    style RESULT fill:#ff8a80
```

---

## 解决方案

### 方案一：临时 Workaround（Hosts 文件修改）

适合**单机验证**，详见 → [docs/hosts-workaround.md](docs/hosts-workaround.md)

### 方案二：正式方案（集团 DNS 条件转发）

适合**全网推广**，详见 → [docs/dns-forwarding-solution.md](docs/dns-forwarding-solution.md)

### 方案对比

```mermaid
graph LR
    subgraph WA["⚡ Workaround<br/>（临时方案）"]
        WA1["修改本机 hosts 文件"]
        WA2["仅限单机验证"]
        WA3["无需集团网络参与"]
    end
    
    subgraph FORMAL["🏆 正式方案<br/>（集团 DNS 转发）"]
        F1["集团 DNS 新增条件转发"]
        F2["全网自动生效"]
        F3["需集团网络配合"]
    end
    
    WA -->|"验证通过后<br/>推进正式方案"| FORMAL
    
    style WA fill:#fff3e0,stroke:#FF9800
    style FORMAL fill:#e8f5e9,stroke:#4CAF50
```

| 维度 | Hosts 修改（Workaround） | DNS 条件转发（正式方案） |
|------|--------------------------|--------------------------| 
| 生效范围 | 单机 | 全网所有终端 |
| 维护成本 | 高（逐机配置） | 低（一次配置永久生效） |
| 高可用 | ❌ 单 IP 无冗余 | ✅ 双 Inbound EP 自动容错 |
| 适合阶段 | PoC / 测试验证 | 生产环境推广 |

---

## 参考文档

- 📖 [Kiro VPC Endpoints 官方文档](https://kiro.dev/docs/privacy-and-security/vpc-endpoints/)
- 📖 [AWS VPC Endpoint Private DNS](https://docs.aws.amazon.com/vpc/latest/privatelink/manage-dns-names.html)
- 📖 [Traceroute 网络连通性测试指南](docs/traceroute-test-guide.md)

---

## 项目结构

```
kiro-endpoint-dns-guide/
├── README.md                          ← 本文件（根因分析总览）
└── docs/
    ├── traceroute-test-guide.md       ← 网络连通性测试指南
    ├── hosts-workaround.md            ← Hosts 临时修复指南
    ├── dns-forwarding-solution.md     ← DNS 条件转发正式方案
    └── privatelink-architecture.md    ← PrivateLink 复用架构说明
```

---

*文档版本: v1.0 | 日期: 2026-06-05*
