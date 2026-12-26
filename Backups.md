![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Copias-de-seguridad) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](备份)

There are two ways to keep your things:

- **Google Drive:** saves everything by itself, once a day, your accounts too.
- **A .zip file:** you make it when you want and keep it where you want. It does not have your accounts.

## Google Drive

1. **Settings → Google Drive → Sign in with Google**, and choose your account.
2. The app asks if you want a password for the copies. It is recommended.
3. The first copy starts by itself. Then one is made each day, on Wi-Fi, if something changed.

| Has | Does not have |
| --- | --- |
| Your Claude and GitHub accounts, the API key and the MCP servers | The app lock |
| The chats and their attachments | The installed programs |
| The projects with their files (you can leave them out) | Files over 200 MB, `node_modules` and other folders that are made again |
| Your skills, instructions and settings | |

It goes to a hidden folder of your own Drive that only Claudedroid opens. The app cannot see your other files, and nothing goes through any other server. The last two copies of each phone stay.

> **Set a password.** The copy has your accounts: whoever gets into your Google account could recover it. With **Password of the copies** they are encrypted on the phone before uploading them. Write it down: if you forget it, nobody can open them.

### Get everything back

- **On a new phone:** install Claudedroid and, in the account step, tap **Recover from Google Drive**.
- **If you already use it:** **Settings → Google Drive → Recover a copy**.

It **replaces** your accounts, the open chat, the projects list, the settings and files with the same name. Everything else stays. Scheduled tasks come back turned off.

If you keep using both phones, Claude will ask one of them to sign in again.

### If it does not work

- **No account shows up:** the phone needs Google services. Use the .zip file.
- **Google does not recognize this version:** it only works with the APK from [GitHub](https://github.com/Tpskevin13/claudedroid/releases/latest). If you already use that one, try again later. If you build it yourself, it has another signature.

## A .zip file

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

### Restore it

On this phone or another one: **Settings → Storage → Restore a backup**, and choose the .zip.

- It **replaces** the open chat, the projects list and the settings. Your earlier chats are kept.
- If it has the projects' files, files with the same name are replaced.
- Log in again if it is another phone.

Make it with v3.6 or newer: older versions left out the attachments kept in the phone's storage.
