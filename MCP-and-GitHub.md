![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](MCP-y-GitHub) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](MCP-与-GitHub)

## MCP servers

An MCP server gives Claude more tools: a database, a calendar, a service of your own.

1. **Session panel → MCP servers → Add a server**.
2. Write a name, the address (`https://…`) and the token, if it needs one.
3. Claude connects with your next message, and asks before using each tool.

Servers that sign in through a browser (OAuth) are not supported yet: use one with a token. Add only servers you trust, because they receive what Claude sends them.

> This is Claude on the phone using other tools. The other way around, controlling the phone from your computer, is [Use from Computer](Use-from-Computer).

## GitHub

1. **Settings → Account → Connect GitHub**. The first time it installs GitHub CLI.
2. Tap **Open GitHub**: the code is already copied. Paste it and authorize.

Claude can now clone, commit and push. For example: *"Clone my repository my-page and fix the menu."*

You can do it with buttons too: **New project → From GitHub** shows your repositories, and [the Git screen](Projects-and-Files#git) commits and pushes.

To undo it, tap the same row → **Disconnect**. You can also revoke it on github.com → Settings → Applications.
