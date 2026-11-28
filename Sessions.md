# Sessions

The **Sessions** tab is the first tab. It is always there. Sessions are listed on the left, and details of the selected one are on the right.

It shows sessions from both the CLI and the desktop app. Press **F5** or the reload button to read them again.

## How do I find a session?

**Just type.** The search matches your local name, the original title, the last prompt and the folder. A session id (or the first 8 characters of one), or a pasted `claude --resume <id>` line, finds that session first, under **Session id**, even when it is hidden or archived. **Ctrl+F** jumps to the search box. **Esc** clears it.

**Quick switcher:** **Ctrl+P** (in a terminal tab: **Ctrl+Shift+P**). Type a few letters, then:

- **↑ / ↓** move
- **Enter** opens
- **Ctrl+Enter** opens as another account
- **Esc** closes

**Filters:** the chips **All**, **Running**, **Waiting**, **Pinned**, **Unseen**. **Hidden** appears if Show hidden is on. **Archived here** appears if you have archived something in Switch.

A handover that is being written, has failed or is ready to review shows in a strip between the filters and the list. See [[Handover and compact]].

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

## Search by meaning

Finds a session by what it was about, for example *"where we fixed push"*. It is **off by default**. Turn it on in **Settings → Sessions → Search and group by meaning**, and pick the **Model**: Claude Haiku through the CLI, or an OpenCode model (**List models** fills the choices).

1. Command palette → **Summarize sessions for search by meaning…**. The app asks first, naming the model, the number of sessions and what is sent.
2. Search as usual. The list now also matches the summaries, on your computer. Details shows the summary as **About**.

- **What is sent:** the same excerpts as **Suggest names** (the first and up to three recent prompts, 500 characters each), plus the subjects already in use. Hidden sessions are left out.
- A run covers at most 100 sessions, newest first. A session is sent again only when its prompts change. A run uses some of the model's usage.
- **Ask about past sessions…** (command palette) answers a question. After you confirm, it sends your question and the kept summaries, keywords and subjects of up to 200 sessions, not your prompts or folders. The answer lists sessions you can open. The same question over the same summaries is answered from the saved answer.
- In **Topics**, **By meaning** groups sessions by subject, across projects.
- Summaries are kept in `meaning.json` with your settings. **Forget** in Settings removes them.

A model writes the summaries and answers, so check what they say.

## How is the list grouped?

| View | What you get |
| --- | --- |
| **Recent** | All folders together, newest first, under date headings. |
| **Projects** | One group per repository, worktrees included. **Group by: Project / Folder** switches to plain folders. |
| **Threads** | A session and its continuations, folded under the newest one. Click **N earlier**, or use **← / →**. |
| **Topics** | Grouped by your topic labels. Appears once any session has one, or once search by meaning has a subject for one. |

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
| Hide a session | **Delete** key. The notice offers **Undo**. |
| Hide a folder | **Hide folder** |
| Unhide later | **Settings → Sessions → Show hidden**, then right-click → Unhide |

The same menu copies the session id or folder path, and reveals the transcript in Explorer.

Hidden sessions are not deleted. To delete one, see below.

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

## Delete a session

Right-click → **Delete session…** (after **Archive session…**). The session's transcript and its own folder (subagents, tool results) go to the Windows **Recycle Bin**, and its Claude Switch name, pin and other marks and its summary are removed. In the confirmation, **Delete** is not the default button, so **Enter** cancels.

- It is greyed, with the reason, while the session is **running**, **open in a tab** or **pinned**. This is checked again when you press **Delete**.
- Claude Desktop's own record is left alone, so the desktop app may still list the session. The confirmation says so.
- If the drive has no Recycle Bin, or the file is too large for it, Windows asks before deleting for good.
- The **Delete** key does not do this. It still only hides.

Two ways delete the original after you have moved on:

- Right-click → **Open a copy, then delete the original…**. The copy opens as the selected account. The original is deleted once Claude Code has written the copy's transcript, normally with your first message there. If the copy's tab ends first, the original is kept.
- In a handover, tick **Delete the original session afterwards**. See [[Handover and compact]].

If a check fails at that point, the original is kept and a notice says why.

## How do I open a session?

| Action | Result |
| --- | --- |
| **Enter**, or the main **Open** button | The folder's default account and app. Without a default: the session's last app. |
| **Open as…** | Pick account and CLI or Desktop. |
| **Open a copy** | A new session that starts with the same history. The original is untouched. |
| **Compact and open…** | A handover. See [[Handover and compact]]. |
| **Open a copy, then delete the original…** | A copy, then the original goes to the Recycle Bin (see above). |
| **Continue in another folder…** | Pick a folder; the session resumes there. Claude Code writes on into the same transcript, and the app lists the session under the new folder from then on. Close the session first if it is open. |
| **Open working folder** | The session's folder in Explorer (also in a tab's right-click menu). |

**Folder default:** opening or starting a session remembers the account and app for that folder. Use **Change** in the details pane to edit or clear it.

**New session:** the **+ New session** button at the top, **Ctrl+N** while Sessions has focus, or **New session…** in the command palette (**Ctrl+Shift+K** from a terminal or Chat tab, where Ctrl+N goes to Claude Code). Choose a folder, an account, and CLI or Desktop. A folder that does not exist is offered to be created: press **Start** again. A folder Claude Code has not seen before asks whether you trust it; in Chat that question is a card with **Yes, I trust this folder** and **No, exit**.

**Recent folders** in that dialog is a scrolling list of up to 200 folders, newest activity first, with the last-active time. Type in the folder field to filter it. **↑ / ↓** and **Page Up / Down** move into the list (**Home** and **End** work there), **Enter** picks, and the next **Enter** starts. It leaves out archived and hidden sessions, sessions started by tools (while the list hides them), folders that no longer exist, temporary folders and Git worktrees. You can still type or browse to any folder.

**The details pane** also shows the last messages and **Conversation size** (turns, tool calls, pictures, subagents, tokens). Figures marked **about** are estimates.

### When the app refuses or asks

- **Already running:** the session is not started again. The details pane says where it runs. If it is in one of your tabs, opening it just shows that tab. Otherwise close it there, or use **Open a copy**.
- **Desktop still lists it:** you are warned. Do not continue it in Desktop while it is open in the CLI, or messages are lost.
- **Other account:** you are warned about the full-price re-read.
- **Desktop hand-off:** a bar says **Desktop handoff pending**. The app cannot confirm which Desktop profile received the session.

More in [[Troubleshooting]].
