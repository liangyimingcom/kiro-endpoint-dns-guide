# Kiro 域名 Hosts 文件修改测试指南 — 复用 PrivateLink 通道验证

> **本方案仅作为临时验证手段**，不适合大规模推广。正式方案见 [dns-forwarding-solution.md](dns-forwarding-solution.md)。

---

## 背景与目标

```mermaid
flowchart LR
    subgraph 问题["❌ 当前问题"]
        direction TB
        A["Kiro IDE 0.12.292<br/>无法选择 Claude 模型"]
        B["*.kiro.dev 域名<br/>解析到公网 IP"]
        C["企业网络策略<br/>可能拦截公网API认证"]
        A --- B --- C
    end

    subgraph 方案["✅ 验证方案"]
        direction TB
        D["修改本机 hosts 文件"]
        E["*.kiro.dev → 内网IP<br/>(已有 PrivateLink 内网IP)"]
        F["复用 Amazon Q 的<br/>PrivateLink 私有通道"]
        D --- E --- F
    end

    问题 -->|"通过 hosts 劫持<br/>绕过公网"| 方案

    style 问题 fill:#ffebee,stroke:#c62828
    style 方案 fill:#e8f5e9,stroke:#2e7d32
```

### 原理说明

通过修改本机 hosts 文件，将 `*.kiro.dev` 三个新域名强制解析到已通过 PrivateLink 可达的内网 IP，**绕过 DNS 解析环节**直接复用现有 PrivateLink 通道。

```mermaid
flowchart LR
    A["Kiro IDE"] -->|"DNS 查询"| B["本机 hosts 文件<br/>（优先级最高）"]
    B -->|"直接返回<br/>PrivateLink 内网 IP"| C["PrivateLink ENI"]
    C -->|"私有通道<br/>（已验证可用）"| D["AWS Kiro 后端"]
    
    style B fill:#fff3e0,stroke:#FF9800
    style C fill:#e3f2fd,stroke:#2196F3
```

---

## 前提条件

确认已有的 Amazon Q PrivateLink 正常工作：

```bash
# 查询已正常工作的 Amazon Q 端点 IP
dig +short q.us-east-1.amazonaws.com
# 预期返回内网 IP（如 10.x.x.x 或 192.168.x.x）
```

> ⚠️ 如果此步骤解析结果不是内网 IP，请停止后续操作并反馈，此方案不适用于当前环境。

---

## 操作步骤

### macOS 操作

```bash
# Step 1: 备份
sudo cp /etc/hosts /etc/hosts.backup.$(date +%Y%m%d_%H%M%S)

# Step 2: 追加 hosts 条目（将 <PRIVATELINK_IP> 替换为实际的 PrivateLink 内网 IP）
sudo tee -a /etc/hosts << 'EOF'

# ============================================================
# Kiro PrivateLink 测试 — YYYY-MM-DD
# 将 kiro.dev 新域名指向已有 PrivateLink ENI（内网IP）
# ============================================================
<PRIVATELINK_IP>    runtime.us-east-1.kiro.dev
<PRIVATELINK_IP>    management.us-east-1.kiro.dev
<PRIVATELINK_IP>    telemetry.us-east-1.kiro.dev
# ============================================================
EOF

# Step 3: 刷新 DNS 缓存
sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder
```

### Windows 操作

以 **管理员身份** 打开 PowerShell：

```powershell
# Step 1: 备份
Copy-Item "C:\Windows\System32\drivers\etc\hosts" "C:\Windows\System32\drivers\etc\hosts.backup"

# Step 2: 追加 hosts 条目（将 <PRIVATELINK_IP> 替换为实际的 PrivateLink 内网 IP）
$hostsContent = @"

# ============================================================
# Kiro PrivateLink 测试 — YYYY-MM-DD
# 将 kiro.dev 新域名指向已有 PrivateLink ENI（内网IP）
# ============================================================
<PRIVATELINK_IP>    runtime.us-east-1.kiro.dev
<PRIVATELINK_IP>    management.us-east-1.kiro.dev
<PRIVATELINK_IP>    telemetry.us-east-1.kiro.dev
# ============================================================
"@
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value $hostsContent

# Step 3: 刷新 DNS 缓存
ipconfig /flushdns
```

