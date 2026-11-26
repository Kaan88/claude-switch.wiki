# Chat view

Chat is a friendlier face over the same Claude Code that runs in the terminal. Your messages appear as bubbles on the right, Claude's answers as text, and tool calls as compact rows you can expand.

Switch with **Chat** / **Terminal** at the right of the tab strip, or **Ctrl+Shift+K** then **F6**. Your choice is also the default for new tabs.

## Know this first

- **New tabs use Claude Code's classic terminal view**, so Chat can send from the first message. This is **Settings → Sessions → Classic terminal view for Claude tabs** (on by default, for new tabs). If a tab shows Claude Code's full-screen view, Chat refuses to send and tells you to type `/tui default` or turn that setting on and open a new tab.
- **Chat answers most prompts for you.** Permission questions, Claude's questions, plans and Claude Code's menus show as cards in the chat (see below).
- **Some things are left to the terminal.** A card that Chat cannot read safely shows **Open terminal** instead of choices. That happens for a permission prompt while a subagent may be asking, for two tool calls waiting at once, for a question with several parts or several answers, for a menu with no numbered rows (shown read-only), and for any prompt that does not match what Chat expects. Answer it in the terminal.
- **After `/clear`, compaction or `/resume`** the tab follows Claude Code to the new session by itself. If it cannot, Chat says so; close the tab and open the session from [[Sessions]].
- **Chat is cautious.** When it is not sure Claude is ready, it keeps your draft and tells you why. Nothing is lost.
- Chat was not tried against every Claude Code version. Where the screen looks different from what Chat expects, it leaves the prompt to the terminal.

## Cards: permission, plan, question, menu

When Claude needs you, a card appears in the conversation. The line at the bottom says **Waiting for your approval** or **Waiting for your answer**.

- **Permission card:** shows the tool call (command, file and changes, MCP server and tool) and the terminal's own choices. Click a choice. Nothing is pre-selected and nothing is answered without your click.
- **Plan card:** a finished plan shows as Markdown in the conversation and is approved from a card with the terminal's own choices.
- **Question card:** Claude's questions (one single-choice question) show with their options. You can type your own answer or choose **Chat about this**.
- **Menu card:** Claude Code's menus, pickers and dialogs (such as the `/model` picker) show as a card with their choices.
- **Esc** on a card leaves the menu or declines the question or permission prompt.
- To decline with a comment, use the choice that lets you tell Claude what to do, or the comment field if the prompt offers one.
- While a card waits, sends are refused ("Answer Claude's question above.", "Answer Claude's request above.", "Choose in Claude Code's menu above, or open the terminal."). A card answers ahead of a queued draft, which stays queued until the card's keys have gone.
- Chat never presses **Shift+Tab** at a prompt, and a menu that only looks like a permission prompt is left to the terminal.

## The terminal drawer

The terminal sits under the chat. Open or close it with **Ctrl+Shift+E** or **Terminal ▴**. Drag the bar above it to resize.

It opens by itself when Claude seems to need you: a long-pending tool, a bell, a slash command, or the program ending. That is a hint, not proof. A slow tool can look the same.

Click the composer again to leave the drawer.

## Write and send

| Key | Effect |
| --- | --- |
| **Enter** | Send (or queue while a turn runs) |
| **Shift+Enter** | New line in the draft |
| **@** and a few letters | Completes a file path in the session folder |
| **Ctrl+R** | Searches your earlier prompts (**Ctrl+R** again for the next match, **Enter** fills the draft) |
| **↑** on the first line, **↓** on the last | Earlier / newer prompts, including ones typed in the terminal |
| **Esc**, or **↓** past the newest | Get your draft back |

**Line breaks are kept.** A message of several lines is sent once Claude Code shows it on its input line. Tabs are still sent as spaces.

The box is three lines tall and grows with your text, up to about 40% of the view.

When Claude Code suggests your next prompt (the grey text in the terminal), a **chip** with it appears. Click it to fill the draft.

Right-click the box for Cut, Copy, Paste, Select all. You can also select with the mouse: drag, Shift+click, double-click a word, triple-click all.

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
| **Mode** | Shows the permission mode and cycles it, like Shift+Tab at an idle prompt |
| **Effort** | `low`, `medium`, `high`, `xhigh`, `max` |
| **Context** | Runs `/context`. Shows the last reported size. |
| **Compact** | Runs Claude Code's `/compact`, after asking |
| **Clear** | Runs `/clear`, after asking |
| **/ …** | Opens the command list |

Which choices work is up to Claude Code. Answers appear in the terminal.

Chip values come from what was reported, not what you clicked. So:

- **Effort** shows the level the session started with (environment, `--effort`, settings, or the model's default) and follows `/effort` and `/model` typed in the terminal.
- **Mode** shows **Mode —** until the mode is known, and **Mode …** while it changes.
- **Context** right after a compact shows the size the compaction left, until Claude's next answer.

## The "/" list

Type `/` in an empty box, or click **/ …**.

- It lists built-in commands, skills, plugin commands and your own.
- **↑ / ↓** choose, **Tab** fills, **Enter** runs, **★** pins.
- The list is a local preview. Claude Code decides what really exists.

A command only runs when no turn is running and the prompt is quiet and empty. Remove attachments first.

The output of a slash command, and of a shell command you started with `!` in the terminal, shows in the conversation as a row with its output. Claude Code's menus show as cards, and slash commands no longer open the terminal drawer.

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
| **Outputs** | Links, artifacts, pull requests, saved files and pictures. Links open in your browser. Each shows an icon and its kind (PDF, document, link, pull request with repository and number, and so on). |

Background MCP tasks appear in **Shells** with their status, running time and result. **Tasks** follows Claude Code's task list (TaskCreate and TaskUpdate as well as TodoWrite). Every row's name opens its work: a task its plan update, an agent its transcript, a shell its output.

## Reading

- **Load earlier** shows older messages. **Jump to latest** follows new ones again.
- While Claude works, a line at the bottom shows its status, with **Stop**.
- Click a tool row to expand it. Long runs of tool calls start collapsed.
- Pictures, including screenshots from tools, show as captioned thumbnails. Click to enlarge. A picture that cannot be shown says why.
- Claude's readable thinking shows as a collapsed **Thought** row. Hook messages and errors, Stop hook feedback, CLAUDE.md files loaded on demand, session recaps and Claude Code's warnings show as small rows you can expand.
- **Run in background** appears on a running shell command while Claude Code offers it.
- **Selecting and copying:** drag across messages, then **Ctrl+C**, or right-click for **Copy**, **Select all**, **Copy message** and **Copy as Markdown**. Code blocks have a **Copy** button. **Esc** clears the selection. The same works in the Session view.

## Markdown side panel

Click an existing Markdown path in an answer, or the file button under it.

- The file previews beside the chat (up to 1 MiB). **×** closes it.
- **Open in editor** uses your default app. **Ctrl+click** on a link shows the file in Explorer.
- Only files in the session's folder, or ones Claude wrote or edited, become links.
- A short name such as `NOTES.md` is looked up in the session's folder. If Claude meant a file elsewhere, check the path.
