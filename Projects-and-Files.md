![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Proyectos-y-archivos) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](项目与文件)

A project is a folder with its own chats. Claude works inside that folder. **General** is the one for everything else.

## Create or add one

Tap the project name at the top of the chat:

- **New project:** creates a folder in `Claudedroid`, in the phone's storage, so any file manager finds it. It can be empty, or start with the first files of a web page, a Python script, a Telegram bot or an API.
- **New project → From GitHub:** one of your repositories, or any other with its address. It goes to `~/projects`, inside the app.
- **Add a folder:** one you already have. Your phone's files are in `~/storage/shared`.
- **Remove a project:** deletes its chat from the app. The folder and its files are kept.

> Projects that use `node_modules` work better in an internal folder, such as `~/projects/my-app`: Android's shared storage does not support the links npm needs. Create it in the terminal and use **Add a folder**.

## See and edit the files

**Menu → Project files** lets you search, open, edit and share the files of the project, and create new ones.

Tap a file and then **Edit** to open the editor: line numbers, the colors of the code, undo and **Find**.

- **Ask Claude** takes the lines you selected to the chat.
- If Claude or another app changes the file while you have it open, you choose which version stays.
- If the app closes before you save, what you wrote is there when you open the file again.

## Git

**Session panel → Git** shows what changed since the last commit. Mark the files, write what changed and tap **Commit** or **Commit and push**. You can also pull, change branches, read the history and discard changes.

- **The first time** it can install Git, create the repository and, with **Create it on GitHub**, upload it as a private one.
- **If something fails** or there are conflicts, **Ask Claude** explains the error and **Ask Claude to solve them** fixes them.

To push, connect your account first: see [GitHub](MCP-and-GitHub#github).

## See the page Claude made

**Menu → View the web page** opens, inside the app, a server Claude started or an `index.html` of the project.

Example: *"Make a page with a to-do list and start a server so I can see it."*

## Instructions for Claude

**Session panel → Instructions for Claude** writes the project's `CLAUDE.md`, which Claude reads at the start of every chat. For example:

```markdown
- Use Python and explain the commands before running them.
- Do not commit without asking me.
```

In **General** these instructions apply to every project.

## Share a chat

**Session panel → Share this chat** makes a Markdown file to send by WhatsApp, Drive or email.
