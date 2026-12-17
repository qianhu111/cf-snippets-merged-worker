# VLESS Worker：配置管理面板 + 代理入口（单文件合并版）

> **二次开发声明**：本项目是对 [ryty1/cf_Snippets](https://github.com/ryty1/cf_Snippets) 的**二次开发**。原脚本由 [老王 eooce](https://github.com/eooce/Cloudflare-proxy)、[CM 大佬 cmliu](https://github.com/cmliu/CF-Workers-BPSUB) 编写，经 [饭奇骏 frankiejun](https://github.com/frankiejun) 优化，由 ryty1 整理发布。本项目将「配置管理面板」与「VLESS over WebSocket 代理入口」合并为**单一 Cloudflare Worker**：订阅生成与代理入口一体、SOCKS 落地配置由 Worker 内部直读 KV（不再回调外部管理端）。版权归原作者所有，本仓库仅作个人学习与二次开发用途。

![stars](https://img.shields.io/github/stars/qianhu111/cf-snippets-merged-worker?style=flat-square)
![forks](https://img.shields.io/github/forks/qianhu111/cf-snippets-merged-worker?style=flat-square)
![license](https://img.shields.io/badge/license-original%20authors-lightgrey?style=flat-square)
![language](https://img.shields.io/badge/language-JavaScript-f7df1e?style=flat-square)
![fork](https://img.shields.io/badge/fork-二次开发-blueviolet?style=flat-square)

---

> ## ⚠️ 重要提示：合规与风险
>
> **本项目属于网络代理类工具。** 据 Cloudflare 自助订阅协议（2025-09 版 2.2.1(j)），禁止使用其服务提供 VPN 或类似代理；违反时可被立即暂停或终止全部服务。
>
> 社区实测反馈：部署此类 Worker 后可能出现 **Error 1101**（Worker 抛异常页），且生产环境的 `wrangler tail` 可能看不到对应日志；部分用户收到 Cloudflare Trust & Safety 的滥用通知邮件，且风险是**账号级**的（会影响该账号下其它全部业务）。
>
> **请自行评估并承担风险**：本仓库仅供学习与自托管研究，作者不鼓励也不建议在生产账号部署。更稳妥的做法是把代理出口放在自己的服务器上，Cloudflare 侧只承担 DNS / 站点 / Tunnel 等官方支持的用途。

---

## 相比上游的改进

- **单文件合一**：管理面板、订阅生成、VLESS 代理入口全在一个 Worker，不用再分别部署 Snippet + Manager
- **UUID 前缀打通**：订阅路径与节点 WebSocket 路径统一为 `/{UUID前8位}`，代理从路径反查 snippet，**UUID 完全在面板管理，无需改代码常量**
- **代理参数面板化**：ProxyIP、回落端口、SOCKS 缓存时长、uTLS 指纹都可在面板「VLESS 入口设置」区修改，保存到 KV 即时生效
- **SOCKS 直读 KV**：落地配置从 KV / 上游缓存直接读取，省掉一次跨 Worker 的 HTTP 回调（性能提升）
- **IPv6 规范化**：`ipv6ToBytes` 正确处理 `::` 压缩写法的 IPv6 目标地址
- **默认指纹改 chrome**：uTLS 指纹可选 chrome / firefox / edge / safari / ios / android / 360 / qq / random / randomized

## 功能

- Web 管理面板：Snippet / 优选域名 / SOCKS 落地 / 上游分享的增删改、拖拽排序、导入导出、落地在线检测
- 订阅输出：VLESS base64（V2rayN）、sing-box JSON、Clash.Meta（需配转换后端）
- 代理入口：VLESS over WebSocket，直连 / ProxyIP 回落 / SOCKS5 落地 / fallback 回退，UDP 仅 DNS
- 鉴权：面板 Cookie 令牌（HMAC-SHA256，7 天），同步接口 API-Key
- 运维：`GET /version` 返回当前代码版本与运行时标识，部署后可直接访问确认线上跑的是哪一版

## 部署（详细）

### 方式一：Wrangler CLI（推荐）

Node.js >= 18，全局安装 wrangler 4：

```bash
npm install -g wrangler
wrangler login
```

**第 1 步：创建 KV namespace**

```bash
wrangler kv namespace create CONFIG_KV
```

记下输出的 `id`。**变量名必须是 `CONFIG_KV`**（代码里写死）。

**第 2 步：填写 wrangler.toml**

```toml
name = "vless-snip-merged-worker"
main = "worker.js"
compatibility_date = "2025-01-01"

[[kv_namespaces]]
binding = "CONFIG_KV"
id = "把第 1 步的 id 填这里"

# 可选环境变量（不填用内置默认）
# [vars]
# PW = "你的登录密码"
# AS = "高熵接口密钥"
# SB = ""   # Clash 订阅转换后端
```

**第 3 步：设置变量（可选但强烈建议）**

```bash
wrangler secret put PW    # 面板登录密码
wrangler secret put AS    # 接口/分享密钥，建议 32 位随机串
# SB 可选：clash 订阅转换后端地址
```

不设置也能跑，但会用内置默认密码 `abc123456`、默认密钥 `snip-sync-2024`，**公网部署务必改掉**。

**第 4 步：部署**

```bash
wrangler deploy
```

成功后打印 `https://vless-snip-merged-worker.<账号>.workers.dev`，浏览器打开应是登录页。

**第 5 步（可选）：自定义域名**

```toml
[[routes]]
pattern = "your-domain.com/*"
zone_name = "your-domain.com"
```

再 `wrangler deploy`，DNS 把该域名解析到 Worker（橙云）。

### 方式二：Cloudflare Dashboard

1. Workers & Pages → Create → Hello World 模板，命名后 Create。
2. 进入 Worker → 编辑代码，把本仓库 `worker.js` 全文粘贴，Deploy。
3. Workers & Pages → KV → Create namespace（名字随意）。
4. Worker → Settings → Bindings → Add → KV Namespace，**Variable name 填 `CONFIG_KV`**，选中 namespace，Save。
5. Settings → Variables → 添加 `PW` / `AS` / `SB`（可选）。
6. 重新 Deploy。

> 改代码或改绑定后都要重新 Deploy；面板里改 KV 数据则实时生效。

## 变量说明

### 环境变量

| 变量 | 默认值 | 说明 |
|---|---|---|
| `PW` | `abc123456` | 面板登录密码。留空则面板免登录，**公网务必设置**。 |
| `AS` | `snip-sync-2024` | API / 分享密钥，用于 `/api/sync`、`/api/share`、`/api/upstream` 等接口的 `key` 校验，也是分享链接里的 key。建议高熵随机串。 |
| `SB` | 空 | Clash 订阅转换后端地址（如 `https://sub.example.com`）。配置后订阅加 `?clash=1` 才返回 Clash.Meta YAML；否则该参数返回 503。 |

优先级：环境变量 > 默认值。`wrangler secret put` 设的值不进 `wrangler.toml`，更安全。

### 面板可配的代理参数（KV 中 `vless` 字段，默认值）

| 字段 | 默认值 | 说明 |
|---|---|---|
| `proxyip` | `ProxyIP.cmliussss.net` | 直连失败时的回落 ProxyIP，可在面板改。 |
| `proxyport` | `443` | 回落端口。 |
| `cache` | `60000` | SOCKS 配置缓存毫秒数，`0` = 每次连接都读 KV。 |
| `fp` | `chrome` | uTLS 指纹；可选 chrome/firefox/edge/safari/ios/android/360/qq/random/randomized。 |

> 这些都在面板「VLESS 入口设置」区可视化修改，保存即写 KV，无需改代码。

### 代码内固定常量（一般不用改）

| 常量 | 值 | 说明 |
|---|---|---|
| `KV_KEY` | `config` | KV 中存配置的键名。 |
| `SH_BASE` | `1000` | 上游节点索引基准（本地 socks 用 0..n，上游用 1000+m）。 |

### KV 配置数据结构（面板管理，结构说明）

```jsonc
{
  "socks": [
    {
      "region": "新加坡",
      "config": "user:pass@1.2.3.4:1080",  // 也支持 socks5:// 前缀、无认证 host:port
      "note": "备注",
      "disabled": false,
      "domains": [0, 1]   // 可选：绑定的优选域名索引；空/缺省 = 全部
    }
  ],
  "domains": [ { "domain": "example.com", "disabled": false } ],
  "snippets": [
    {
      "name": "主力",
      "domain": "example.com",   // 节点 host / SNI / Host 头，须指向本 Worker
      "uuid": "f781f727-7127-49f7-9910-228e81519e90",  // v4 UUID，前 8 位即订阅/WS 路径
      "base": true,              // 基础节点（不带 socks，走 ProxyIP/直连）
      "genG": true,              // Global 节点（走 SOCKS 落地）
      "genF": true               // fallback 节点（直连失败回退 SOCKS）
    }
  ],
  "share": { "enabled": false, "url": "" },  // 上游分享链接 https://x/api/share?key=y
  "upDomains": { "0": [0, 1] },              // 上游节点的域名分配
  "vless": { "proxyip": "ProxyIP.cmliussss.net", "proxyport": "443", "cache": 60000, "fp": "chrome" }
}
```

> 兼容旧版：单 `snippet` 字段会自动迁移成 `snippets` 数组；原项目 KV 数据可直接复用。

## 订阅与节点路径

这是本版的关键设计：**订阅路径与节点 WS 路径一致**，都是 `/{UUID前8位}`。

| 订阅地址 | 返回 | 导入 |
|---|---|---|
| `https://worker域名/{前8位}` | VLESS base64 | V2rayN / v2rayNG |
| `.../{前8位}?sb=1` | sing-box JSON | sing-box |
| `.../{前8位}?clash=1` | Clash.Meta YAML（需配 `SB`） | Clash.Meta |
| `.../{前8位}?domains=0,2` | 只选第 0、2 个优选域名 | 叠加使用 |

代理节点 WebSocket 地址：`wss://snippet域名/{UUID前8位}?ed=2560`，客户端会自动附加 `socks=` 与校验参数。

节点名含义：`Snip-默认` = 基础节点（不带 socks），`-Global` = 走 SOCKS 落地，`-fallback` = 直连失败才回退落地，`-D{n}` = 第 n 个优选域名。

## 验证记录

- `node --check` 语法检查通过
- 运行时冒烟（Node mock Cloudflare 环境）：登录页 / 登录 / 读配置 / 订阅生成 / 404 兜底全部通过
- 订阅内容确认：节点 path 为 `/{UUID前8位}?ed=2560`，UUID 前缀设计生效
- WebSocket 握手未在 Node mock 下做端到端（缺少真实 WebSocketPair），需在 Cloudflare 环境实测

## 致谢

- [eooce/Cloudflare-proxy](https://github.com/eooce/Cloudflare-proxy)
- [cmliu/CF-Workers-BPSUB](https://github.com/cmliu/CF-Workers-BPSUB)
- [frankiejun](https://github.com/frankiejun)
- [ryty1/cf_Snippets](https://github.com/ryty1/cf_Snippets)

本项目为二次开发，版权归上述原作者所有。
