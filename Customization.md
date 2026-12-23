![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Personalización) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](个性化)

## Look

In **Settings → Appearance**:

- **Theme:** Dark, Black, Light and Midnight, and four with a gradient: Nebula, Aurora, Sunset and Ocean.
- **Text size** and **Language**.
- **Chat usage:** shows tokens and cost under the project name. With Pro or Max you do not pay that cost: it is what it would cost with the API.
- **Code injection:** your own colors, chat bubbles and background picture. Tap **Ask Claude** and describe how you want it, or edit `~/.claudedroid/style.json`:

```json
{
  "background": "#101820",
  "backgroundEnd": "#203040",
  "accent": "#4FC3F7",
  "backgroundImage": "/path/to/picture.jpg",
  "backgroundDim": 40
}
```

The app only reads values from that file. It never runs code from it.

## How Claude answers

In **Settings → Claude**:

- **Model and effort**, and **Mode for new chats**.
- **Your profile (.md):** who you are and how you want the answers. Claude reads it in every chat.
- **Claude Code settings:** its own `settings.json`, for advanced users.

## RAM and CPU limit

In **Settings → Work → RAM and CPU limit**:

| Option | What it does |
| --- | --- |
| **Recommended** | Half the RAM (up to 4 GB) and a lower priority |
| **Saver** | A quarter of the RAM and half the cores: slower, but cooler |
| **No limit** | Whatever Claude Code needs |

## Chat options

In **Settings → Chat**: **Send with Enter**, **Keep the screen on**, **Read answers aloud**, **Vibrate when it ends** and **Phone assistant**.
