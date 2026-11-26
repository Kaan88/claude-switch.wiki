# Sessions

The **Sessions** tab is the first tab. It is always there. Sessions are listed on the left, and details of the selected one are on the right.

It shows sessions from both the CLI and the desktop app. Press **F5** or the reload button to read them again.

## How do I find a session?

**Just type.** The search matches your local name, the original title, the last prompt and the folder. **Ctrl+F** jumps to the search box. **Esc** clears it.

**Quick switcher:** **Ctrl+P** (in a terminal tab: **Ctrl+Shift+P**). Type a few letters, then:

- **↑ / ↓** move
- **Enter** opens
- **Ctrl+Enter** opens as another account
- **Esc** closes

**Filters:** the chips **All**, **Running**, **Waiting**, **Pinned**, **Unseen**. **Hidden** appears if Show hidden is on. **Archived here** appears if you have archived something in Switch.

**Waiting is a guess** from the transcript. It does not promise that Claude is ready, and it cannot see permission questions.

## How do I search inside conversations?

1. Press **Ctrl+Shift+F**, or click **In conversations** (shown as **Chat** in a narrow window).
2. Type your words.

Rules:

- All words must be on the **same line**, in any order. Case is ignored.
- It searches prompts and replies. It does not search tool output, thinking or pictures.
- Up to three matching lines per session, newest sessions first.
- Everything stays on your computer.

**Enter** opens the selected result. **Esc** clears and cancels.

## How is the list grouped?

| View | What you get |
| --- | --- |
| **Recent** | All folders together, newest first, under date headings. |
| **Projects** | One group per repository, worktrees included. **Group by: Project / Folder** switches to plain folders. |
| **Threads** | A session and its continuations, folded under the newest one. Click **N earlier**, or use **← / →**. |
| **Topics** | Grouped by your topic labels. Appears once any session has one. |

- **Sittings** (a button in Recent) brackets work on the same project that was close together (within 30 minutes, same day).
- **Related** (scroll down in the details pane) lists thread members and sessions with similar prompts. It works locally.
- Pinned sessions come first.

Threads only link what the app can prove, such as copies and handovers made from Claude Switch. A session that continues after `/clear`, compaction or `/resume` in a Switch tab is shown as the continuation of the old one. Older handovers may not be linked.

A session that was handed over carries a **Handed over** mark (**Handed over · name** when the continuation has a name), in its tab and in the list.

## Names, topics, pins, hiding

Right-click a session. None of these change the transcript.

| To… | Do this |
| --- | --- |
| Rename | **F2**. Clear the field to get the original title back. |
| Set a topic | **Set topic…** (up to 3 words; blank removes it) |
| Pin / unpin | **Ctrl+D** |
| Hide a session | **Delete**. The notice offers **Undo**. |
| Hide a folder | **Hide folder** |
| Unhide later | **Settings → Sessions → Show hidden**, then right-click → Unhide |

The same menu copies the session id or folder path, and reveals the transcript in Explorer.

Hidden sessions are not deleted.

## Suggest names

Claude can propose titles. It is opt-in.

- One session: right-click → **Suggest name**.
- Many: command palette → **Suggest names for all unnamed recent sessions** (up to 20 unnamed ones from the last seven days).

The app asks first. It sends the first prompt and up to the last three prompts (500 characters each). This uses a little of one account's usage. You review each suggestion. Nothing is saved unless you accept it. **Tab** moves between title and topic.

To get topic suggestions too, turn on **Settings → Sessions → Include topics when suggesting names**.

## Archive

Archiving takes old sessions out of the normal views. Nothing is moved or deleted.

- **Archive ▾** → **Archive older sessions…**: choose 2, 4, 8 or 12 weeks, and optionally one folder. A preview shows the count and size.
- Or right-click → **Archive session…** / **Archive folder…**.

**Pinned and running sessions are skipped.** A greyed **Archive session…** says which of the two applies.

Archived sessions still show up in search, marked **Archived**. To bring them back, click the **Archived here** chip, select rows (**Ctrl+click** or **Space**), then **Archive ▾** → **Unarchive selection**. There is also **Unarchive all…**.

**Archive ▾** → **Summary report…** (in the command palette: **Archive summary report…**) saves a Markdown file about your archived sessions. It contains conversation text, so treat it as private.

Archive and Hide are separate marks. The **Archived here** chip is Switch's own archive; Claude Desktop's is separate (below).

**Claude Desktop has its own archive**, separate from this one. In Switch, "Archived" always means Switch's archive. Sessions archived in the desktop app are left out of the list unless **Settings → Sessions → Show sessions archived in the desktop app** is on; their details then say **Desktop archive: yes**. Unarchive them in the desktop app.

## How do I open a session?

| Action | Result |
| --- | --- |
| **Enter**, or the main **Open** button | The folder's default account and app. Without a default: the session's last app. |
| **Open as…** | Pick account and CLI or Desktop. |
| **Open a copy** | A new session that starts with the same history. The original is untouched. |
| **Compact and open…** | A handover. See [[Handover and compact]]. |

**Folder default:** opening or starting a session remembers the account and app for that folder. Use **Change** in the details pane to edit or clear it.

**New session:** **Ctrl+N**. Choose a folder, an account, and CLI or Desktop.

**The details pane** also shows the last messages and **Conversation size** (turns, tool calls, pictures, subagents, tokens). Figures marked **about** are estimates.

### When the app refuses or asks

- **Already running:** the session is not started again. The details pane says where it runs. If it is in one of your tabs, opening it just shows that tab. Otherwise close it there, or use **Open a copy**.
- **Desktop still lists it:** you are warned. Do not continue it in Desktop while it is open in the CLI, or messages are lost.
- **Other account:** you are warned about the full-price re-read.
- **Desktop hand-off:** a bar says **Desktop handoff pending**. The app cannot confirm which Desktop profile received the session.

More in [[Troubleshooting]].

*Coming: searching and grouping sessions by meaning.*
