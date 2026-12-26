# 清禾后花园 · 留言板排查与升级报告

> 排查时间：2026-12-26 07:27–07:42（北京时间）
> 当前版本：v0.0.5（动效与液态玻璃安全回归，已部署到 `main`）
> 本文件记录根因、已修复项和后续升级建议。

---

## v0.0.5 · 动效与液态玻璃回归（安全实现）

v0.0.4 为排查 Via 掉层移除了大部分动效和毛玻璃。v0.0.5 在不恢复“高 GPU 占用写法”的前提下，把观感重新做回来：

- **悬浮卡片呼吸感**：卡片恢复错峰上下漂浮（`cardFloat`，只动 `translate`），并用 `::before` 径向高光做透明度呼吸（`cardGlow`）；不再使用无限 `box-shadow` 动画、`will-change` 或逐卡 `backdrop-filter`。
- **液态玻璃流动感**：`.mega::before` 与 `.lovewords::before` 增加斜向流光，只做 `transform` 位移并放在内容层**下方**，透过半透明卡片显示；4 个背景光斑恢复缓慢漂浮（径向渐变，无 `blur()`、无混合模式）；标题恢复渐变流光与光晕呼吸，计时器恢复柔和呼吸，触屏星空恢复动画。
- **毛玻璃**：基础样式中仍然不写 `backdrop-filter`；只有桌面端（`hover:hover`、`pointer:fine`、宽度 ≥900px）通过媒体查询开启真实毛玻璃。手机端用“半透明渐变 + 高光 + 流光”模拟液态玻璃，规避 Via 掉层风险。
- **加载动效**：骨架屏恢复扫光，但改为 `transform:translateX` 的合成层动画，不再动画 `background-position`。
- **其他**：情话切换去掉 `blur()`，只保留位移/透明动画；减少大面积动画重绘。

---

## v0.0.4 · 手机浏览器渲染掉层/闪屏修复（依据用户录屏）

### 现象

用户提供的 2.68 秒录屏里，页面已经加载完成且未滚动，但联系卡的**图标和文字逐渐消失**，只剩卡片空白背景；Telegram、清禾等个别卡片仍正常。这类“内容层丢失、背景仍在”的表现高度符合轻量 Android 浏览器（Via）在 GPU 内存紧张时丢弃合成层的特征。

### 根因

- 每张卡片同时叠加了 `backdrop-filter: blur(16px)`、无限 `box-shadow` 呼吸动画和 `will-change: transform`。
- `.mega`、`.capsule`、`.lovewords` 还有大面积 `backdrop-filter`；背景渐变、标题、计时器、光斑、扫光都在持续动画。
- 在 Via 这类轻量 WebView 上，这些合成层占用大量 GPU 内存，容易发生掉层/花屏/闪烁。v0.0.3 只解决了首屏重建和字体切换，未解决这个渲染层问题，所以录屏里仍复发。

### 修复

- 移除全站所有 `backdrop-filter` / `-webkit-backdrop-filter`（卡片、`.mega`、`.capsule`、`.lovewords`、弹窗、预览按钮等），改用更不透明的半透明渐变背景，保留玻璃质感的配色、圆角、高光边框和阴影。
- 去掉卡片的无限呼吸动画、`will-change: transform`、悬停扫光伪元素；悬停抬升只在桌面精细指针生效，触屏保持静态。
- 移除 `.mega::before`、`.lovewords::before` 大面积扫光；停止背景渐变动画、标题流光/呼吸、计时器呼吸、光斑模糊与漂浮动画。光斑改为径向渐变；触屏设备星空改为静态绘制，仅桌面精细指针保留星空动画。
- 加载骨架改为静态（不再扫光）；情话切换动画去掉 `blur()` 滤镜。

---

## v0.0.3 · 首页闪屏修复

### 根因

- 首次打开（无缓存）时，页面先用默认配置渲染 12 张卡片，`/data`、`/sj` 返回后又把整个 `#grid` 清空重建，卡片出现一次明显闪动。
- 字体 `lxgw.woff2` 约 600ms 后才加载完成，`font-display:swap` 会在首屏渲染后替换系统字体，导致标题、卡片文字重排闪一下。
- 情话轮播遇到超长句时会多占一行，底部卡片高度偶发 +25px 跳动。

### 修复

