# Kiro / Amazon Q 服务端点 — Traceroute 网络连通性测试指南

> 指导客户在企业内网环境下完成 DNS 解析 + Traceroute + TCP 端口连通性测试。

---

## 测试目标域名

| 域名 | 用途 |
|------|------|
| `q.us-east-1.amazonaws.com` | Amazon Q 服务端点 |
| `codewhisperer.us-east-1.amazonaws.com` | CodeWhisperer 服务端点 |
| `runtime.us-east-1.kiro.dev` | Kiro Runtime API |
| `management.us-east-1.kiro.dev` | Kiro Management API |
| `telemetry.us-east-1.kiro.dev` | Kiro 遥测数据上报 |

---

## 诊断流程

```mermaid
flowchart TD
    A[开始网络诊断] --> B[Step 1: DNS 解析测试]
    B --> C{域名能解析到 IP?}
    C -->|否| D[检查 DNS 配置 / 代理设置]
    C -->|是| E{IP 是否为 198.18.x.x?}
    E -->|是| F[VPN/代理拦截 — 走隧道<br/>traceroute 预期全 * * *]
    E -->|否| G[公网 IP — 正常路由]
    F --> H[Step 3: TCP 443 端口测试]
    G --> I[Step 2: Traceroute]
    I --> J{能到达目标?}
    J -->|是| K[✅ 网络正常]
    J -->|否| L[记录断点位置，反馈网络管理员]
    H --> M{TCP 443 通?}
    M -->|是| N[✅ 服务可达，忽略 traceroute *]
    M -->|否| O[❌ 防火墙阻断，需放行 443]
```

---

## 一、Windows 测试方法

打开 **命令提示符**（`Win+R` → `cmd` → 回车）：

### Step 1 — DNS 解析

```batch
nslookup q.us-east-1.amazonaws.com
nslookup codewhisperer.us-east-1.amazonaws.com
nslookup runtime.us-east-1.kiro.dev
nslookup management.us-east-1.kiro.dev
nslookup telemetry.us-east-1.kiro.dev
```

### Step 2 — Traceroute

```batch
tracert -d q.us-east-1.amazonaws.com
tracert -d runtime.us-east-1.kiro.dev
tracert -d management.us-east-1.kiro.dev
```

> `-d` 参数跳过反向 DNS 解析，加快测试速度。

### Step 3 — TCP 443 端口连通性

```batch
curl -so /dev/null -w "%{http_code}" https://q.us-east-1.amazonaws.com
curl -so /dev/null -w "%{http_code}" https://runtime.us-east-1.kiro.dev
```

> 返回 HTTP 状态码（如 `403`、`404`）表示 TCP 层连通；超时则不通。  
> 若无 curl，可用：`powershell Test-NetConnection runtime.us-east-1.kiro.dev -Port 443`

---

## 二、macOS 测试方法

打开 **终端**（`Cmd+Space` → 输入 Terminal → 回车）：

### Step 1 — DNS 解析

```bash
dig +short q.us-east-1.amazonaws.com
dig +short codewhisperer.us-east-1.amazonaws.com
dig +short runtime.us-east-1.kiro.dev
dig +short management.us-east-1.kiro.dev
dig +short telemetry.us-east-1.kiro.dev
```

### Step 2 — Traceroute

```bash
traceroute -m 15 -w 2 q.us-east-1.amazonaws.com
traceroute -m 15 -w 2 runtime.us-east-1.kiro.dev
traceroute -m 15 -w 2 management.us-east-1.kiro.dev
```

> `-m 15` 最多 15 跳，`-w 2` 每跳超时 2 秒。

### Step 3 — TCP 443 端口连通性

```bash
nc -zv -w 5 q.us-east-1.amazonaws.com 443
nc -zv -w 5 runtime.us-east-1.kiro.dev 443
nc -zv -w 5 management.us-east-1.kiro.dev 443
nc -zv -w 5 telemetry.us-east-1.kiro.dev 443
```

---

## 三、Linux 测试方法

### Step 1 — DNS 解析

```bash
dig +short q.us-east-1.amazonaws.com
dig +short runtime.us-east-1.kiro.dev
# 备选（无需额外安装）
host q.us-east-1.amazonaws.com
```

### Step 2 — Traceroute

```bash
traceroute -m 15 -w 2 q.us-east-1.amazonaws.com
traceroute -m 15 -w 2 runtime.us-east-1.kiro.dev
```

### Step 3 — TCP 443 端口连通性

```bash
# 方法 A: nc
nc -zv -w 5 runtime.us-east-1.kiro.dev 443

# 方法 B: bash 内置（无需额外工具）
timeout 5 bash -c "echo >/dev/tcp/runtime.us-east-1.kiro.dev/443" && echo "✅ 通" || echo "❌ 不通"

# 方法 C: curl
curl -so /dev/null -w "%{http_code}\n" https://runtime.us-east-1.kiro.dev
```

---

## 四、结果解读速查

| DNS 解析结果 | Traceroute 表现 | TCP 443 | 诊断结论 |
|-------------|----------------|---------|----------|
| 正常公网 IP | 路径完整到达 | ✅ 通 | 网络完全正常 |
| 正常公网 IP | 中间部分 `*`，最终到达 | ✅ 通 | 正常（中间节点不响应 ICMP） |
| 正常公网 IP | 全部 `*` | ❌ 不通 | 防火墙阻断，需开放 443 |
| `198.18.x.x` | 全部 `*` | ✅ 通 | **VPN 环境，一切正常** |
| `198.18.x.x` | 全部 `*` | ❌ 不通 | VPN 策略阻断，联系 IT 放行 |
| `10.x.x.x` 内网 | 部分 `*` | ✅ 通 | **PrivateLink 内网，正常** |
| 解析失败 | N/A | N/A | DNS 配置问题，检查 DNS 服务器 |

---

## 五、需要客户提供的信息

测试完成后，请客户提供：

1. **DNS 解析结果**（截图或文本）
2. **Traceroute 输出**（至少 2 个域名的完整输出）
3. **TCP 443 测试结果**
4. **网络环境说明**：是否使用 VPN / HTTP 代理 / 企业防火墙
5. **公网出口 IP**：`curl ifconfig.me`（用于判断出口区域）

---

*文档版本: v1.0 | 日期: 2026-06-05*
