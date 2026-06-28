# Sherlock Target Profile 规范

版本：0.1

---

## 概述

Target Profile 是 Sherlock 调查的**规范输入格式**。

它描述一个待调查的代理节点，不依赖任何特定的客户端软件。无论原始配置来自 v2rayN、sing-box、Clash、Mihomo、NekoBox 还是未来的客户端，都被标准化为 Target Profile。

Target Profile 只包含调查相关信息。客户端特有的字段（路由规则、策略组、UI 设置、订阅 URL）不属于 Target Profile。

**与 SKILL.md 的关系**：SKILL.md 的"摄入"（Intake）阶段负责从任意用户输入中构建 Target Profile。本文档定义的字段是摄入阶段的输出格式。如果一个字段不在本文档中，它不属于调查输入。

---

## 设计原则

| 原则 | 说明 |
|------|------|
| **客户端无关** | 不出现任何客户端特有的字段名或概念 |
| **调查导向** | 每个字段都必须回答一个调查问题 |
| **扁平优先** | 不过度嵌套。字段层级不超过三层 |
| **显式优于隐式** | 缺失字段表示未知，不表示默认值 |
| **可扩展** | 新协议、新传输方式可以通过添加枚举值支持，不需要改结构 |

---

## Target Profile 结构

```
TargetProfile
├── identity              # 节点身份
│   ├── label             # 人类可读标签
│   └── source            # 来源信息
├── endpoint              # 可达性信息
│   ├── address           # 地址
│   └── port              # 端口
├── protocol              # 协议层
│   ├── type              # 协议类型
│   └── credential        # 认证凭证
├── transport             # 传输层
│   ├── type              # 传输方式
│   └── parameters        # 传输参数
├── security              # 安全层
│   ├── type              # 安全类型
│   └── parameters        # 安全参数
└── characterization      # 调查特征化
    ├── expected_behavior # 预期行为
    └── prior_findings    # 先验发现
```

---

## 字段定义

### 1. identity（节点身份）

调查问题：这个节点是什么？它从哪里来？

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `identity.label` | string | 否 | 用户给此节点的人工标签，如 "日本优化线路"。不参与连接，仅供上下文理解 |
| `identity.source` | string | 否 | 此配置的来源描述，如 "订阅 URL"、"手动添加"、"机场 A" |
| `identity.group` | string | 否 | 节点所属的逻辑分组，如 "付费节点"、"自建" |

**调查用途**：`source` 和 `group` 有助于在分类（Triage）状态判断目标的范围和先验特征。例如，来自共享订阅的节点更可能是中转，来自自建的节点更可能是直连 VPS。

---

### 2. endpoint（可达性信息）

调查问题：如何到达这个节点？

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `endpoint.address` | string | **是** | 目标地址。可以是主机名（`node.example.com`）或 IP 地址（`203.0.113.1`）。如果地址是主机名，调查必须包含 DNS 解析步骤 |
| `endpoint.port` | integer | **是** | 目标端口。范围 1-65535 |

**调查用途**：
- `address` 是主机名 → 需要 DNS 解析调查（可能返回多 IP、不同 TTL）
- `address` 是 IP → 无需 DNS 步骤，但可能需要 GeoIP/ASN 归属调查
- `port` 是调查的第一个探测点——端口是否开放？是否响应预期协议？

---

### 3. protocol（协议层）

调查问题：这个节点说什么协议？如何进行身份认证？

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `protocol.type` | enum | **是** | 协议类型，见下方枚举 |
| `protocol.credential` | string | 否 | 认证凭证。UUID、密码、密钥等。此字段仅用于身份识别——Sherlock 不存储或传输凭证内容 |

**`protocol.type` 枚举**：

| 值 | 协议 | 说明 |
|----|------|------|
| `vmess` | VMess | V2Ray 原始协议 |
| `vless` | VLESS | V2Ray 轻量协议，无内置加密 |
| `trojan` | Trojan | TLS 隧道内承载的代理协议 |
| `shadowsocks` | Shadowsocks | 经典加密代理 |
| `shadowsocks2022` | Shadowsocks 2022 | 新版本，使用 AEAD |
| `http` | HTTP Proxy | 标准 HTTP CONNECT 代理 |
| `socks5` | SOCKS5 Proxy | 标准 SOCKS5 代理 |
| `hysteria` | Hysteria | 基于 QUIC 的高速代理 |
| `hysteria2` | Hysteria 2 | Hysteria 的下一代版本 |
| `tuic` | TUIC | 基于 QUIC 的多路复用代理 |
| `wireguard` | WireGuard | VPN 协议（视作代理的一种） |
| `ssh` | SSH Tunnel | SSH 动态端口转发 |
| `direct` | Direct | 无代理，直连。用于对照测试 |
| `unknown` | Unknown | 未知协议。调查的第一个目标就是确定协议类型 |