### Linux 操作

```bash
# Step 1: 备份
sudo cp /etc/hosts /etc/hosts.backup.$(date +%Y%m%d_%H%M%S)

# Step 2: 追加 hosts 条目
sudo tee -a /etc/hosts << 'EOF'

# ============================================================
# Kiro PrivateLink 测试 — YYYY-MM-DD
# ============================================================
<PRIVATELINK_IP>    runtime.us-east-1.kiro.dev
<PRIVATELINK_IP>    management.us-east-1.kiro.dev
<PRIVATELINK_IP>    telemetry.us-east-1.kiro.dev
# ============================================================
EOF

# Step 3: 刷新 DNS 缓存
sudo systemd-resolve --flush-caches
```

---

## 验证测试

### DNS 解析验证

> ⚠️ `dig` 不读取 hosts 文件，必须用 `ping` 或 `python3` 验证。

```bash
# macOS / Linux
ping -c 1 runtime.us-east-1.kiro.dev 2>&1 | head -1
ping -c 1 management.us-east-1.kiro.dev 2>&1 | head -1
ping -c 1 telemetry.us-east-1.kiro.dev 2>&1 | head -1
```

### TCP 443 端口连通性

```bash
nc -zv -w 5 runtime.us-east-1.kiro.dev 443
nc -zv -w 5 management.us-east-1.kiro.dev 443
nc -zv -w 5 telemetry.us-east-1.kiro.dev 443
```

### HTTPS 响应验证

```bash
curl -so /dev/null -w "HTTP %{http_code} | Time: %{time_total}s | IP: %{remote_ip}\n" --connect-timeout 10 https://runtime.us-east-1.kiro.dev
curl -so /dev/null -w "HTTP %{http_code} | Time: %{time_total}s | IP: %{remote_ip}\n" --connect-timeout 10 https://management.us-east-1.kiro.dev
curl -so /dev/null -w "HTTP %{http_code} | Time: %{time_total}s | IP: %{remote_ip}\n" --connect-timeout 10 https://telemetry.us-east-1.kiro.dev
```

### Kiro IDE 验证

1. 完全退出 Kiro IDE（`Cmd+Q` / 关闭所有进程）
2. 重新启动 Kiro
3. 进入 Chat / Agent 面板
4. 检查模型选择列表是否出现 Claude 模型
5. 尝试发送一条消息测试模型响应

---

## 结果判读

| 检查项 | ✅ 正常 | ❌ 异常 |
|--------|---------|---------| 
| DNS 解析 | 返回配置的内网 IP | 返回公网 IP 或解析失败 |
| TCP 443 | `succeeded` | `failed` / `timeout` |
| HTTPS | HTTP 2xx/4xx + 有响应时间 | HTTP 000 / timeout |
| Kiro IDE | Claude 模型可选择并响应 | 仍无法选择模型 |

---

## Workaround 局限性

| 局限 | 说明 |
|------|------|
| 仅单机有效 | 每台开发者电脑都需要手动配置 |
| 无法自动更新 | 如果 PrivateLink ENI IP 变化需手动修改 |
| 不适合大规模 | 几十/上百台机器维护成本高 |
| 缺少容错 | hosts 只能写一个 IP，无高可用 |

---

## 回滚操作

```bash
# macOS / Linux — 恢复备份
sudo cp /etc/hosts.backup.* /etc/hosts
sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder
```

```powershell
# Windows — 恢复备份
Copy-Item "C:\Windows\System32\drivers\etc\hosts.backup" "C:\Windows\System32\drivers\etc\hosts"
ipconfig /flushdns
```

---

*文档版本: v1.0 | 日期: 2026-06-05*
