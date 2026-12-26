[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](MCP-and-GitHub) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](MCP-y-GitHub) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) **中文**

## MCP 服务器

MCP 服务器为 Claude 提供更多工具：数据库、日历，或你自己的服务。

1. **会话面板 → MCP 服务器 → 添加服务器**。
2. 填写名称、地址（`https://…`）和令牌（如果需要）。
3. Claude 会在你发送下一条消息时连接，并在使用每个工具之前询问。

目前还不支持通过浏览器登录（OAuth）的服务器：请使用带令牌的服务器。只添加你信任的服务器，因为它们会收到 Claude 发送的内容。

> 这里说的是让手机上的 Claude 使用其他工具。反过来，从电脑控制手机，请看[从电脑使用](从电脑使用)。

## GitHub

1. **设置 → 账号 → 连接 GitHub**。第一次会安装 GitHub CLI。
2. 点按**打开 GitHub**：验证码已经复制好了，粘贴并授权即可。

现在 Claude 可以克隆、提交和推送了。例如：*“克隆我的仓库 my-page，并修复菜单。”*

你也可以自己点按钮操作：**新建项目 → 从 GitHub** 会显示你的仓库，[Git 界面](项目与文件#git)可以提交和推送。

要断开连接，点按同一行 → **断开连接**。你也可以在 github.com → Settings → Applications 中撤销授权。