**调查用途**：
- `protocol.type` 决定了应该使用哪个 Playbook
- 如果 `protocol.type` 为 `unknown`，调查的第一个目标就是确定协议类型——这是分类（Triage）状态的核心输出
- `protocol.credential` 的存在与否影响调查深度。有凭证可以测试应用层行为，无凭证只能测试传输层行为

---

### 4. transport（传输层）

调查问题：连接是如何建立的？底层使用什么传输方式？

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `transport.type` | enum | **是** | 传输方式，见下方枚举 |
| `transport.parameters` | map | 否 | 传输方式特有的参数，键值对 |

**`transport.type` 枚举**：

| 值 | 传输方式 | 说明 |
|----|----------|------|
| `tcp` | 原始 TCP | 最简单的传输方式，无额外封装 |
| `ws` | WebSocket | HTTP Upgrade → WebSocket 帧 |
| `grpc` | gRPC | 基于 HTTP/2 的 gRPC 流 |
| `http2` | HTTP/2 | 直接 HTTP/2 传输 |
| `quic` | QUIC | UDP 上的 QUIC 传输 |
| `mkcp` | mKCP | 基于 UDP 的 KCP 协议 |

**`transport.parameters` 常见键**：

| 键 | 适用传输 | 类型 | 说明 |
|----|----------|------|------|
| `path` | ws, grpc, http2 | string | WebSocket 路径、gRPC 服务名 |
| `host` | ws, grpc, http2 | string | HTTP Host 头部值 |
| `early_data` | ws | boolean | 是否启用 0-RTT |
| `quic_security` | quic | string | QUIC 加密方式 |
| `header_type` | mkcp | string | mKCP 头部伪装类型 |
| `seed` | mkcp | string | mKCP 混淆种子（可公开） |

**调查用途**：
- `transport.type` 决定了初始探测的方式（TCP SYN vs HTTP Upgrade vs gRPC 握手）
- `path` 和 `host` 影响 HTTP 层面的探测——不同路径可能返回不同响应
- WebSocket 的早期数据（early data）会影响时序特征

---

### 5. security（安全层）

调查问题：连接如何被加密？如何验证服务端身份？

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `security.type` | enum | **是** | 安全类型，见下方枚举 |
| `security.parameters` | map | 否 | 安全方式特有的参数，键值对 |

**`security.type` 枚举**：

| 值 | 安全类型 | 说明 |
|----|----------|------|
| `none` | 无加密 | 明文传输（通常仅 socks5/http 协议） |
| `tls` | 标准 TLS | 标准 TLS 加密 |
| `reality` | REALITY | 基于 TLS 1.3 的伪装，无需域名和证书 |

**`security.parameters` 常见键**：

| 键 | 适用安全类型 | 类型 | 说明 |
|----|-------------|------|------|
| `sni` | tls, reality | string | TLS SNI 值。TLS 握手时发送的服务器名称。调查时可用于验证目标是否接受此 SNI |
| `alpn` | tls, reality | string[] | ALPN 协议协商值，如 `["h2", "http/1.1"]` |
| `fingerprint` | tls, reality | string | 客户端 TLS 指纹伪装（如 `chrome`、`firefox`、`ios`） |
| `pinned_cert_sha256` | tls | string | 固定证书 SHA256 指纹。调查时可验证目标证书是否匹配 |
| `allow_insecure` | tls | boolean | 是否跳过证书验证。如果为 true，调查必须标注安全风险（参见模式 14） |
| `reality_pubkey` | reality | string | REALITY 目标公钥 |
| `reality_short_id` | reality | string | REALITY 短 ID |
| `reality_server_name` | reality | string | REALITY 伪装目标服务器名称 |

**调查用途**：
- `security.type` 决定是否需要进行 TLS 指纹采集
- `sni` 是调查的关键参数——目标是否接受此 SNI？返回什么证书？
- `pinned_cert_sha256` 允许验证目标身份——调查时比对实际证书
- `allow_insecure: true` 触发模式 14（安全配置必须有理由才能禁用）——调查必须追问原因
- `fingerprint` 影响 TLS 客户端的 JA3 指纹——不同指纹可能被目标区别对待

---

### 6. characterization（调查特征化）

调查问题：关于这个节点我们已经知道什么？之前有什么发现？

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `characterization.expected_behavior` | map | 否 | 预期的正常行为描述 |
| `characterization.prior_findings` | map | 否 | 之前调查的发现摘要 |

**`characterization.expected_behavior` 常见键**：