- 无缓存时先显示 HTML 内置的 **5 张骨架卡**，等配置返回后只渲染一次真实卡片，不再先展示默认值再替换。
- 有缓存时立即显示缓存；配置变化只通过 `updateConfigUI()` **原位更新**卡片副标题和文本卡内容，不重建节点。
- 字体增加 `<link rel="preload">` 并改为 `font-display:optional`，避免首屏渲染后的二次字体切换；系统字体下分组标题也做了宽度适配。
- 情话舞台 `.lw-stage` 预留 3 行高度，1/2/3 行情话切换不再引起卡片高度抖动。

---

## v0.0.2 · 联系卡点击与跳转修复

### 根因

- v0.0.1 的卡片在 `pointerup` 里直接执行业务动作，浏览器随后还会补发一次原生 `click`。
- 分组弹层打开后，补发的 `click` 落在刚出现的弹层上：点中了账号就会“微信直接复制一个号 / QQ 直接开网页”，点到遮罩就“没反应”，位置不同导致“小火箭时好时坏”。
- 卡片持续上下浮动、toast 可拦截点击，加重了不稳定。

### 修复

- 卡片改用**原生 `click`** 触发动作；pointer 事件只保留水波纹和管理员 650ms 长按编辑，长按后抑制一次 click。
- 移除卡片上下浮动动画；给 toast 加 `pointer-events:none`，不再挡住下方按钮。
- **WeChat**：点分组卡只打开选择弹层；选择账号后才复制该账号并唤起微信，提示中写明复制的账号。
- **QQ**：识别 4 个 `qm.qq.com` 邀请短链对应的 QQ 群号，优先用 `mqqapi://card/show_pslcard?...&card_type=group&source=qrcode` 直接唤起 QQ；1.6 秒内页面仍可见才回退到网页。卡片名改为“QQ群”。
- **Signal**：用户名改用 `https://signal.me/#eu/<username>`（原来错用手机号的 `#p/`），纯手机号仍用 `#p/`。
- **电话/邮箱**：先复制并提示“号码已复制 / 邮箱已复制”，再打开拨号或邮件应用；Telegram、浮光等外链增加“正在打开…”提示。
- 保留联系卡分组、管理员在分组弹层中编辑每个账号的能力。

---

## v0.0.1 · 第一轮体验升级

- **滚动修复**：去掉 `html,body` 的 `height:100%`，解决实际滚动落在 `body`、`window.scrollTo` 无效的问题；恢复文档级滚动。
- **联系卡精简**：21 张联系卡合并为 11 张。Signal ×2、WeChat ×6、QQ ×4、清禾 ×2 分别合并成带数量角标的分组卡片，点击弹出底部选择弹层；管理员可在弹层内直接编辑每个账号。移动端 Email 改为全宽显示。
- **留言去嵌套滚动**：移除 `.msgs` 的 600px 内部滚动；初始展示最新 3 条，每次“加载更多”追加 5 条。
- **触控优化**：留言操作按钮高度 ≥40px，图标/图片按钮 ≥40px，发送按钮 ≥42px，回复操作 ≥34px。
- **首屏优化**：卡片使用缓存/默认值立即渲染，`/data`、`/sj` 与 `/msgs` 并行加载；配置成功后写入 `localStorage`（`qh_config_v1`）用于下次秒开。
- **字体优化**：新增 WOFF2 子集 `font/lxgw.woff2`（约 1.6MB，覆盖 GB2312 与页面用字），原 25MB TTF 保留作兜底。
- **版本标识**：页脚显示 `v0.0.1`，页面 `<meta name="version" content="0.0.1">`。

---

## 一、留言为什么加载失败

### 结论

**直接原因：Cloudflare Worker 免费版每日请求额度已用完（Error 1027 / `workers_daily_limit`）。**

实测证据（2026-12-26 07:27 北京时间 / 2026-12-25 23:27 UTC）：

```text
GET https://rapid-mud-b3f5.zkaydhl.workers.dev/msgs
HTTP 429
{
  "title": "Error 1027: This website has been temporarily rate limited",
  "detail": "The site owner has exceeded their Workers free tier daily request limit. The limit resets at midnight UTC.",
  "error_code": 1027,
  "error_name": "workers_daily_limit"
}
```

额度重置时间：**UTC 00:00 = 北京时间 08:00**。到点后 Worker 恢复正常，无需改代码。

### 为什么页面只说“留言加载失败”

