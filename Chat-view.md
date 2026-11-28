# Chat view

Chat is a friendlier face over the same Claude Code that runs in the terminal. Your messages appear as bubbles on the right, Claude's answers as text, and tool calls as quiet one-line rows you can expand.

Switch with **Chat** / **Terminal** at the right of the tab strip, or **Ctrl+Shift+K** then **F6**. Your choice is also the default for new tabs.

## Know this first

- **New tabs use Claude Code's classic terminal view**, so Chat can send from the first message. This is **Settings → Sessions → Classic terminal view for Claude tabs** (on by default, for new tabs). If a tab shows Claude Code's full-screen view, Chat refuses to send and tells you to type `/tui default` or turn that setting on and open a new tab.
- **Chat answers most prompts for you.** Permission questions, Claude's questions, plans and Claude Code's menus show as cards in the chat (see below).
- **A message that has to wait is held, not refused.** It goes out by itself when Claude Code is ready (see below).
- **Some things still need the terminal.** The list is in [[Troubleshooting]].
- **After `/clear`, compaction or `/resume`** the tab follows Claude Code to the new session by itself. If it cannot, Chat says so; close the tab and open the session from [[Sessions]].
- Chat reads Claude Code's screen, and was not tried against every Claude Code version. Where the screen looks different from what Chat expects, it leaves the prompt to the terminal.
- **Chat refused nearly everything in 0.1.2?** That is fixed in 0.1.3. Install it ([[Installing and updating]]).

## Cards: permission, plan, question, menu

When Claude needs you, a card appears in the conversation. The line at the bottom says **Waiting for your approval** or **Waiting for your answer**.

- **Permission card:** shows the tool call (command, file and changes, MCP server and tool) and the terminal's own choices. Click a choice. Nothing is pre-selected and nothing is answered without your click.
- **Prompts from subagents, or from several tool calls made at once:** the card shows the prompt as Claude Code draws it: the tool, whose call it is (for example "from the general-purpose agent"), the command or file, the question and its choices. Scroll a long one: the choices can be clicked only once you have seen all of it. If the prompt changes in the terminal, nothing is approved and the card shows the new one. To decline with a comment here, use **Open terminal**.
- **Plan card:** a finished plan shows as Markdown in the conversation and is approved from a card with the terminal's own choices.
- **Question card:** shows Claude's question while it waits, with its choices and their descriptions. One single-choice question is answered with one click. You can also choose **Chat about this**.
- **Your own answer:** type it in the card's field. Chat types it on Claude Code's "Type something" row and confirms only once the screen shows exactly that text. It cannot start with a digit.
- **Several questions, or checkboxes:** the card shows a form's pages, with a field for your own answer, and its review before you submit. Chat checks the screen before each key. If anything differs, it stops, says why and leaves the rest to the terminal.
- **Menu card:** Claude Code's menus, pickers and dialogs (such as the `/model` picker) show as a card with their choices. From 0.1.4 this includes the question whether you trust a new folder.
- **Claude Code panel:** a screen with nothing to choose, such as `/usage` (with its usage bars), shows read-only with **Close (Esc)**, or **Open terminal** if Esc is not offered. Close it before you send.
- **Esc** on a card leaves the menu or declines the question or permission prompt.
- To decline with a comment, use the choice that lets you tell Claude what to do, or the comment field if the prompt offers one.
- While a card waits, sends are refused ("Answer Claude's question above.", "Answer Claude's request above.", "Choose in Claude Code's menu above, or open the terminal."). A card answers ahead of a held draft, which stays held until the card's keys have gone.
- Using the terminal while a card is sending its keys stops it before the next one.
- Chat never presses **Shift+Tab** at a prompt, and a menu that only looks like a permission prompt is left to the terminal.

Prefer to answer in the terminal? Turn off **Settings → Chat → Answer menus from the chat**. Menus, pickers, plans and permission prompts then stay in the terminal. Claude's questions keep their cards.

## Denied tool calls

A tool call that was refused says so in the conversation instead of "failed": **blocked by auto mode**, **denied by a rule** or **you said no**. Open the row to see why.

A card under the conversation counts the denials since your last message and lists what was denied and why. It never blocks sending.

- **Review blocked calls…** opens Claude Code's own list of calls auto mode blocked (`/permissions`) as a card. Choose a call to see its command, then **Approve** or **Retry now**, and apply with the button below (such as **Approve 1 blocked**). Approving adds no rule. After an approval nothing runs until your next message; a retry starts at once, and auto mode checks it again.
- A rule's denial stays until the rule changes (**Open /permissions**). Chat shows the rules read-only; change them in the terminal.
- **Ask Claude to retry** only puts a sentence in the message box. Nothing is sent.

