![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Proyectos-y-archivos) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](项目与文件)

A project is a folder with its own chats. Claude works inside that folder. **General** is the one for everything else.

## Create or add one

Tap the project name at the top of the chat:

- **New project:** creates a folder in `Claudedroid`, in the phone's storage, so any file manager finds it.
- **Add a folder:** one you already have. Your phone's files are in `~/storage/shared`.
- **Remove a project:** deletes its chat from the app. The folder and its files are kept.

> Projects that use `node_modules` work better in an internal folder, such as `~/projects/my-app`: Android's shared storage does not support the links npm needs. Create it in the terminal and use **Add a folder**.

## See the files

**Menu → Project files** lets you search, open and share the files of the project.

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