1. Worker 额度耗尽后，Cloudflare 返回的 429 错误响应**没有带 `Access-Control-Allow-Origin` 响应头**。
2. 页面在 `https://zkaydhl.github.io`，Worker 在另一个域，浏览器会先按跨域规则拦截，前端 `fetch` 收到的是 `TypeError: Failed to fetch`，拿不到 429 和错误详情。
3. 原代码把所有异常都显示成统一文案“留言加载失败”，没有区分额度、网络、权限等原因。

真实浏览器实测日志：

```text
Access to fetch at 'https://rapid-mud-b3f5.zkaydhl.workers.dev/msgs'
from origin 'https://zkaydhl.github.io' has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present on the requested resource.

留言加载失败 TypeError: Failed to fetch
```

同一时刻 `/data`、`/sj` 也因相同原因失败，所以页面里的卡片回退到源码内置默认值，`sj` 文本卡片为空——只是这两处错误被静默吞掉了，不如留言失败明显。

### 为什么会超额

- 每次打开页面固定请求 3 次 Worker：`/data`、`/sj`、`/msgs`。
- 每条留言新增、删除、点赞、回复都会把**整份 `MSGS` 数组** POST 回 Worker，点赞一次也会上传全部历史留言（含内联 base64 图片）。
- Worker 地址公开在前端，`/msgs` 的 POST 没有任何服务端鉴权，任何人都能直接刷请求或改写留言数据。
- 需在 Cloudflare 控制台确认是自然访问、爬虫还是异常流量；前端代码中没有发现定时轮询或死循环请求。

### 本次前端侧的处理

- 能读到 429 时：显示“今日留言额度已用完”、Error 1027、北京时间 08:00 重置，并预约到点后自动重试。
- 读不到响应（真实跨域场景）：显示“暂时连不上留言服务”，明确列出“跨域响应头缺失或 Cloudflare 免费额度用完”的可能，并提示 08:00 重置。
- 失败时禁用发送按钮、保留草稿；已有留言的静默刷新失败时保留原列表并提示；加载失败提供“重新加载”。
- 增加“共 N 条留言”、骨架屏、空状态引导，输入不再莫名其妙丢失。

> 前端不能提升 Worker 的免费额度。额度恢复前，线上留言仍会走错误提示状态；要在额度用完后继续可用，需要升级 Worker 方案或改后端，见第三节。

---

## 二、已完成的改动

### 1. 留言板 UI 重做

- **头部**：胶囊图标、标题、副标题、留言计数、“刷新”按钮。
- **发布框**：
  - 昵称输入 + 字数统计（`0/2000`），接近上限变色。
  - 图片改为**缩略图预览 + 可单独移除**，不再把几万字符的 base64 直接塞进文本框。
  - 最多 3 张图片、单张 ≤ 8MB，自动压缩为最长边 1080px 的 JPEG（0.82）。
  - “发送留言”渐变按钮：空内容/图片处理中/同步中/服务离线时禁用，带发送图标。
  - 支持 `Ctrl / ⌘ + Enter` 发送；移动端提示自动隐藏。
- **留言卡片**：
  - 按昵称生成渐变头像首字；昵称、时间、正文层级更清楚。
  - 点赞、回复、删除按钮均为带图标的胶囊按钮；删除按钮使用红色弱强调，并靠右对齐。
  - 仅本人或管理员看到删除按钮；回复中的删除按钮同样按权限显示。
  - 新留言有高亮入场动画，删除带淡出动画。
- **回复**：
  - 打开回复框自动聚焦；支持 `Enter` 发送、`Shift+Enter` 换行。
  - 回复草稿在点赞等重渲染操作后**不会丢失**；发送失败时保留输入并保持回复框打开。
  - 记住上次回复昵称（本机 localStorage）。
- **确认弹窗**：用站内玻璃拟态弹窗替代原生 `confirm()`，带标题、内容摘要、取消/确认按钮和焦点恢复。
- **状态页**：骨架屏加载、空留言引导、额度/网络/权限/服务异常分类提示。
- **响应式与暗色**：移动端头部保持单行；浅色/深色模式都补充了新组件样式。
- **可访问性**：按钮全部改为 `<button>`，新增 `aria-label`、`aria-pressed`、`aria-busy`、`aria-live`、弹窗 `role="dialog"`；联系人卡片支持键盘 `Enter/Space` 操作。

### 2. 前端 bug 修复

