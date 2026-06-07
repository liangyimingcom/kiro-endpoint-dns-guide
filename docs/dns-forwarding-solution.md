# 正式解决方案 — 集团 DNS 条件转发（推荐）

> **适用场景**：企业已通过 PrivateLink + R53 Inbound Endpoint 接入 Amazon Q，需要将新的 `*.kiro.dev` 域名纳入同一私有通道。

---

## 方案概述

在企业内网 DNS 服务器上**新增条件转发规则**，将 `*.kiro.dev` 三个域名转发至 AWS VPC 内的 R53 Inbound Resolver Endpoint 进行解析。**复用已有的 PrivateLink 通道，无需新建任何 AWS 资源。**

---

## 架构图

```mermaid
flowchart TD
    subgraph OnPrem["🏢 企业内网"]
        DEV["👨‍💻 开发者终端<br/>Kiro IDE"]
        DNS_LOCAL["🖥️ 集团 DNS 服务器"]
        
        subgraph FWD["📋 条件转发规则"]
            R_OLD["已有：q.us-east-1.amazonaws.com<br/>→ R53 Inbound EP"]
            R_NEW["🆕 新增：*.kiro.dev<br/>→ R53 Inbound EP"]
        end
    end

    subgraph AWS_VPC["☁️ AWS VPC"]
        INBOUND["🔵 R53 Inbound Endpoint<br/>（已有，复用）"]
        PHZ["📂 Private Hosted Zone<br/>*.kiro.dev → PrivateLink ENI IP"]
        VPCE["🔗 PrivateLink ENI<br/>（已有，复用）"]
    end

    subgraph Backend["🌐 AWS 服务后端"]
        KIRO["Kiro / Q Developer Service"]
    end

    DEV -->|"1️⃣ DNS 查询<br/>runtime.us-east-1.kiro.dev"| DNS_LOCAL
    DNS_LOCAL -->|"2️⃣ 条件转发<br/>via DX 专线"| INBOUND
    INBOUND -->|"3️⃣ PHZ 解析"| PHZ
    PHZ -->|"4️⃣ 返回 PrivateLink IP"| INBOUND
    INBOUND -->|"5️⃣ DNS 应答"| DNS_LOCAL
    DNS_LOCAL -->|"6️⃣ 返回 IP"| DEV
    DEV -->|"7️⃣ HTTPS 请求<br/>via DX 专线"| VPCE
    VPCE -->|"8️⃣ PrivateLink"| KIRO
    
    DNS_LOCAL --- FWD

    style OnPrem fill:#f9f3e3,stroke:#d4a843
    style AWS_VPC fill:#e8f4fd,stroke:#2196F3
    style Backend fill:#e8f5e9,stroke:#4CAF50
```

---

## 操作步骤摘要

| 步骤 | 操作方 | 内容 |
|------|--------|------|
| 1 | AWS 云端 | ✅ 已完成 — R53 Inbound Endpoint + PHZ 已部署 |
| 2 | 集团网络 | 新增 DNS 条件转发：`*.kiro.dev` → R53 Inbound EP IP |
| 3 | 验证 | `nslookup runtime.us-east-1.kiro.dev` 结果应与 `nslookup q.us-east-1.amazonaws.com` 一致 |

---

## DNS 转发配置示例

### BIND 配置

```
zone "runtime.us-east-1.kiro.dev" {
    type forward;
    forward only;
    forwarders { <INBOUND_EP_IP_1>; <INBOUND_EP_IP_2>; };
};

zone "management.us-east-1.kiro.dev" {
    type forward;
    forward only;
    forwarders { <INBOUND_EP_IP_1>; <INBOUND_EP_IP_2>; };
};

zone "telemetry.us-east-1.kiro.dev" {
    type forward;
    forward only;
    forwarders { <INBOUND_EP_IP_1>; <INBOUND_EP_IP_2>; };
};
```

### Windows DNS 条件转发

```powershell
# PowerShell（DNS 服务器管理员）
Add-DnsServerConditionalForwarderZone -Name "runtime.us-east-1.kiro.dev" -MasterServers "<INBOUND_EP_IP_1>","<INBOUND_EP_IP_2>"
Add-DnsServerConditionalForwarderZone -Name "management.us-east-1.kiro.dev" -MasterServers "<INBOUND_EP_IP_1>","<INBOUND_EP_IP_2>"
Add-DnsServerConditionalForwarderZone -Name "telemetry.us-east-1.kiro.dev" -MasterServers "<INBOUND_EP_IP_1>","<INBOUND_EP_IP_2>"
```

> 💡 `<INBOUND_EP_IP_1>` 和 `<INBOUND_EP_IP_2>` 替换为 R53 Inbound Endpoint 的两个 IP 地址（双 AZ 高可用）。

---

## 配置完成后验证方法

```bash
# 新域名解析测试
nslookup runtime.us-east-1.kiro.dev
nslookup management.us-east-1.kiro.dev
nslookup telemetry.us-east-1.kiro.dev

# 对比旧域名（结果应完全一致）
nslookup q.us-east-1.amazonaws.com
```

**预期结果**：所有域名都解析到相同的 PrivateLink ENI IP 地址。

---

## 方案优势

| 维度 | 说明 |
|------|------|
| 零 AWS 资源变更 | 完全复用已有的 Inbound EP + PHZ + PrivateLink |
| 全网自动生效 | DNS 配置完成后所有终端自动受益 |
| 高可用 | 双 Inbound Endpoint 自动容错 |
| 无需客户端改动 | 开发者无感知，Kiro IDE 直接恢复工作 |
| 可复制性强 | 未来 AWS 新增域名时，同样方式新增转发规则即可 |

---

*文档版本: v1.0 | 日期: 2026-06-05*
