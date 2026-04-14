# CoziSdkTest

一个最小可运行的 **Coze Web Chat SDK**（`CozeWebSDK.WebChatClient`）接入示例集合，包含：

- `index.html`：基础接入示例
- `indexshowChatBot.html`：带“显示/隐藏聊天框”按钮（`showChatBot()` / `hideChatBot()`）
- `indexisNeed.html`：页面加载后自动显示聊天框（`showChatBot()`）

> 这些页面会从 CDN 加载 SDK：`https://lf-cdn.coze.cn/obj/unpkg/flow-platform/chat-app-sdk/1.2.0-beta.19/libs/cn/index.js`

## 运行方式

这是纯静态 HTML，推荐用本地静态服务器打开（避免某些浏览器对 `file://` 的限制）。

### 方式 A：PowerShell（推荐）

在项目目录执行：

```powershell
cd c:\app\AI\CoziSdkTest
python -m http.server 5173
```

然后访问：

- `http://localhost:5173/index.html`
- `http://localhost:5173/indexshowChatBot.html`
- `http://localhost:5173/indexisNeed.html`

> 如果你没有 Python：可用 VSCode/Cursor 的 Live Server 插件，或用任意静态服务器工具。

## 配置说明（必须修改）

三个页面里都需要把下面两项替换成你自己的：

- **`bot_id`**：把 `app_bot_id` 改成你的 Bot ID
- **`token`**：把 `you_token_pat_xxxx` 改成你的 Token（PAT 等）

示例（你需要替换内容）：

```js
config: {
  type: "bot",
  bot_id: "app_bot_id",
  isIframe: false,
},
auth: {
  type: "token",
  token: "you_token_pat_xxxx",
  onRefreshToken() {
    return "you_token_pat_xxxx";
  },
},
```

## 页面差异

- **`index.html`**
  - 初始化后由 SDK 自行展示（取决于 SDK 默认行为）。
- **`indexshowChatBot.html`**
  - 把实例挂到 `window.cozeWebSDK`，并提供按钮调用：
    - `window.cozeWebSDK.showChatBot()`
    - `window.cozeWebSDK.hideChatBot()`
  - 额外传了 `componentProps.isNeed = false`（按你当前示例保留）。
- **`indexisNeed.html`**
  - 初始化后立即调用 `window.cozeWebSDK.showChatBot()`，打开即展示。

## 常见问题

- **页面打开后没反应**
  - 检查 `bot_id` / `token` 是否已替换为真实可用值。
  - 打开浏览器控制台（F12）看是否有鉴权失败或网络加载失败。
- **SDK 加载失败**
  - 确认网络可访问 `lf-cdn.coze.cn`，或公司网络需要代理/放行。