| 问题 | 处理 |
|---|---|
| 发布/删除/回复失败后本地数据不回滚，界面与服务器不一致 | 统一保存操作前快照；失败后恢复 `MSGS` 与界面，并提示“已恢复原内容” |
| 同步进行中仍可点赞/删除/回复，可能丢数据 | 所有写操作加 `busy` 守卫；删除、点赞、回复、删除回复均已覆盖 |
| 初始留言尚未加载完就能发帖，可能用空列表覆盖云端数据 | 发送按钮在 `loadState !== 'ok'` 时禁用；`postMsg` 再校验 |
| 刷新与写操作并发，旧 GET 响应覆盖新数据 | 用 `msgsRevision` 识别过期加载响应并忽略 |
| 刷新失败会把已显示的留言清空成错误页 | 静默刷新失败时保留列表，只弹 toast 提示 |
| 删除时另一个请求正忙，界面已消失但服务器未删 | 写前检查 + 快照回滚 |
| 回复框打开时点赞/发新留言导致草稿被重渲染清空 | 回复昵称和内容进入 `replying` 草稿状态，重渲染自动回填 |
| 删除嵌套回复时假定数据结构一定完整，坏数据会抛异常 | 逐级校验索引和目标对象，目标失效时提示并重绘 |
| 时间戳为空/非法时显示成 1970 年 | `fmtTime` 校验有限正数，非法时回退到原始时间字符串 |
| `[img]javascript:...[/img]` 等非图片协议被拼进 `src` | 仅允许 `http(s)` 和受支持的 `data:image/*`/`data:video/*`；`loading="lazy"`、`referrerpolicy="no-referrer"` |
| 图片处理失败时创建的对象 URL 不释放 | 在 `finally` 中 `revokeObjectURL` 并关闭 ImageBitmap |
| 剪贴板 API 不可用时仍提示“已复制” | 增加 `execCommand('copy')` 兜底，并如实提示结果 |
| 管理员改卡片/文本失败后，界面保留未保存内容 | 保存失败自动回滚界面值；文本卡片未变化时不再空发保存请求 |
| 外链 `window.open` 未带 `noopener` | 统一加 `noopener,noreferrer` |
| 星空画布在高分屏发糊 | canvas 按 `devicePixelRatio`（上限 2）缩放 |
| 管理员登录 HTTP 200 的 `{ok:false}` 被误判成连接失败 | `apiPost` 始终保留 HTTP status；错误密码提示“密码错误，请重试”，断网/429/5xx 分别提示；登录按钮增加“验证中…”禁用态 |

### 3. 交互与草稿

- 输入昵称/内容会防抖保存到 `localStorage`（`qh_draft_v2`），刷新或误关页面后可恢复；发送成功才清除。
- 图片、昵称、文字、回复草稿互相独立，不会因为一次失败全部清空。
- 刷新按钮不会在同步/回复过程中破坏当前编辑状态。

---

## 三、仍存在的 Bug 与升级建议

### P0：建议尽快处理

1. **Worker 每日额度与错误响应 CORS**
   - 当前：免费版 100,000 请求/天，用完后所有接口 429，且错误响应缺 CORS 头，前端只能看到“失败”。
   - 建议：
     - 在 Cloudflare 控制台查看用量、确认是否有异常流量。
     - 若要稳定使用，升级 Workers Paid（约 US$5/月）或把读流量移到静态缓存/其他后端。
     - **所有响应**（包括 4xx/5xx、429、OPTIONS 预检）统一加：
       `Access-Control-Allow-Origin: https://zkaydhl.github.io`、`Vary: Origin`，并携带 JSON 错误体和 `Retry-After`。
   - 短期内可把 `/data`、`/sj` 合并为一个 `/bootstrap`，并在 GET 上加 `ETag`/Cache API，减少每次访问的 Worker 请求数（3 次 → 1–2 次）。

2. **`/msgs` 写接口缺少服务端鉴权，存在整库被改写/删除的风险**
   - 现状：客户端把整份 `{ msgs: MSGS }` POST 给 Worker；`uid` 由浏览器随机生成并存在 localStorage，删除权限判断发生在浏览器里。
   - 风险：会写 HTTP 请求的人可以伪造管理员 token、任意 uid，或直接提交一份新的 `msgs` 数组，覆盖/删除全部留言、清空点赞和回复。前端隐藏删除按钮不构成安全边界。
   - 建议：服务端必须校验身份和归属；每条留言/回复用独立接口操作；管理员接口与游客接口分离。可让 Worker 签发带过期时间的 HMAC 游客令牌/管理员短期会话，服务端校验 `uid` 属于该令牌，不再信任请求体里的 `uid`。