| 键 | 类型 | 说明 |
|----|------|------|
| `latency_ms` | integer | 预期延迟范围（毫秒） |
| `throughput_mbps` | integer | 预期吞吐量范围（Mbps） |
| `ipv6` | boolean | 是否预期支持 IPv6 |
| `mux` | boolean | 是否预期支持多路复用 |
| `udp` | boolean | 是否预期支持 UDP 转发 |
| `connection_stability` | enum | `stable` / `unstable` / `unknown` |
| `response_pattern` | string | 预期的连接响应模式描述 |

**`characterization.prior_findings` 常见键**：

| 键 | 类型 | 说明 |
|----|------|------|
| `resolved_ips` | string[] | 之前 DNS 解析得到的 IP 列表，含时间戳 |
| `asn` | string | 已确认的 ASN 归属 |
| `geo_country` | string | 已确认的地理位置（ISO 3166-1 国家代码） |
| `geo_city` | string | 已确认的城市 |
| `is_relay` | enum | `true` / `false` / `unknown`——是否已确认为中转节点 |
| `tls_fingerprint` | string | 服务端 TLS 指纹（JA3S） |
| `tls_issuer` | string | TLS 证书颁发者 |
| `http_server_header` | string | HTTP Server 响应头值 |
| `last_investigation` | datetime | 上次调查时间 |
| `last_conclusion` | string | 上次调查结论摘要 |

**调查用途**：
- `characterization` 是调查的"缓存"。它避免了重复调查已知信息
- `expected_behavior` 是推理状态的基准线——偏离此基准的行为就是异常
- `prior_findings` 在分类状态被检查——如果上次调查就在昨天且结论明确，可能不需要重新调查
- 空的 `characterization` 表示这是首次调查该节点

---

## 完整示例

以下是一个使用 YAML 格式表示的 Target Profile 示例。这不是规范格式——只是展示字段如何被填充。

```yaml
# Target Profile 示例：一个 VLESS+REALITY 节点
identity:
  label: "东京优化线路"
  source: "订阅 URL - 机场 X"
  group: "付费节点"

endpoint:
  address: "jp-node.example.com"
  port: 443

protocol:
  type: vless
  credential: "7d1c2e3a-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

transport:
  type: grpc
  parameters:
    path: "grpc-service-name"

security:
  type: reality
  parameters:
    sni: "www.microsoft.com"
    fingerprint: "chrome"
    reality_pubkey: "A7B8C9xxxxxxxxxxxxxxxxxxxxx"
    reality_short_id: "a1b2c3d4"

characterization:
  expected_behavior:
    latency_ms: 80
    ipv6: false
    mux: true
    connection_stability: stable
  prior_findings:
    resolved_ips: ["203.0.113.5"]
    asn: "AS15169 (Google LLC)"
    geo_country: "JP"
    geo_city: "Tokyo"
    is_relay: unknown
    last_investigation: "2026-06-15T10:30:00Z"
    last_conclusion: "TLS 握手正常，证书匹配预期。延迟稳定在 70-90ms。未完成中转判断。"
```

---

## 客户端映射参考

以下展示不同客户端配置如何映射到 Target Profile。这不是规范，只是辅助指南。

### v2rayN → Target Profile

| v2rayN 配置字段 | Target Profile 字段 | 映射方式 |
|----------------|---------------------|---------|
| `address` | `endpoint.address` | 直接映射 |
| `port` | `endpoint.port` | 直接映射 |
| 配置协议类型标签 | `protocol.type` | 映射到枚举值 |
| `id` | `protocol.credential` | 直接映射 |
| `network` | `transport.type` | 映射到枚举值 |
| `path` | `transport.parameters.path` | 直接映射 |
| `host` | `transport.parameters.host` | 直接映射 |
| `security` | `security.type` | `tls` / `reality` / `none` |
| `sni` | `security.parameters.sni` | 直接映射 |
| `alpn` | `security.parameters.alpn` | 直接映射 |
| `fingerprint` | `security.parameters.fingerprint` | 直接映射 |
| `pbk` | `security.parameters.reality_pubkey` | 直接映射 |
| `sid` | `security.parameters.reality_short_id` | 直接映射 |
| `spiderX` | `security.parameters.reality_server_name` | 直接映射 |
| `remarks` | `identity.label` | 直接映射 |
| `subscription` tag | `identity.source` | 推断：订阅 / 手动 |

### sing-box → Target Profile

