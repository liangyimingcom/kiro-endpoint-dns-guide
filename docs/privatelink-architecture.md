# Kiro 私有 DNS 解析架构 — 复用 Amazon Q PrivateLink 通道

## 概述

Kiro 的 3 个新域名（`runtime`、`management`、`telemetry`）通过复用已有的 Amazon Q VPC Interface Endpoint (PrivateLink) 实现私有访问。客户只需在本地 DNS 添加一条条件转发规则即可完成接入。

---

## 架构图

```mermaid
flowchart TD
    subgraph OnPrem["🏢 客户本地网络 (On-Premises)"]
        DEV["👨💻 开发者终端 / Kiro IDE"]
        DNS_LOCAL["🖥️ 本地 DNS 服务器"]
        
        subgraph FWD_RULES["📋 条件转发规则"]
            R1["*.amazonaws.com → Inbound EP"]
            R2["*.kiro.dev → Inbound EP (新增)"]
        end
    end

    subgraph AWS_VPC["☁️ AWS VPC"]
        subgraph R53["Route 53 Resolver"]
            INBOUND["🔵 Inbound Endpoint<br/>(已有，复用)"]
        end
        
        VPC_DNS["VPC DNS"]
        
        subgraph PHZ["📂 Private Hosted Zone"]
            REC1["q.us-east-1.amazonaws.com → ENI IP"]
            REC2["runtime.us-east-1.kiro.dev → ENI IP"]
            REC3["management.us-east-1.kiro.dev → ENI IP"]
            REC4["telemetry.us-east-1.kiro.dev → ENI IP"]
        end
        
        subgraph VPCE["🔗 VPC Interface Endpoint (PrivateLink)"]
            ENI["ENI: PrivateLink 内网 IP<br/>(已有，复用)"]
        end
    end

    subgraph AWS_SERVICE["🌐 AWS 服务后端"]
        Q_SVC["Amazon Q Service"]
        KIRO_SVC["Kiro Service<br/>(runtime / management / telemetry)"]
    end

    DEV -->|"1️⃣ DNS 查询<br/>runtime.us-east-1.kiro.dev"| DNS_LOCAL
    DNS_LOCAL -->|"2️⃣ 条件转发"| INBOUND
    INBOUND -->|"3️⃣ 查询 PHZ"| VPC_DNS
    VPC_DNS --> PHZ
    PHZ -->|"4️⃣ 返回 ENI IP"| INBOUND
    INBOUND -->|"5️⃣ DNS 应答"| DNS_LOCAL
    DNS_LOCAL -->|"6️⃣ 返回 IP"| DEV
    DEV -->|"7️⃣ HTTPS 请求<br/>(通过 DX/VPN)"| ENI
    ENI --> Q_SVC
    ENI --> KIRO_SVC

    DNS_LOCAL --- FWD_RULES

    style OnPrem fill:#f9f3e3,stroke:#d4a843
    style AWS_VPC fill:#e8f4fd,stroke:#2196F3
    style AWS_SERVICE fill:#e8f5e9,stroke:#4CAF50
    style VPCE fill:#fff3e0,stroke:#FF9800
    style PHZ fill:#f3e5f5,stroke:#9C27B0
```

---

## 数据流说明

```mermaid
sequenceDiagram
    participant Dev as 开发者终端
    participant LocalDNS as 本地 DNS
    participant InboundEP as R53 Inbound Endpoint
    participant VPCDNS as VPC DNS
    participant PHZ as Private Hosted Zone
    participant ENI as PrivateLink ENI
    participant Backend as Kiro/Q 后端

    Dev->>LocalDNS: dig runtime.us-east-1.kiro.dev
    Note over LocalDNS: 匹配条件转发规则<br/>*.kiro.dev → Inbound EP
    LocalDNS->>InboundEP: DNS 转发 (UDP/53)
    InboundEP->>VPCDNS: 内部查询
    VPCDNS->>PHZ: 查找 A 记录
    PHZ-->>VPCDNS: A <ENI_IP> (TTL 60)
    VPCDNS-->>InboundEP: 返回结果
    InboundEP-->>LocalDNS: DNS 应答
    LocalDNS-->>Dev: <ENI_IP>
    
    Note over Dev,Backend: 数据面 (通过 DX/VPN 私有通道)
    Dev->>ENI: HTTPS 请求 (DX/VPN)
    ENI->>Backend: PrivateLink 转发
    Backend-->>ENI: 响应
    ENI-->>Dev: 返回数据
```

