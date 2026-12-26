![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) **English** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) Español](Tareas-programadas) · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](定时任务)

Claude does something by itself, at the time you choose or when something happens on the phone. You get a notification with the answer, which is also kept as a chat.

## Create one

1. Choose the project where it should work.
2. **Settings → Work → Scheduled tasks → New task**.
3. Write what Claude should do and choose **When**.
4. Try it with **Run now**.

| When | Repeats | Example |
| --- | --- | --- |
| **At a time** | **Every day**, or once | *"Summarize today's news about Android in 5 points."* |
| **When the charger is connected** | **Every time**, or once | *"Look at this project's changes and write what is left to do in TODO.md."* |
| **When it connects to Wi-Fi** | **Every time**, or once | *"Tell me what I did in this project this week."* |
| **When a file appears in a folder** | **Every time**, or once | *"Summarize the new file in 5 points."* Claude gets the names of the new files |

## The mode matters

Nobody is there to tap **Allow**, so tasks use the mode in **Settings → Claude → Mode for new chats**:

- **Ask first:** whatever needs permission is refused. Good for summaries and questions about the project.
- **Auto-edit:** it can also edit files by itself.

What you allowed with **Always allow** in the chats of that project works in its tasks too. For example, to get the news, ask Claude once in the chat to search the internet and tap **Always allow**.

## Good to know

- Each task has up to 30 minutes.
- It needs internet, and the phone turned on.
- It uses your plan or your credits, like any message.
- The ones that wait for the charger, the Wi-Fi or a file can start some minutes later, when Android wakes the app up. Each one runs at most every 15 minutes.
- If it does not run on time, set the battery to **Unrestricted**. See [Troubleshooting](Troubleshooting).
