# VLESS Snippet + Config-Manager 合并版 Worker

> **二次开发声明**：本项目是对 [ryty1/cf_Snippets](https://github.com/ryty1/cf_Snippets) 的**二次开发**。原项目 segplica 由 [老王 eooce](https://github.com/eooce/Cloudflare-proxy)、[CM 大佬 cmliu](https://github.com/cmliu/CF-Workers-BPSUB) 编写，后经 [饭奇骏 frankiejun](https://github.com/frankiejun) 优化，由 ryty1 整理发布。本项目在其基础上将「配置管理面板」与「VLESS WebSocket 代理片段」合并为**单一 Cloudflare Worker**，并去掉了代理侧对外部管理端的 HTTP 回调依赖。版权归原作者所有，本仓库仅作个人学习与二次开发用途。

![stars](https://img.shields.io/github/stars/qianhu111/cf-snippets-merged-worker?style=flat-square)
![forks](https://img.shields.io/github/forks/qianhu111/cf-snippets-merged-worker?style=flat-square)
![license](https://img.shields.io/badge/license-original%20authors-lightgrey?style=flat-square)
![language](https://img.shields.io/badge/language-JavaScript-f7df1e?style=flat-square)
![fork](https://img.shields.io/badge/fork-二次开发-blueviolet?style=flat-square)

---

## 这个仓库做了什么

把原项目里**分开部署的两个组件**合并成**一个 Worker**：

| 原项目 | 部署方式 | 合并后 |
|---|---|---|
| `config-manager-kv.js` | Worker + KV（管理面板、订阅生成、SOCKS 同步） | 合入同一个 Worker 的 HTTP 路由 |
| `vless-50片段可用.js` | Snippet（VLESS WebSocket 代理核心） | 合入同一个 Worker，按 `Upgrade: websocket` 分流 |

**核心改动（性能不降反升）**：原代理片段通过 `fetch(CU + '/api/socks?index=N')` 回调外部管理端拿落地配置；合并后 `getSocksConfig()` **直接读取同一个 `CONFIG_KV`**，省掉一次跨 Worker 的 HTTP 往返，并保留 isolate 级内存缓存（`scC` + `CD=60s`）。

其余代理逻辑（连接复用 `rcw`、Stream 管线、early data 0-RTT、SOCKS5 落地、ProxyIP 回退、DNS 转发）与订阅/面板逻辑均**逐字保留**，未改动行为。

## 功能

- Web 管理面板：片段 / 优选域名 / SOCKS 落地 / 上游分享 的增删改、拖拽排序、导入导出、落地在线检测
- 订阅输出：VLESS base64（V2rayN）、sing-box JSON、Clash.Meta（需配置转换后端）
- 代理核心：VLESS over WebSocket，支持直连 / ProxyIP / SOCKS5 落地 / fallback 回退，UDP 仅 DNS（8.8.4.4:53）
- 分享与上游同步：遮蔽落地配置的分享链接、上游节点拉取与 relay token 换取
- Cookie 鉴权面板（HMAC-SHA256 令牌，7 天有效）、API-Key 接口鉴权

## 部署（详细）

### 方式一：Wrangler CLI（推荐）

本机需 Node.js >= 18，全局安装 wrangler 4：

```bash
npm install -g wrangler
wrangler login
```

**第 1 步：创建 KV namespace**

```bash
wrangler kv namespace create CONFIG_KV
```

命令会输出一个 `id`，记下来。**变量名必须是 `CONFIG_KV`**（代码里写死，改成别的会读不到配置）。

**第 2 步：填写 wrangler.toml**

仓库自带的 `wrangler.toml`：

```toml
name = "vless-snip-merged-worker"
main = "worker.js"
compatibility_date = "2025-01-01"
compatibility_flags = ["nodejs_compat"]

[[kv_namespaces]]
binding = "CONFIG_KV"
id = "把第 1 步的 id 填这里"
```

把 `id` 换成刚才的值。`binding` 一行不要动。

**第 3 步：设置变量（可选但强烈建议）**

变量可以写在 `wrangler.toml` 的 `[vars]` 里，也可以用 secret（推荐，密码/密钥不进代码）：

```bash
# 用 secret 方式（推荐）
wrangler secret put PW    # 输入你的面板登录密码
wrangler secret put AS    # 输入高熵接口密钥，例如 32 位随机串
# SB 可选，clash 订阅转换后端地址
```

不设置也能跑，但会用到内置默认密码 `abc123456` 和默认密钥 `snip-sync-2024`，**公网部署务必改掉**。详见下方「变量说明」。

**第 4 步：部署**

```bash
wrangler deploy
```

成功后会打印 `https://vless-snip-merged-worker.<你的账号>.workers.dev`，浏览器打开应看到登录页。

**第 5 步（可选）：绑定自定义域名**

在 `wrangler.toml` 末尾加：

```toml
[[routes]]
pattern = "your-domain.com/*"
zone_name = "your-domain.com"
```

再 `wrangler deploy`，并到 Cloudflare DNS 把该域名解析到 Worker（橙云代理）。

### 方式二：Cloudflare Dashboard（不用命令行）

1. Workers & Pages → Create → Hello World 模板，随便命名，Create。
2. 进入 Worker → 编辑代码，把本仓库 `worker.js` 全文粘贴进去，Deploy。
3. Workers & Pages → KV → Create namespace，名字随意。
4. 回到 Worker → Settings → Bindings → Add → KV Namespace，**Variable name 填 `CONFIG_KV`**，选中刚建的 namespace，Save。
5. Settings → Variables → 添加 `PW` / `AS` / `SB`（可选，见下）。
6. 重新 Deploy 使绑定生效。

> 改代码或改绑定后都要重新 Deploy。Dashboard 里改 KV 数据不需要重新部署（Worker 是实时读 KV 的）。

## 变量说明

代码里分两类配置：**环境变量**（部署时设一次）和 **KV 配置数据**（面板里随时改）。

### 环境变量（env / `[vars]` / secret）

| 变量 | 默认值 | 说明 |
|---|---|---|
| `PW` | `abc123456` | 管理面板登录密码。留空则面板免登录（`isAuth` 直接放行），**公网务必设置**。 |
| `AS` | `snip-sync-2024` | API / 分享密钥。用于 `/api/sync`、`/api/share`、`/api/socks` 等接口的 `key` 参数校验，也是面板分享链接里的 key。建议高熵随机串。 |
| `SB` | 空 | Clash 订阅转换后端地址（如 `https://sub.example.com`）。配置后订阅路径加 `?clash=1` 才会返回 Clash.Meta YAML；不配置则该功能返回 503。 |

优先级：环境变量 > 默认值。用 `wrangler secret put` 设的值不会出现在 `wrangler.toml` 里，更安全。

### 代码内硬编码常量（改了要重新部署）

| 常量 | 默认值 | 说明 |
|---|---|---|
| `T` | `f781f727-7127-49f7-9910-228e81519e90` | 代理鉴权 UUID。客户端连接时用它的字节校验 VLESS 包头。**必须与面板 snippet 里填的 `uuid` 一致**，否则连接报 `invalid user`。 |
| `FA` / `FP` | `ProxyIP.cmliussss.net` / `443` | 直连失败时的 ProxyIP 落地（回退用）。改成你自己的优选 IP 或留空（留空则直连失败直接关连接）。 |
| `CD` | `60000` | socks 配置的 isolate 内存缓存时长（毫秒）。`0` = 每次连接都读 KV。 |
| `KV_KEY` | `config` | KV 里存配置的键名，固定值，一般不用改。 |

### KV 配置数据（面板里管理，结构说明）

KV 中 `config` 键是一个 JSON 对象，面板的所有增删改最终都写回它：

```jsonc
{
  "socks": [                        // SOCKS5 落地节点
    {
      "region": "新加坡",            // 地区名，用于节点名 Snip-{region}
      "config": "user:pass@1.2.3.4:1080",  // 落地串，支持无认证 host:port（默认 1080）
      "note": "备注",                // 追加到节点名
      "disabled": false,            // true = 不出现在订阅/同步
      "domains": [0, 1]             // 可选：该落地绑定的优选域名索引；空/缺省 = 用全部域名
    }
  ],
  "domains": [                      // 优选域名（节点 server / SNI）
    { "domain": "example.com", "disabled": false }
  ],
  "snippets": [                     // 片段，每个对应一条订阅路径 /{uuid前8位}
    {
      "name": "我的片段",
      "domain": "example.com",      // 节点的 host / SNI / Host 头
      "uuid": "f781f727-7127-49f7-9910-228e81519e90",  // 必须等于代码常量 T
      "base": true,                 // 是否生成基础节点（不带 socks）
      "genG": true,                 // 是否生成 Global（走 SOCKS 落地）节点
      "genF": true                  // 是否生成 fallback（直连失败回退）节点
    }
  ],
  "share": { "enabled": false, "url": "" },  // 上游分享（url 形如 https://x/api/share?key=y）
  "upDomains": { "0": [0, 1] }      // 上游节点的域名分配，key 是上游序号
}
```

> 兼容旧版：面板读到旧的单 `snippet` 字段会自动迁移成 `snippets` 数组。原项目的 KV 数据可直接复用，无需重配。

## 订阅地址怎么用

面板「订阅」区会显示每个 snippet 的链接，格式为 `https://你的worker域名/{uuid前8位}`：

| 参数 | 返回内容 | 导入客户端 |
|---|---|---|
| 无参数 | VLESS 链接的 base64 文本 | V2rayN / v2rayNG |
| `?sb=1` | sing-box 完整 JSON 配置 | sing-box |
| `?clash=1` | Clash.Meta YAML（需配 `SB`） | Clash.Meta / Meta 内核 |
| `?domains=0,2` | 只选第 0、2 个优选域名 | 叠加在上面任一格式上 |

节点名里的 `-Global` 表示走 SOCKS 落地，`-fallback` 表示直连失败才回退落地，`Snip-默认` 是不带 socks 的基础节点。

## 验证记录

合并后在工作机上用 Node mock Cloudflare 运行时做了验证（见徽章）：

- `node --check` 语法检查通过
- 运行时冒烟测试 6/6：登录页、登录、读配置、订阅生成（`/f781f727`）、SOCKS API、404 兜底
- 代理路径 spy `fetch`：外部 HTTP 回调次数 = **0**，确认 socks 配置走 KV 直读

> 注：WebSocket 握手在 Node mock 下因测试桩缺少 `WebSocketPair.accept()` 返回 500，属测试桩限制，非 Worker 代码问题；该错误发生在 KV 直读成功之后，不影响"无外部回调"结论。真实 Cloudflare Workers 环境需自行端到端验证。

## 致谢

- [eooce/Cloudflare-proxy](https://github.com/eooce/Cloudflare-proxy)
- [cmliu/CF-Workers-BPSUB](https://github.com/cmliu/CF-Workers-BPSUB)
- [frankiejun](https://github.com/frankiejun)
- [ryty1/cf_Snippets](https://github.com/ryty1/cf_Snippets)

本项目为二次开发，版权归上述原作者所有。
