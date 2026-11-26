# Chat view

Chat is a friendlier face over the same Claude Code that runs in the terminal. Your messages appear as bubbles on the right, Claude's answers as text, and tool calls as compact rows you can expand.

Switch with **Chat** / **Terminal** at the right of the tab strip, or **Ctrl+Shift+K** then **F6**. Your choice is also the default for new tabs.

## Know this first

- **A brand-new session: type the first message in the terminal.** Until Claude Code writes the transcript, Chat cannot verify the session and refuses to send.
- **Permission questions and Claude's questions are answered in the terminal.** Chat cannot answer them. *Coming: answering them from Chat.*
- **After Clear, `/clear` or `/resume`** Chat may say *"Session changed in the terminal. Reopen the session to attach its transcript."* Keep working in the Terminal layout, or close the tab and open the new session from [[Sessions]].
- **Chat is cautious.** When it is not sure Claude is ready, it keeps your draft and tells you why. Nothing is lost.

## The terminal drawer

The terminal sits under the chat. Open or close it with **Ctrl+Shift+E** or **Terminal ▴**. Drag the bar above it to resize.

It opens by itself when Claude seems to need you: a long-pending tool, a bell, a slash command, or the program ending. That is a hint, not proof. A slow tool can look the same.

Click the composer again to leave the drawer.

## Write and send

| Key | Effect |
| --- | --- |
| **Enter** | Send (or queue while a turn runs) |
| **Shift+Enter** | New line in the draft |
| **↑** on the first line, **↓** on the last | Earlier / newer prompts, including ones typed in the terminal |
| **Esc**, or **↓** past the newest | Get your draft back |

**Line breaks are sent as spaces.** So are tabs. For exact multi-line text, paste into the terminal. *Coming: keeping line breaks.*

Right-click the box for Cut, Copy, Paste, Select all.

## Queue, Send now, Stop

While a turn runs, **Send** becomes **Queue**.

- The draft is locked until it is sent or you cancel.
- It is sent when the turn ends and the prompt is visibly empty, also from a background tab.
- **Send now** tries during the turn, if the prompt is empty.
- **Cancel** unlocks the draft and sends nothing.
- Typing in the terminal cancels the queue.
- The queue pauses while the window is minimised or a dialog is open.

**Stop** sends Esc to Claude Code, once per turn. It is greyed or ignored when the app cannot verify a running turn; press Esc in the terminal then.

## Why a send was refused

The reason stays in the composer until its cause goes away.

| Message | Do this |
| --- | --- |
| **Open the terminal to check** | Look at the terminal. If Claude is clearly ready, press **Send anyway**. |
| **Answer the permission question in the terminal.** | Answer it there. |
| **Waiting for your answer in the terminal** | A tool or question is waiting. Look there. |
| **The current session could not be verified. Check the terminal.** | New session: send the first message in the terminal. |
| **The terminal is showing a full-screen view.** | Type `/tui default` in the terminal. |
| **The CLI input line already contains text or an attachment.** | Clear or send it in the terminal. |

**Send anyway** and **Send now** never override a recognised permission question or a pending tool. All messages: [[Troubleshooting]].

If you see **Press Enter**, your text reached Claude Code but was not submitted. Pressing it retries only the Enter key. It never pastes twice.

## Chips under the box

| Chip | What it does |
| --- | --- |
| **Model** | Pick `default`, `sonnet`, `opus`, `haiku`, `opusplan`, `fable`, or open Claude Code's own `/model` menu |
| **Effort** | `low`, `medium`, `high`, `xhigh`, `max` |
| **Context** | Runs `/context`. Shows the last reported size. |
| **Compact** | Runs Claude Code's `/compact`, after asking |
| **Clear** | Runs `/clear`, after asking |
| **/ …** | Opens the command list |

Which choices work is up to Claude Code. Answers appear in the terminal.

Chip values come from what was reported, not what you clicked. So:

- **Effort —** is normal in a fresh session. An `/effort` typed in the terminal may not show.
- **Context** can show the old size right after a compact, until Claude's next answer.

## The "/" list

Type `/` in an empty box, or click **/ …**.

- It lists built-in commands, skills, plugin commands and your own.
- **↑ / ↓** choose, **Tab** fills, **Enter** runs, **★** pins.
- The list is a local preview. Claude Code decides what really exists.

A command only runs when no turn is running and the prompt is quiet and empty. Remove attachments first.

## Pictures and files

- **Attach…** → **Choose files…** or **Paste picture**. You can also drop files on the chat.
- **Ctrl+V** pastes text if there is any, otherwise a picture. **Ctrl+Shift+V** pastes the picture.
- A picture shows as a thumbnail in the box. Files show as chips; **×** removes one.

For a picture, Chat first sends it and waits (up to 4 seconds) for `[Image #…]` on Claude's input line. Only then does it send your text. If you see **No image marker yet**, check the terminal: it may already hold the picture. Remove it there before you retry.

If you copy something else before sending, paste the picture again.

## Details panel

In wide windows, **Details** shows or hides it.

| Tab | Contents |
| --- | --- |
| **Tasks** | Claude's task list. Click to expand. |
| **Agents** | Subagents. Click for details or their transcript. |
| **Shells** | Background commands. See [[Terminal tabs]]. |
| **Files** | Files Claude edited or wrote in the loaded conversation (not a Git diff). Click a name to open it, the arrow for its edits, an edit to jump to it. |
| **Outputs** | Links, artifacts, pull requests, saved files and pictures. Links open in your browser. |

MCP tasks are not listed yet. *Coming.*

## Reading

- **Load earlier** shows older messages. **Jump to latest** follows new ones again.
- While Claude works, a line at the bottom shows its status, with **Stop**.
- Click a tool row to expand it. Long runs of tool calls start collapsed.
- Click a picture to enlarge it.
- Copying: drag within one message, then **Ctrl+C**. You cannot select across messages or copy by right-click yet. The terminal is the fallback.

## Markdown side panel

Click an existing Markdown path in an answer, or the file button under it.

- The file previews beside the chat (up to 1 MiB). **×** closes it.
- **Open in editor** uses your default app. **Ctrl+click** on a link shows the file in Explorer.
- Only files in the session's folder, or ones Claude wrote or edited, become links.
- A short name such as `NOTES.md` is looked up in the session's folder. If Claude meant a file elsewhere, check the path.
