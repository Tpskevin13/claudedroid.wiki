![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Usar-desde-la-compu) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](从电脑使用)

The phone becomes an **MCP server**: the Claude on your computer controls it. You do not need a Claude account on the phone.

It can run commands in the terminal, read and write files and, if you turn on accessibility, see the screen, tap and type.

## Turn it on

1. **Settings → Claude → Use from computer (MCP)**. On the first start you can also choose **No account: use from computer (MCP)**.
2. Tap **Turn on**.
3. Choose the address:

| Address | When |
| --- | --- |
| **Same Wi-Fi** | The computer is on the same network. Faster |
| **Internet link** | Another network, or claude.ai. An https link through Cloudflare |

## Connect it

**The easy way:** tap **Prompt for your AI** and paste the message in Claude Code, Claude Desktop or another AI. It connects by itself.

**By hand:**

- **Claude Code:** **Copy Claude Code command** and run it in the computer's terminal.
- **claude.ai or the Claude app:** Settings › Connectors › Add custom connector, and paste the **internet link**.
- **Claude Desktop, same Wi-Fi:** **Copy Desktop config** and paste it in `claude_desktop_config.json` (Settings › Developer › Edit config). It needs Node.js on the computer. Restart Claude Desktop.
- **Another MCP client:** use the address as a *Streamable HTTP* server.

## Try it

- *"List the files in my phone's Downloads folder."*
- *"Run `python --version` on the phone."*
- *"Take a screenshot of the phone and tell me what you see."* (needs **Screen control**)

## Security

- **The address has the key.** Whoever has it can use the phone: share it only with your computer.
- On public Wi-Fi use the internet link. The Wi-Fi address is not encrypted.
- **New key** makes the old addresses stop working.
- It turns itself off after 50 tries with a wrong key.
- Claudedroid does not ask before each action here: your computer's Claude does. Check its permissions.
- Turn it off when you are done.