## Rewind to an earlier prompt

Point at a prompt you typed and click **Rewind** under it, or right-click it → **Rewind to here…**. Claude Code must be idle with an empty prompt. Not offered while a subagent's conversation is shown.

Chat opens Claude Code's own rewind list, finds that prompt, and then **asks you** what to restore, with Claude Code's choices (such as the conversation, the code, or both). Nothing is chosen for you; **Cancel** backs out. The screen is checked before every key. If something does not match, Chat stops and says why; finish in the terminal.

- Not offered on slash commands.
- **Chat still shows the later messages** after a rewind. Claude Code does not remove them from the transcript.

## Copy and Branch under messages

From 0.1.6, pointing at your message or at the last answer of a turn shows a row of buttons under it (the newest answer always has it):

- **Copy**: the message as shown.
- **Rewind** (under your own prompts): as above.
- **Branch**: a new session that goes on from a copy of the conversation cut at that message. From your message it keeps Claude's whole answer to it; from an answer it ends with that answer. The original session is not touched. Branch is offered only where a turn ended, never mid-turn and not while a subagent is shown. A branch has no file backups for rewinding code changes made before the cut.

## Background work

- **Run in background:** while a single shell command is running and Claude Code shows its "ctrl+b to run in background" hint under it, a card offers this.
- **Stop agent:** a card offers it for a running background agent, while Claude Code's input line is empty and its agent list is available. Chat drives that list, checking each step.

## The terminal drawer

The terminal sits under the chat. Open or close it with **Ctrl+Shift+E** or **Terminal ▴**. Drag the bar above it to resize.

It opens by itself for what Chat cannot read: for example when the terminal stays silent for a few seconds and Chat sees no prompt or card it understands, or when the program ends. That is a hint, not proof. It stays closed while a card can answer.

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
| **Ctrl+Z** / **Ctrl+Y** or **Ctrl+Shift+Z** | Undo / redo |
| **Ctrl+← / →** (add **Shift** to select) | Move by word |
| **Ctrl+Backspace** / **Ctrl+Delete** | Remove the word before / after the cursor |

**Line breaks are kept.** A message of several lines is sent once Claude Code shows it on its input line (Chat waits up to 5 seconds). Tabs are still sent as spaces.

The box is three lines tall and grows with your text, up to about 40% of the view.

When Claude Code suggests your next prompt (the grey text in the terminal), a **chip** with it appears. Click it to fill the draft.

Right-click the box for Undo, Redo, Cut, Copy, Paste, Select all. Typing is undone a word at a time; a paste, a cut or a recalled prompt is one step. Sending a message clears the undo history. You can also select with the mouse: drag, Shift+click, double-click a word, triple-click all.

## Held messages, Send now, Stop

**Message Claude while it works (from 0.1.6):** while a turn runs, **Send** types your message into Claude Code's input, as typing in the terminal does, and Claude Code hands it to Claude inside the running turn. The box is free for the next message at once. Your message shows in the conversation, and so does Claude's reply, also when Claude Code shows it as an update line ("· summary"). If Claude Code's input does not read empty, the message is held instead, as below.

A message is held when Claude Code is still drawing its prompt, a command is printing, a new chat is not ready yet, or (from 0.1.4) Claude Code's input still holds text. Chat never clears that text.

