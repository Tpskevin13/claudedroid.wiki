![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Instalación) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](安装)

## What you need

- A 64-bit (`aarch64`) phone with Android 8 or newer.
- Internet for the first setup, better on Wi-Fi: Claude Code alone is about 233 MB.
- To chat: a Claude subscription (Pro or Max), an Anthropic Console account or an API key.

## 1. Install the app

1. Download `claudedroid-vX.Y-arm64.apk` from [Releases](https://github.com/Tpskevin13/claudedroid/releases/latest).
2. Open it. Android asks to allow installs from that browser or file manager: allow it.
3. If Play Protect blocks it, tap **More details → Install anyway**.

> Coming from v2.1 or older? Uninstall it first, because the signing key changed in v2.2. That deletes your chats and login, so export what you want to keep.

## 2. First setup

1. **Language:** English, Spanish or simplified Chinese.
2. **Install Claude Code?** Nothing is downloaded until you choose **Install Claude Code**. It downloads in the background, and you can leave the app: a notification tells you when it is done.
3. **Theme:** you can change it later.
4. **Log in**, in one of these ways:

| Option | For whom |
| --- | --- |
| Recover from Google Drive | You used Claudedroid before and saved a [copy in your Drive](Backups): everything comes back, your account too |
| Claude subscription | You have a Pro or Max plan. Recommended |
| Anthropic Console | You pay for what you use with API credits |
| API key | You already have a key (it starts with `sk-ant-`) |
| No account: use from computer (MCP) | You only want to control the phone from your computer. See [Use from Computer](Use-from-Computer) |

5. **Tools:** optional. Git and ripgrep are the most useful for Claude. You can add more later in **Settings → Work → Tools**.

## Cancel the download, or skip it

From v3.2 you can tap **Cancel the download** on the screen or in the notification, or choose **Not now**. The terminal, the tools and the settings still work. The chat cannot answer without Claude Code: it says so and offers to install it.

Logging in with your Claude account also needs Claude Code. An API key can be saved without it.

## Update

- **The app:** **Settings → About** says when there is a new version. The download is checked against GitHub's SHA-256, and Android asks you to confirm the install. **Automatic update** (off by default) looks every 12 hours on Wi-Fi.
- **Claude Code:** checks for updates once a day. To do it now, tap **Claude Code version** in the same page.

Your chats, login and files are kept.

## Uninstall

Uninstall it like any app. Everything inside it is deleted, including chats and login. Files in the phone's storage stay. Make a [backup](Backups) first if you want to keep your chats.
