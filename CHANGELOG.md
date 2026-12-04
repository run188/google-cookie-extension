# Google Cookie Exporter（浏览器扩展）

自动识别浏览器当前登录的 Google 账号，一键导出 cookies 为 `<email>_cookies.json`，
格式与 pipeline 的 `mk_session` / `AcctSession` 直接兼容（数组，含
`name/value/domain/path/secure/httpOnly/sameSite/expires`）。

## 安装

1. Chrome 打开 `chrome://extensions`
2. 右上角开启「开发者模式」
3. 「加载已解压的扩展程序」→ 选择本目录（含 `manifest.json` 的那一层）
4. 点工具栏扩展图标即可使用

## 使用

- 弹窗自动列出当前浏览器登录的全部 Google 账号（AccountChooser 取证，
  失败时回退 ACCOUNT_CHOOSER cookie 解码），并显示登录态是否有效
- 勾选导出范围：accounts / one / play / payments（共享的 `.google.com`
  登录态 cookies 始终包含，缺了无法鉴权）
- 「导出」单个或「全部导出」——文件落到 `下载目录/google_cookies/<email>_cookies.json`

## 对接 pipeline

```bash
cp ~/Downloads/google_cookies/xxx@gmail.com_cookies.json accounts/
GCK=accounts/xxx@gmail.com_cookies.json ...
```

## 注意

- 同一浏览器会话的多账号共享同一套 cookies——用 `/u/N/` 的 authuser 区分
  账号（u/0 为第一个登录的）。所以多账号导出文件内容相同、文件名不同，属正常
- 导出的 SID 系 cookies 有效期通常数周，过期需重新导出
- Chrome 可能把 SID/HSID/APISID 存成 host-only 的 `google.com`；1.0.1 起会额外查询 `https://google.com/` 并保留该域 cookie
- Chrome 119+ 还可能把 Google 登录 cookie 放进 partitioned store；`chrome.cookies.getAll()` 默认只返回未分区 cookie，1.0.2 起会按每个 Google 顶层站点带 `partitionKey` 再查一遍，并在导出中保留 `partitionKey`
- 多账号导出仍是同一套 cookie；要操作某个账号，先在 Chrome 切到该账号并打开 Play，或使用对应 `authuser=N`
- 1.1.0：后台 `webRequest` 抓 `google.com` 请求的真实 `Cookie` 头，导出时与 `chrome.cookies` 合并；这是绕开 partitioned/HostOnly 盲区、拿到 Play 实际会话的路径。重载扩展后先打开/刷新一次 Play，再导出
- 1.1.1：修复 popup 打开时缓存账号卡片被异步检测的空结果擦掉导致的闪烁；CK 不完整时显示说明和“打开/刷新 Play 页面”按钮，点击后打开 Play 并关闭 popup，方便重新捕获
- 1.1.2：修复有缓存卡片时点“刷新”会先清空列表、检测结果相同又不重建导致一直停在 skeleton；现在保留卡片并显示“已刷新”反馈
- 1.2.0：不再把“cookie 里还有 SID”当作登录有效；每次刷新用 Play 页面 `oPEP7c` 真实探测当前会话。Chrome 同一 profile 只有一个共享 SID，扩展只允许导出当前账号，其他账号标为“非当前会话 · 切换后导出”，避免把 u/0 的 ck 命名成另一个邮箱
- 1.2.1：后台同时抓 `Set-Cookie`（保留 payments.google.com 的 host-only/HttpOnly 属性）；popup 记录并显示 `PLAY_ACTIVE_ACCOUNT` 的 `u/N`，增加“打开 Payments 页面”按钮。绑卡/订阅前需要在目标账号激活状态下打开 Play 和 Payments 各一次，再导出
- 1.3.0：选中账号卡片点“准备导出”会写入 pending 并打开 Play（`authuser=u/N`）和 Payments（`/gp/w/u/N/home`）；回到扩展后若 Play 会话 + SID + payments cookie 都检测完整，自动下载 `<email>_cookies.json`。非当前账号的按钮改为“切换账号”，打开 AccountChooser
- 1.3.1：修复“Play 有效就显示登录有效”的误判。popup 现在额外请求 `payments.google.com/gp/w/u/N/home`，把 CookieMismatch/登录跳转标成 Payments 被拒；状态和自动导出都必须同时满足 Play 有效 + payments 通过 + payments 域 cookie + SID 完整
- 1.3.2：实测 payments 的 `/home` 会 404，入口改为 `/home/settings`；同时识别 `/home/reauthprompt` 和“需完成验证/验证是您本人”页面，标成 Payments 未通过，不能导出或绑卡
- 1.3.3：修复打开 popup 先用缓存 `u/N` 就允许点击的问题。检测完成前按钮显示“检测中…”并禁用，防止把旧的 u/0 链接发给实际已切到 u/1 的账号；检测完成后才允许打开 Play/Payments
- 1.3.4：修复 cookie 合并只按名字去重的问题。`.google.com` 和 `.play.google.com` 都有 `OSID/__Secure-OSID`，旧逻辑会把 play 域的 host cookie 当重复项丢掉，导致导出的 ck 在 Play 能过、payments 却 CookieMismatch。现在按 `name|domain|path` 去重，并在导出时重新 collect，避免 popup 先打开、后访问 payments 时用到旧快照
- 1.3.5 回归问题：把请求头里的共享 `SID/PSID` 复制成每个 host 自己的 cookie，导致 Play/Payments 请求携带几十个互相冲突的 `SID`，u/1 和 u/3 都 CookieMismatch。1.3.6 已撤回这个 host 复制，只保留 `.google.com` 共享会话；chrome.cookies 当前值仍优先于旧 captured 头
- 1.0.2：修复 CHIPS 分区 cookie 丢失——Google 在第三方上下文（嵌入登录 iframe 等）
  重写 SID/HSID/APISID/SIDCC 时会带 Partitioned 属性存进分区存储，`getAll` 默认
  不返回。现用 `partitionKey` 匹配分区合并导出（DevTools 能看到但旧版导不全的根因）
- 1.0.3：`partitionKey:{}` 在部分 Chrome 版本不可靠；改为同时查 `{}`、每个 Google
  顶层站点、以及所有 cookie store，导出里保留 `partitionKey`/`storeId`
