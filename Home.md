# Claude Switch user guide

Claude Switch is a small Windows app for people who use Claude Code every day. It lists the Claude Code sessions on your computer, with their folders, and opens one with a click. It can open them as different Claude accounts, in a terminal tab, a chat layout, or the Claude desktop app. It can also run OpenCode in a tab. It can also make a *handover*: a short summary that starts a fresh session. It is early software, Windows only, and not made by Anthropic.

You do not need to learn all of it. Start with the five minutes below.

## The five-minute start

1. **Install** the app and make sure `claude.exe` works in a terminal. See [[Installing and updating]].
2. **Open Claude Switch.** Your existing Claude Code login is the first account. Your sessions appear on the left, newest first.
3. **Find a session.** Just start typing. The search looks at names, last prompts and folders.
4. **Open it.** Select it and press **Enter**. It opens in a tab of the same window.
5. **Switch between chat and terminal.** Use **Chat** / **Terminal** at the right of the tab strip.
6. **Start something new.** Click **+ New session** at the top (or press **Ctrl+N** in Sessions), choose a folder and an account.

Three things that save confusion:

- **A running session is not opened twice.** That would lose messages. Use **Open a copy** instead.
- **A message Chat cannot send yet** is held and goes out by itself. When Chat refuses one, it says why; look in the terminal (**Ctrl+Shift+E**). In a brand-new session, type the first message in the terminal.
- **Lost?** **Ctrl+K** on the Sessions tab (**Ctrl+Shift+K** in a terminal) opens the command palette.

## Which page do I need?

| I want to… | Page |
| --- | --- |
| Install, update or remove the app | [[Installing and updating]] |
| Add a second account, sign in, check my usage | [[Accounts and usage]] |
| Find, group, pin, archive, delete or open sessions | [[Sessions]] |
| Work with tabs, OpenCode tabs, copy and paste, background shells | [[Terminal tabs]] |
| Write messages in the chat layout, attach pictures | [[Chat view]] |
| Start fresh without losing the thread | [[Handover and compact]] |
| Know what a setting does, or make your own theme | [[Settings]] |
| Look up a key | [[Keyboard shortcuts]] |
| Understand an error message | [[Troubleshooting]] |

## Try it without risk

Run `claude-switch --demo` in a terminal. The app shows made-up sessions and accounts. It starts no Claude process.

## What leaves your computer

Claude Switch has no telemetry. These things do use the network:

- **Show usage** (on by default) reads each account's login token and asks Anthropic for your usage. See [[Accounts and usage]].
- **Suggest names** and **handovers** send parts of a conversation, only after you confirm. See [[Sessions]] and [[Handover and compact]].
- **Search by meaning** (off by default) sends excerpts of your prompts, or your question with the kept summaries, only after you confirm. See [[Sessions]].
- Claude Code, Claude Desktop and OpenCode in a tab use their own connections, as always.
