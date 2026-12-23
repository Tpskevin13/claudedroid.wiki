![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Solución-de-problemas) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](故障排除)

## Start with Diagnostics

From v3.3, **Settings → Diagnostics** checks Claude Code, your account, the connection, the base system, the battery, notifications, storage and free space. Tap **Fix** next to anything that fails.

## Claude stops when I leave the app

Android is limiting it. Go to **Settings → Apps → Claudedroid → Battery** and choose **Unrestricted**. Xiaomi, Samsung, Huawei, Honor and others also have their own list of apps that "sleep": take Claudedroid out of it.

This also fixes scheduled tasks that do not run and links that stop.

## The installation failed

Check the internet and tap **Try again**: it is safe. To see what happened, open the terminal and run:

```bash
cat ~/.claudedroid/install.log
```

You can also tap **Continue without installing** and do it later from the chat.

## The progress bar does not move

Some steps do not report progress. If nothing changes for more than 15 minutes, check the connection and open the app again.

## The chat says Claude Code is not installed

You cancelled the download or chose **Not now**. Tap the notice and then **Install Claude Code**.

## A tool could not be installed

Look at the log in the terminal:

```bash
cat ~/.claudedroid/tools.log
```

## I do not get notifications

Turn them on in **Settings → Apps → Claudedroid → Notifications**.

## "aarch64 only"

Your phone or its Android is 32-bit, and Claude Code does not support it.

## The update does not install

- Android needs **Allow from this source** for Claudedroid.
- From v2.1 or older you have to uninstall first. See [Installation](Installation).

## The screen closes as soon as it opens

`proot` probably could not start on your phone. Please report it with the model and the Android version.

## Start from zero

**Settings → Apps → Claudedroid → Storage → Clear data** deletes everything inside the app: chats, login and internal files. Make a [backup](Backups) first.

## Report a problem

In **Settings → Diagnostics**, tap **Report a problem**. The app writes a report with the phone model, the versions, the result of the checks and the latest error logs. It takes out keys, links, emails and folder names, and never includes your chats.

You can read and edit it before tapping **Open GitHub**. Check it: issues are public. Nothing is published until you confirm on GitHub.

If the app does not open, [open an issue](https://github.com/Tpskevin13/claudedroid/issues/new) with the phone model, the versions of Android and Claudedroid, what you did and what happened.
