# AREX

[English](README.md) | 简体中文

在网页上直接问 AREX。

AREX 是一款 Chrome 扩展，帮助你理解正在阅读的网页、视频和论文。它可以常驻网页，也可以在 Chrome 侧边栏中使用。

当前版本：**0.5.0**。查看 [版本更新记录](CHANGELOG.md) 或 [下载版本安装包](https://github.com/AREX-Research/arex-reader/releases/tag/v0.5.0)。

## 你可以用它做什么

- 在任意网页上提问、总结或继续追问
- 选中文字后直接解释或翻译
- 在 arXiv PDF 中选中文字，右键「问 AREX」，沿用浮窗或侧边栏偏好
- 在设置中选择小、标准、大三档阅读字号
- 查看 YouTube、Bilibili 视频速览，并从时间戳跳回原视频
- 查看 arXiv 论文速览，继续询问方法、贡献和局限
- 使用已开通功能的账号打开 [Rexy](https://www.arex-research.com/assistant)，授权后可让它操作本机 Chrome。单独使用阅读功能无需授权。

## 安装

需要 Chrome 116 或更高版本。

1. 从 [0.5.0 发布页](https://github.com/AREX-Research/arex-reader/releases/tag/v0.5.0) 下载 **arex-reader-extension-0.5.0-chrome.zip**。也可点击 **Code → Download ZIP** 或使用 Git 克隆本仓库。
2. 如果下载的是 ZIP，请将它解压到一个固定目录，安装后不要移动或删除这个目录。
3. 在 Chrome 地址栏打开 `chrome://extensions`。
4. 打开右上角的「开发者模式」，点击「加载已解压的扩展程序」。
5. 选择仓库目录或解压后的目录；这个目录中应当能直接看到 `manifest.json`。
6. 打开任意网页，点击 AREX 图标并按提示登录。

如果页面上没有出现 AREX，请在扩展详情中将「网站访问权限」设为「在所有网站上」，然后刷新网页。

## 更新

开发者模式安装的扩展不会自动更新。下载最新版本安装包（或使用 Git 拉取更新），覆盖原安装目录中的文件，再到 `chrome://extensions` 中点击 AREX 的「重新加载」，最后刷新已打开的网页。保持安装目录不变，以保留扩展身份和偏好。

发布页 ZIP 与准备提交 Chrome 商店的构建产物相同。GitHub 发版不代表商店版本已经上传或审核通过。

Chrome 可能会因新增调试权限要求你重新启用扩展。从 AREX Reader 升级时，你可以选择打开 Rexy 时自动连接，或仅使用阅读功能。直接关闭提示会暂停自动连接。

## 隐私与权限

仅浏览普通网页不会上传网页正文。主动使用阅读功能时，AREX 会处理相关原文和你的问题。登录后打开 Rexy 可能自动登记这台 Chrome，首次操作前你可以允许或拒绝。授权后，Rexy 可以查看打开的标签页标题和网址、读取页面、截图，并使用已有的登录状态点击和输入。AREX 及模型服务商可能处理这些数据，请先关闭敏感标签页。授权对该账号和浏览器持续有效。要停止使用，请打开**扩展设置 → Rexy 浏览器控制 → 断开并撤销授权**。

[扩展隐私说明](https://www.arex-research.com/privacy/reader) · [服务协议](https://www.arex-research.com/terms)

## 反馈

遇到问题或有建议，请提交 [GitHub Issue](https://github.com/AREX-Research/arex-reader/issues)。反馈时请勿附带账号信息、登录码或私人页面内容。

---

本仓库仅用于发布 AREX 官方安装包和版本说明，不包含源代码，也不以开源软件形式授权。
