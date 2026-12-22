[Español](Copias-de-seguridad)

## Make a backup

1. **Settings → Storage → Make a backup**.
2. Turn on **Also the projects' files** if you want them.
3. Tap **Choose where to save**: the phone, Drive or another app.

| It has | It does not have |
| --- | --- |
| Chats and their attachments | Your login, keys and tokens |
| The projects list | MCP servers |
| Your profile and Claude's instructions | The app lock |
| The app's settings | The parts of `settings.json` that run commands |
| The projects' files, if you choose it | Files over 50 MB, `node_modules` and other folders that are made again |

> The .zip is **not encrypted**, and it has your chats. Keep it somewhere private.

## Restore it

On this phone or another one: **Settings → Storage → Restore a backup**, and choose the .zip.

- It **replaces** the open chat, the projects list and the settings. Your earlier chats are kept.
- If it has the projects' files, files with the same name are replaced.
- Log in again if it is another phone.

Use v3.2 or newer to restore: older versions skipped the files of projects in the phone's storage.