| sing-box 配置字段 | Target Profile 字段 | 映射方式 |
|------------------|---------------------|---------|
| `server` | `endpoint.address` | 直接映射 |
| `server_port` | `endpoint.port` | 直接映射 |
| `type` | `protocol.type` | 映射到枚举值 |
| `uuid` / `password` | `protocol.credential` | 直接映射 |
| `transport.type` | `transport.type` | 映射到枚举值 |
| `transport.path` | `transport.parameters.path` | 直接映射 |
| `transport.headers.Host` | `transport.parameters.host` | 直接映射 |
| `tls.enabled` | `security.type` | true → `tls`, false → `none` |
| `tls.server_name` | `security.parameters.sni` | 直接映射 |
| `tls.alpn` | `security.parameters.alpn` | 直接映射 |
| `tls.utls.fingerprint` | `security.parameters.fingerprint` | 直接映射 |
| `tls.certificate` (固定) | `security.parameters.pinned_cert_sha256` | 需计算 SHA256 |
| `tls.insecure` | `security.parameters.allow_insecure` | 直接映射 |
| `tag` | `identity.label` | 直接映射 |

### Clash / Mihomo → Target Profile

| Clash 配置字段 | Target Profile 字段 | 映射方式 |
|---------------|---------------------|---------|
| `server` | `endpoint.address` | 直接映射 |
| `port` | `endpoint.port` | 直接映射 |
| `type` | `protocol.type` | 映射到枚举值 |
| `uuid` / `password` | `protocol.credential` | 直接映射 |
| `network` | `transport.type` | 映射到枚举值 |
| `ws-opts.path` | `transport.parameters.path` | 直接映射 |
| `ws-opts.headers.Host` | `transport.parameters.host` | 直接映射 |
| `grpc-opts.grpc-service` | `transport.parameters.path` | 直接映射 |
| `tls` | `security.type` | true → `tls`, false → `none` |
| `sni` | `security.parameters.sni` | 直接映射 |
| `alpn` | `security.parameters.alpn` | 直接映射 |
| `client-fingerprint` | `security.parameters.fingerprint` | 直接映射 |
| `skip-cert-verify` | `security.parameters.allow_insecure` | 直接映射 |
| `reality-opts.public-key` | `security.parameters.reality_pubkey` | 直接映射 |
| `reality-opts.short-id` | `security.parameters.reality_short_id` | 直接映射 |
| `name` | `identity.label` | 直接映射 |

### NekoBox → Target Profile

| NekoBox 配置字段 | Target Profile 字段 | 映射方式 |
|-----------------|---------------------|---------|
| 映射关系与 v2rayN 基本一致 | | |

### 通用原则

1. 客户端特有的字段（如路由规则、策略组、负载均衡权重、本地监听端口）**不映射**到 Target Profile
2. 如果某个 Target Profile 字段在所有映射中都是缺失的，标记该字段为 `unknown` 或留空
3. `characterization` 块不由客户端配置生成——它由**调查过程**填充，随着时间累积

---

## 与调查工作流的关系

Target Profile 在调查工作流中的位置：

```
用户描述目标
    │
    ▼
分类（Triage）
    │
    ├── 输出：Target Profile（至少包含 endpoint 和 protocol.type）
    │
    ▼
收集（Collect）
    │
    ├── 输入：Target Profile
    ├── 输出：证据（追加到 characterization.prior_findings）
    │
    ▼
验证（Verify）
    │
    ├── 输入：Target Profile + 证据
    │
    ▼
推理（Reason）
    │
    ├── 输入：Target Profile + 已验证证据
    ├── 基准线：characterization.expected_behavior
    │
    ▼
结论（Conclude）→ 报告（Report）
    │
    └── 更新：characterization.prior_findings（供下次调查使用）
```

Target Profile 在整个调查中是**唯一的数据载体**。每个状态读取和更新它。不需要在状态之间传递额外的数据结构。

---

## 字段必需性总结

| 字段 | 分类时必需 | 收集时必需 | 说明 |
|------|-----------|-----------|------|
| `identity.label` | 否 | 否 | 纯元数据 |
| `identity.source` | 否 | 否 | 有助于先验判断 |
| `endpoint.address` | **是** | **是** | 没有它，调查无法开始 |
| `endpoint.port` | **是** | **是** | 没有它，调查无法开始 |
| `protocol.type` | 否 | **是** | 分类时可以是 `unknown`，收集前必须确定 |
| `protocol.credential` | 否 | 否 | 影响调查深度但不影响可达性 |
| `transport.type` | 否 | **是** | 决定探测方式 |
| `transport.parameters` | 否 | 否 | 按需 |
| `security.type` | 否 | **是** | 决定是否需要 TLS 调查 |
| `security.parameters` | 否 | 否 | 按需 |
| `characterization.expected_behavior` | 否 | 否 | 有则用于基准对比 |
| `characterization.prior_findings` | 否 | 否 | 有则避免重复调查 |

---

## 版本记录

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.1 | 2026-06-28 | 初始设计——定义 Target Profile 结构、字段、客户端映射和与工作流的关系 |
