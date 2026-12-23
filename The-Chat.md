![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](El-chat) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](聊天)

## The screen

| Where | Button | What it does |
| --- | --- | --- |
| Top | Menu | Your chats (the last one you wrote in goes first), projects, files, terminal and settings |
| Top | Project name | Changes the project |
| Top | Session panel | Folder, Git branch, web link, Remote Control, MCP and phone control |
| Top | New chat (pencil) | Starts from zero. The old chat stays in the menu |
| Message box | + | Photo, picture, file (up to 30 MB), quick commands and saved texts |
| Message box | Mode | What Claude can do without asking |
| Message box | Model | Model and how much Claude thinks (effort) |
| Message box | Microphone | Dictates |
| Message box | Send | Turns into **Stop** while Claude works and the box is empty |

**Settings → About → See the tour again** shows them on the screen.

## Your chats

In the menu, press and hold a chat to move it **Up** or **Down**, **Archive** it or **Delete** it. In **More** you can rename it or share it.

- **Order:** the ones you did not move go by the last message you sent to them. Opening one does not move it.
- **Archived:** they are at the very top, in **Archived**. The search finds them too. To take one out, press and hold it and tap **Unarchive**.
- **More than 50 in a project:** the oldest ones are archived. None is deleted unless you delete it.

## Modes

| Mode | What Claude does |
| --- | --- |
| **Ask first** | Asks before editing files or running commands |
| **Auto-edit** | Edits files by itself, asks before commands |
| **Plan** | Only reads and plans. It starts when you tap **Approve plan** |

Start with **Ask first** until you know what Claude usually does. The mode for new chats is in **Settings → Claude → Mode for new chats**.

## Permissions

When Claude needs your OK, the chat shows what it wants to do, with **Allow**, **Deny** and sometimes **Always allow**. Read the command before allowing it.

You can also answer from the notification or the widget. To turn that off: **Settings → Security → Allow from notifications**.

## Your messages

Long-press one of your messages to:

- **Edit and send again.**
- **Undo changes from here:** the files Claude edited go back to how they were before that message. It shows which files first.

Long-press an answer to copy it, share it or hear it with **Read aloud**.

## While Claude works

- **Queue a message:** write it and send it. It waits above the message box and goes out when the answer ends. Tap it to edit or remove it. If you stop Claude or there is an error, it is not sent by itself. The web link page has no queue.
- **Background commands:** what Claude leaves running goes on after its answer and with the screen off, for up to a day. Tap **in the background**, above the message box, to see what it writes or stop it.
- **When it ends:** if the command took more than a minute and you are not looking at the chat, a notification shows the end of its output.

Android can still close the app if the battery is limited: see [Troubleshooting](Troubleshooting).

## Files

Tap a file's name in an answer, or **Open** on a file Claude created or edited, to preview it, open it in another app or share it. The preview shows web pages, pictures, Markdown, code and text.

## Quick commands

Type `/` in the empty box, or tap **+ → Quick commands**: Claude Code's commands, such as `/compact`, and the texts you saved.

## Context and plan limits

A ring shows how full the chat is. When it fills up, Claude forgets the start. Tap the ring to see the details, your plan's 5-hour and weekly limits, and **Compact**, which summarizes the chat to make room.

A new chat for each topic also helps, and uses less of your plan.

## Outside the app

- **Notifications:** Claude keeps working with the screen off, and you can reply from its notification.
- **Widget:** shows what Claude is doing, with Allow, Deny and Stop.
- **Any app:** select a text → **Ask Claude**, or **Share → Claudedroid**.
- **Assistant:** **Settings → Chat → Phone assistant**.

## The terminal

**Menu → Open the terminal** opens the full Claude Code in the project's folder. `/exit` leaves you in a normal shell, and `claude` goes back.

```bash
pkg install git python nodejs          # install tools
touch ~/.claudedroid/no-autostart      # do not open Claude by itself
rm ~/.claudedroid/no-autostart         # open it again
```