---

## 关键架构要点

### 为什么能复用？

| 组件 | 状态 | 说明 |
| --- | --- | --- |
| VPC Interface Endpoint | ✅ 已有 | 原为 Amazon Q 创建，Kiro 共享同一后端服务 |
| Route 53 Inbound Endpoint | ✅ 已有 | 接收本地 DNS 转发查询 |
| Private Hosted Zone | ✅ 已配置 | 新增 3 条 `*.kiro.dev` A 记录指向同一 ENI |
| Direct Connect / VPN | ✅ 已有 | 网络通道不变 |
| 安全组 | ✅ 无需修改 | 目标 IP 不变，规则自动生效 |

### 客户操作（仅需一步）

在本地 DNS 服务器添加条件转发规则：

```
*.kiro.dev  →  <R53 Inbound Endpoint IP 地址>
```

---

## 3 个 Kiro 域名的用途

| 域名 | 功能 | 说明 |
| --- | --- | --- |
| `runtime.us-east-1.kiro.dev` | 运行时服务 | Kiro IDE 与后端的实时通信（代码补全、Agent 执行等） |
| `management.us-east-1.kiro.dev` | 管理面服务 | 用户认证、许可证管理、配置下发 |
| `telemetry.us-east-1.kiro.dev` | 遥测服务 | 使用指标采集、性能数据上报 |

---

## 安全性分析

- ✅ **全程私有**：DNS 解析在 VPC 内完成，数据不经公网
- ✅ **加密传输**：HTTPS over PrivateLink
- ✅ **网络隔离**：流量走 Direct Connect / VPN，不暴露公网 IP
- ✅ **最小变更**：无需开放新端口、新路由，降低变更风险

---

## 故障排查流程

```mermaid
flowchart TD
    A["客户报告无法连接<br/>runtime.us-east-1.kiro.dev"] --> B{"VPC Endpoint 是否存在？<br/>service: com.amazonaws.us-east-1.q"}
    B -->|不存在| C["创建 VPC Interface Endpoint<br/>启用 Private DNS"]
    B -->|存在| D{"Private DNS 是否启用？"}
    D -->|未启用| E["修改 VPCE 启用 Private DNS"]
    D -->|已启用| F{"VPCE 创建时间<br/>是否早于 2026年4月？"}
    F -->|是| G["删除并重建 VPCE<br/>以获取新 DNS 关联"]
    F -->|否| H{"DNS 解析是否返回<br/>VPC 私有 IP？"}
    H -->|否| I["等待 PHZ 传播<br/>（通常 < 5 分钟）"]
    H -->|是| J{"防火墙/SG 是否放行<br/>*.kiro.dev:443？"}
    J -->|未放行| K["更新出站规则<br/>添加 *.kiro.dev"]
    J -->|已放行| L["✅ 连接应正常<br/>升级 Support Case"]

    style A fill:#ff6b6b,color:#fff
    style C fill:#4ecdc4,color:#fff
    style E fill:#4ecdc4,color:#fff
    style G fill:#4ecdc4,color:#fff
    style K fill:#4ecdc4,color:#fff
    style L fill:#45b7d1,color:#fff
```

---

## 参考文档

- 📖 [Kiro VPC Endpoints 官方文档](https://kiro.dev/docs/privacy-and-security/vpc-endpoints/)
- 📖 [AWS VPC Endpoint Private DNS](https://docs.aws.amazon.com/vpc/latest/privatelink/manage-dns-names.html)

---

> **一句话总结**：底层 VPCE 服务不变（`com.amazonaws.<region>.q`），新 `kiro.dev` 域名自动挂载为私有 DNS。客户如果连不上，排查顺序：① VPCE 是否太老需重建 → ② Private DNS 是否开启 → ③ 防火墙是否放行。

---

*文档版本: v1.0 | 日期: 2026-06-05*
