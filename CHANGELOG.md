# AREX release notes

## 0.5.0 — 2026-12-22

### 简体中文

- AREX Reader 更名为 AREX。浮窗、侧边栏、划词翻译、论文和视频速览继续使用原有的阅读界面。
- 修复对话列表加载失败的问题，改进已登录用户的会话恢复和发送失败后的重试。
- 用支持浏览器操作的账号打开 Rexy 网页时，AREX 会尝试连接本机 Chrome。首次操作前需要你授权，授权对该账号和设备持续有效。可在扩展设置中断开连接或撤销授权。
- 支持指定版本的 arXiv 论文速览。B 站播放器改写网址时，当前分 P 的速览会保持展开。
- 升级时可以选择打开 Rexy 时自动连接，或仅使用阅读功能。手机号登录与网站使用相同的长度校验。
- 更新会新增 Chrome 调试权限提示。Chrome 可能需要你重新启用扩展。阅读功能不需要在 Rexy 中授权浏览器操作。

### English

- AREX Reader is now AREX. Keep using the floating reader, side panel, selection tools, and paper and video overviews.
- Restore the conversation list, reuse your website sign-in, and retry a failed first message in a fresh session.
- Opening Rexy on the web with an eligible account can connect this Chrome browser. Approve the first browser action before Rexy can act. Approval persists for this account and device until revoked or cleared. Disconnect or revoke access in extension settings.
- Open an overview of a specific arXiv revision. Keep the overview open when Bilibili normalizes the current part’s URL.
- When upgrading, choose whether to connect automatically on opening Rexy or keep reading only. Phone sign-in accepts the same number lengths as the website.
- Chrome may ask you to re-enable AREX because the update adds the debugger permission. Reading features work without granting Rexy control.

## 0.4.0 — 2026-09-10

### 简体中文

这次更新聚焦更轻量的阅读界面，以及划词、输入和连续阅读的稳定性。

- **PDF 选区提问**：在 arXiv 原生 PDF 阅读器中选中文字，右键「问 AREX」。沿用浮窗或侧边栏偏好，先展示引用，输入问题后才发送，无需替换 PDF 阅读器。
- **更简洁的界面**：精简顶部操作，登出移入设置；提供小、标准、大三档字号。引用默认收起为两行，长内容可展开，发送前可取消。
- **更顺畅的输入与阅读**：划词输入隔离网页快捷键；中文输入法确认文字时不会误发送；关闭划词只收起本次选区；生成过程中向上阅读时不再被强制拉回底部。
- **对话恢复与公式**：恢复已有会话后再展示对话，减少空会话闪现；改进数学公式渲染、PDF 中窗口层级、视频速览异常处理及重新生成入口。
- **会话与页面隔离**：加强账号、来源页面和异步请求的归属校验，减少切换页面或账号时的历史混用及过期结果干扰。

开发者模式用户：使用新包覆盖原安装目录，在 `chrome://extensions` 中重新加载扩展，再刷新已打开的网页。服务端历史不会因本次更新被删除；旧版无账号归属的本地索引会被清理，并从服务端重新加载历史。

### English

This release focuses on a lighter reading interface and more reliable selection, input, and conversation behavior.

- **Ask about PDF passages**: select text in the native arXiv PDF viewer and right-click **Ask AREX**. Your preferred floating window or side panel opens with a reviewable quote; nothing is sent until you submit a question.
- **A simpler interface**: a quieter header, sign-out in Settings, and Small / Standard / Large reading text. Long quotes collapse to two lines, expand on demand, and can be removed before sending.
- **Smoother input and reading**: webpage shortcuts no longer intercept selection questions; IME confirmation does not submit a message; dismissing a selection leaves the reader open; scrolling up during generation pauses automatic following.
- **History and rendering fixes**: restore conversation history before showing the chat, improve mathematical formula rendering and PDF window layering, and handle invalid video overviews with a regeneration option.
- **Stronger session boundaries**: improved account, source-page, and asynchronous request isolation when switching pages or accounts.

Unpacked installations: replace the files in the existing installation directory, reload AREX Reader at `chrome://extensions`, and refresh open webpages. Server-side history is retained; legacy local indexes without account ownership are cleared and history is reloaded from the server.