- The draft (text and attachments) is locked until it is sent or you cancel.
- It goes out by itself once Claude Code's input is idle and empty, also from a background tab.
- **Send now** sends during the turn. If the input does not read empty yet, the message waits and goes as soon as it does (*Sends as soon as Claude Code's input reads empty.*). If Chat cannot read the prompt at all, it sends anyway, because you asked.
- **Cancel** unlocks the draft and sends nothing.
- Typing in the terminal cancels the queue.
- The queue pauses while the window is minimised or a dialog is open.

**Stop** sends Esc to Claude Code, once per turn. It is greyed or ignored when the app cannot verify a running turn; press Esc in the terminal then.

**Stopped before Claude answered?** Claude Code puts your message back on its own input line. Chat clears it there and puts the text back in the message box (paste a picture again). If your box already holds a draft, Chat leaves the message in the terminal and says so: send or clear it there, then send your draft.

## When a send is refused

Chat decides from the terminal screen whether Claude Code is ready: an empty, quiet input with no working line. Resuming a session, stopping with Esc or typing a command in the terminal needs no extra step from you.

Refused outright are things that waiting cannot fix. The reason stays in the composer, and your draft is kept.

| Message | Do this |
| --- | --- |
| **The CLI input line already contains text or an attachment.** | Shown for **Send anyway**; a normal send is held instead. Send or clear the text in the terminal (Chat will not delete what you typed there), then send again. |
| **Answer Claude's request above.** / **Answer Claude's question above.** | Answer on the card. |
| **Answer the permission question in the terminal.** | Answer it there. Nothing overrides this. |
| **The current session could not be verified. Check the terminal.** | New session: send the first message in the terminal. |
| **The terminal is showing a full-screen view.** | Close it, or type `/tui default` in the terminal. |
| **Claude Code has ended.** | Close the tab and open the session again. |

All messages: [[Troubleshooting]].

If you see **Press Enter**, your text reached Claude Code but was not submitted. Pressing it retries only the Enter key. It never pastes twice.

## Chips under the box

The chips are grouped: session values, actions, and panels. **Effort** has a small five-dot meter. Which chips show, and in what order, is set in **Settings → Chat**. There you can also add up to three of your own commands as chips (for example `/review --strict`). Clicking one runs it with the same checks as any command.

| Chip | What it does |
| --- | --- |
| **Model** | Pick `default`, `sonnet`, `opus`, `haiku`, `opusplan`, `fable`, or open Claude Code's own `/model` menu |
| **Mode** (**Permission mode** in Settings) | Shows the permission mode and cycles it, like Shift+Tab at an idle prompt. Shown only when there is room. |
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

A command only runs when no turn is running and the prompt is quiet and empty. If the prompt is not quiet yet, Chat waits up to three seconds and then runs it. Remove attachments first.

The output of a slash command, and of a shell command you started with `!` in the terminal, shows in the conversation. Longer output is a card under its row that you can fold. Claude Code's menus show as cards, and slash commands do not open the terminal drawer.

## Pictures and files

- **Attach…** → **Choose files…** or **Paste picture**. You can also drop files on the chat.
- **Ctrl+V** pastes text if there is any, otherwise a picture. **Ctrl+Shift+V** pastes the picture.
- A picture shows as a thumbnail in the box. Files show as chips; **×** removes one.

For a picture, Chat first sends it and waits (up to 20 seconds) for `[Image #…]` on Claude's input line. Only then does it send your text. If you see **No image marker yet**, check the terminal: it may already hold the picture. Remove it there before you retry.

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
- While Claude works, a line at the bottom shows its status, with **Stop**. While a card waits, it says **Waiting for your answer** or **Waiting for your approval** instead.
- Click a tool row to expand it. Long runs of tool calls start collapsed. Failed calls stand out.
- **Settings → Sessions → Chat reading width** sets the width of the conversation: Narrow, Medium, Wide or Full.
- Scrollbars show while you scroll or hover, then fade.
- Pictures, including screenshots from tools, show as captioned thumbnails. Click to enlarge. A picture that cannot be shown says why.
- Claude's readable thinking shows as a collapsed **Thought** row. Hook messages and errors, Stop hook feedback, CLAUDE.md files loaded on demand, session recaps and Claude Code's warnings show as small rows you can expand.
- **Selecting and copying:** drag across messages (or double-click a word and drag on to select by words; triple-click for rows), then **Ctrl+C** (it copies the conversation's selection when the message box has none), or right-click for **Copy**, **Select all**, **Copy message** and **Copy as Markdown** (and, on a prompt you typed, **Rewind to here…**). Code blocks have a **Copy** button. **Esc** clears the selection. The same works in the Session view.

## Markdown side panel

Click an existing Markdown path in an answer, or the file button under it.

- The file previews beside the chat (up to 1 MiB). **×** closes it.
- Drag the divider to widen it. The button in its toolbar changes the reading width (Narrow, Medium, Wide, Full). The full path is shown under the name.
- Code files get syntax colours, line numbers and indented wrapping. Unknown languages and files over 256 KiB stay plain.
- **Open in editor** uses your default app. **Ctrl+click** on a link shows the file in Explorer.
- Only files in the session's folder, or ones Claude wrote or edited, become links.
- A short name such as `NOTES.md` opens the file of that name that Claude wrote elsewhere in the session, if there is one. A file of that name in the session folder is then offered beside it (**Also in …**). Check the path shown.
