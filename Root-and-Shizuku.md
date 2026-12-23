![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Root-y-Shizuku) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](Root-与-Shizuku)

**Settings → Advanced access** lets Claude run system commands. Both options are off by default, and most people do not need them.

| | Superuser (root) | Shizuku |
| --- | --- | --- |
| Needs root | Yes (Magisk, KernelSU…) | No |
| What it can do | Anything, including breaking the system | The same as a computer with adb |
| Android | 8 or newer | 8 or newer |
| After a restart | Still works | Start Shizuku again |

## Shizuku

1. Install [Shizuku](https://shizuku.rikka.app/) and open it.
2. Start it with **Wireless debugging** (Android 11 or newer) or from a computer. The app explains how.
3. Turn on **Shizuku** in Claudedroid and authorize it.
4. **Shizuku status** should say *Running and authorized*.

Try it: *"Use Shizuku to tell me the battery's temperature."*

## Root

1. Turn on **Superuser (root)**.
2. Allow Claudedroid in the window of your root manager.

> Root has not been tested on a rooted phone yet. Please [tell us](https://github.com/Tpskevin13/claudedroid/issues/new) how it goes.

## Security

- The chat shows **each command whole** and waits for your OK. There is no "always allow", and it cannot be approved from notifications, the widget or the web link.
- Deny what you do not understand, or ask Claude to explain it. A wrong command can delete your data or stop the phone from starting.
- **Root is for the whole app.** Once you allow Claudedroid in your root manager, commands in the terminal and Claude's other commands could use `su` too. To take it away completely, turn the option off **and** remove Claudedroid in your root manager.
