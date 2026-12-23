![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Seguridad) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](安全)

Claude Code is an agent: it runs commands and edits files on your phone. These are the ways to limit it.

## The basics

- Use **Ask first** and read each command before you allow it.
- Give the storage permission only if you need it. With it, Claude can reach your photos and downloads.
- Be careful with texts, pages and repositories from other people: they can have instructions meant to trick Claude.
- Turn off what you are not using: [Web Link](Web-Link), [Use from Computer](Use-from-Computer), [Phone Control](Phone-Control) and [Root and Shizuku](Root-and-Shizuku).

## Lock and privacy

In **Settings → Security**:

- **Lock Claudedroid:** with the phone's fingerprint, face or PIN.
- **Hide the screen:** blank in recent apps, and no screenshots.
- **Allow from notifications:** those buttons also work on a locked phone. Turn it off if other people can reach it.
- **Private notifications:** they do not show what Claude wrote.
- **Delete all chats.**

## Where your data goes

- Your messages, and the files Claude reads, go to Anthropic to get an answer, as in any Claude app.
- Chats, keys and logins are saved inside the app, on the phone.
- If you sign in to **Google Drive**, a copy of everything, your accounts too, goes to a hidden folder of your own Drive. [Set a password](Backups) so nobody else can read it.
- The web link and the internet link of *Use from computer* go through Cloudflare.

## Check the APK

Each version has its SHA-256 and its virus scan in its [release notes](https://github.com/Tpskevin13/claudedroid/releases). From v2.2 all of them are signed with this certificate:

```
52fb349f9418a98439e7f719fa8a9de9090b14035366bb541f2943976340e9be
```

```bash
apksigner verify --print-certs claudedroid-vX.Y-arm64.apk
```

**Why does Dr.Web flag it?** It names it `Tool.Linux.Proot.1`. That is [proot](https://github.com/termux/proot), the open-source Termux program Claudedroid uses to run Claude Code without root. It is a "tool" label, not a virus.
