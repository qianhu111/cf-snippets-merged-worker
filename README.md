# VLESS Snippet + Config-Manager 合并版 Worker

> **二次开发声明**：本项目是对 [ryty1/cf_Snippets](https://github.com/ryty1/cf_Snippets) 的**二次开发**。原项目 segplica 由 [老王 eooce](https://github.com/eooce/Cloudflare-proxy)、[CM 大佬 cmliu](https://github.com/cmliu/CF-Workers-BPSUB) 编写，后经 [饭奇骏 frankiejun](https://github.com/frankiejun) 优化，由 ryty1 整理发布。本项目在其基础上将「配置管理面板」与「VLESS WebSocket 代理片段」合并为**单一 Cloudflare Worker**，并去掉了代理侧对外部管理端的 HTTP 回调依赖。版权归原作者所有，本仓库仅作个人学习与二次开发用途。

![二次开发](https://img.shields.io/badge/二次开发-fork-blueviolet?style=flat-square)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-f6821f?style=flat-square&logo=cloudflare&logoColor=white)
![VLESS](https://img.shields.io/badge/协议-VLESS-green?style=flat-square)
![WebSocket](https://img.shields.io/badge/传输-WebSocket-blue?style=flat-square)
![Cloudflare KV](https://img.shields.io/badge/存储-KV-orange?style=flat-square)
![socks5 落地](https://img.shields.io/badge/落地-socks5-yellow?style=flat-square)
![sing-box](https://img.shields.io/badge/订阅-sing%2Bbox-blueviolet?style=flat-square)
![Clash.Meta](https://img.shields.io/badge/订阅-Clash.Meta-red?style=flat-square)
![V2rayN](https://img.shields.io/badge/订阅-V2rayN-teal?style=flat-square)
![JavaScript](https://img.shields.io/badge/语言-JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![语法检查](https://img.shields.io/badge/语法检查-node%20--check-pass-green?style=flat-square)
![运行时冒烟测试](https://img.shields.io/badge/运行时测试-6%2F6%20pass-brightgreen?style=flat-square)
![代理KV直读验证](https://img.shields.io/badge/代理KV直读-0%20外部回调-brightgreen?style=flat-square)
![许可证](https://img.shields.io/badge/许可证-原作者所有-lightgrey?style=flat-square)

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

## 部署

1. 创建 KV namespace，将 ID 填入 `wrangler.toml` 的 `[[kv_namespaces]].id`。**binding 名必须是 `CONFIG_KV`**（代码写死）。
2. 可选：在 `wrangler.toml` 的 `[vars]` 设置 `PW`（登录密码）、`AS`（接口密钥，建议改成高熵随机串）、`SB`（Clash 转换后端）。不填则用内置默认值。
3. 部署：`wrangler deploy`

### ⚠️ 关键配置

- 代理鉴权 UUID 是代码顶部常量 `T`（默认 `f781f727-7127-49f7-9910-228e81519e90`）。**面板里 snippet 的 `uuid` 必须与 `T` 一致**，否则代理侧鉴权失败。
- 原项目的 KV 数据（socks / domains / snippets / share / upDomains）通用，直接复用同一个 namespace 即可，无需重新配置。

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