3. **整份数组覆盖造成并发丢更新**
   - A、B 同时打开页面，A 发帖后，B 点赞：B 用自己内存里的旧数组覆盖，A 的留言被吃掉。
   - 当前前端的 `busy` 只能避免同一标签页重复提交，无法解决多用户并发。
   - 建议：改用单条粒度接口 + 数据库事务/条件更新：
     ```text
     GET    /msgs?limit=20&cursor=...
     POST   /msgs                    { nick, text, images? } → 服务端生成 id/ts
     DELETE /msgs/:id                校验作者或管理员
     POST   /msgs/:id/likes          服务端按身份去重/切换
     POST   /msgs/:id/replies        { nick, text }
     DELETE /msgs/:id/replies/:rid
     GET    /bootstrap               { data, sj, msgs } 或配置本地缓存
     ```

### P1：体验、安全与成本

4. **图片内联 base64 存在单值体积膨胀**
   - 每条留言最多 3 张、每张压缩后仍可达几百 KB，所有图片都拼在整份 JSON 里；点赞/回复一次就上传整套数据，KV/D1 和请求体都会变大。
   - 建议：图片上传到 R2（或独立对象存储），留言只存 URL；服务端限制单条/单日上传体积和数量。当前前端已限制 3 张、1080px、单张压缩后约 ≤ 900KB，但这只是止血。

5. **EmailJS 公钥暴露在前端**
   - `MAIL_NOTIFY` 里的 serviceId/templateId/publicKey 任何人都能看到并调用，可能被刷邮件、消耗额度。
   - 建议：把邮件通知移到 Worker 内，在服务端做频率限制；或在 EmailJS 后台配置域名白名单和模板限制。

6. **配置读取失败被静默吞掉**
   - `/data`、`/sj` 失败时页面直接回退默认值，用户不知道联系人是否过期、文本是否为空。
   - 建议：启动时展示配置加载失败提示；使用 `stale-while-revalidate` 缓存上次可用配置。

7. **管理员会话缺少校验**
   - 现在 `ADMIN = !!localStorage.qh_session`，token 过期/失效后仍显示管理模式，直到保存时才失败。
   - 建议：增加 `/admin/me` 或统一在收到 401 时清除本地会话、刷新界面；token 设过期时间。

8. **“隐藏”的联系人只是隐藏了卡片副标题**
   - `DEFAULTS` 和 `cardMeta` 把所有联系方式/链接/钱包地址写在前端源码里，`hide:true` 只控制是否显示副标题，点击卡片仍能触发复制/打开。任何访客都能查看源码拿到这些值。
   - 若这些信息只应对特定人可见，需要从公开源码移除，改由 Worker 鉴权后返回。否则至少不要把它当成隐私保护。

9. **CSP 与内联脚本**
   - 页面大量使用内联 `<script>` 和 `onclick`，限制后续启用严格 CSP。建议把脚本拆到独立文件，用事件监听绑定；配置 `Content-Security-Policy`，并确保 Worker 只允许站点来源跨域。
   - 现有 `esc()` + 媒体 URL 白名单已降低 XSS 面，但服务端仍需独立校验长度、类型和 HTML 内容。

10. **错误提示是“读屏友好”的，但弹窗还缺完整焦点陷阱**
    - 已补充 `role="dialog"`、`aria-modal`、Esc 关闭、确认框焦点恢复。后续可加 Tab 焦点循环，避免键盘焦点跑到遮罩后面。

### P2：性能、兼容与维护

11. **字体与音乐体积**
    - v0.0.1 已将字体改为约 1.6MB 的 WOFF2 子集（GB2312 + 页面用字），原 25MB TTF 保留作兜底；音乐 `music/bgm.mp3` 仍为 12MB，后续可压缩码率。
    - 背景音乐 `preload="none"` 做得对，可再做码率压缩或提供开关记忆。

12. **旧数据文件未被页面引用**
    - `data.js`、`sj.js`、`TimeCapsule.js` 里是 `window.__data` 等未在 `index.html` 中使用的加密/编码字符串，像是历史备份或另一套方案留下的文件。建议确认用途后清理或补文档，避免误部署泄密。

13. **二维码依赖第三方 `api.qrserver.com`**
    - 第三方接口不可用或被墙时二维码打不开，也会把当前 URL 发给第三方。可换成本地 QR 库生成 data URL。

14. **README 缺少部署说明**
    - 建议补充 Worker 地址、KV/D1 绑定、管理员密码配置、CORS 允许源、配额告警、重置时间等，避免下次换环境时再次踩坑。
    - 增加 Cloudflare 用量告警（例如 70%/90% 阈值）或 Uptime 监控。

15. **建议加入自动化测试**
    - 本次已用 Playwright + 本地 Mock Worker 覆盖 60 项回归断言；v0.0.1 第一轮升级另加 40 项断言（滚动、缓存、字体、联系卡分组、分页、触控尺寸、版本号）；建议把这套流程接入 CI。

---

## 四、推荐的 Worker 数据模型（参考）

```sql
-- D1 / SQLite 示意
CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  author_id TEXT NOT NULL,          -- 服务端签发的匿名身份 ID，而非前端自报 uid
  nick TEXT NOT NULL,
  body TEXT NOT NULL,               -- 纯文本或受限 UBB，服务端二次校验
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);
CREATE TABLE replies (
  id TEXT PRIMARY KEY,
  message_id TEXT NOT NULL,
  parent_id TEXT,                   -- 支持嵌套回复
  author_id TEXT NOT NULL,
  nick TEXT NOT NULL,
  body TEXT NOT NULL,
  created_at INTEGER NOT NULL
);
CREATE TABLE likes (
  message_id TEXT NOT NULL,
  author_id TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  PRIMARY KEY (message_id, author_id)
);
CREATE TABLE media (
  id TEXT PRIMARY KEY,
  message_id TEXT NOT NULL,
  object_key TEXT NOT NULL,         -- R2 对象 key
  mime TEXT NOT NULL,
  bytes INTEGER NOT NULL
);
```

关键点：

- 写接口只收**本次变化**（一条留言、一次点赞、一条回复），不再收整库数组。
- `author_id`、`created_at`、`id` 由服务端生成；删除/编辑按 `author_id` 或管理员会话校验。
- 读取按游标分页；图片走 R2 URL；列表接口返回体不再携带 base64。
- 错误统一 JSON：`{ "ok": false, "code": "QUOTA_EXCEEDED" | "UNAUTHORIZED" | ..., "message": "..." }`，并确保 CORS 头在所有分支都存在。

---

## 五、验证记录

- 测试环境：Chromium 139（headless）+ 本地 Mock Worker + 真实静态文件。
- 结果：原有回归 60 项、第一轮升级专项 42 项、v0.0.2 联系卡专项 41 项、v0.0.3 防闪屏专项 19 项，共 **162 项断言全部通过**。
- v0.0.4 补充验证：全站 `backdrop-filter` 数量为 0；Chromium 软件合成模式下连续 8 帧截图字节级完全一致；线上触摸与功能回归 22 项通过。
- 覆盖场景：
  - 初始加载、计数、只读权限、空状态、加载态；
  - 发帖成功 / 失败回滚 / 输入保留；
  - 删除取消、确认、服务端成功、失败回滚；
  - 图片压缩、预览、移除、下限（最多 3 张）、图片消息发布；
  - 回复自动聚焦、失败保留、删除、草稿在重渲染后保留；
  - 点赞失败回滚；
  - XSS 输入转义与危险媒体 URL 拦截；
  - 草稿跨刷新恢复；
  - HTTP 429（可读 CORS）、真实跨域 429（不可读 CORS）、静默刷新失败、重试恢复；
  - 管理员可见全部删除按钮；
  - 联系卡在触摸下打开分组弹层且不被 click-through 关闭；微信选号复制并唤起；Signal 用户名 `/eu/` 链接；QQ 群号映射与 `mqqapi` scheme；清禾链接复制；浮光/Telegram 外链；toast 不再拦截点击；
  - 无缓存首屏先骨架后单次渲染；有缓存配置刷新原位更新不重建节点；系统字体下分组标题不截断；情话高度稳定；字体 preload + optional；
  - 移动端/桌面端浅色与深色截图（无横向溢出）。

> 2026-12-26 08:01（北京时间）复测：Worker 已恢复，`GET /msgs`、`/data`、`/sj` 均返回 200 且带 `Access-Control-Allow-Origin: *`；`OPTIONS /admin/login` 返回 204；错误密码返回 HTTP 200 `{ "ok": false }`，新版页面提示“密码错误，请重试”。改动已推送到 `main` 分支。
