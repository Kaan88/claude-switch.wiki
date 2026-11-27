# Troubleshooting

Find the message with your browser's search (**Ctrl+F**). Newer or older versions may word things differently.

## Chat will not send

**On 0.1.2, Chat refused nearly every message** (also pictures, slash commands and the Mode chip), typically when the app was started from the Start menu. This is fixed in 0.1.3: install it ([[Installing and updating]]).

From 0.1.3, a message that only has to wait (a running turn, a prompt still being drawn) is **held** and goes out by itself, with **Send now** and **Cancel**. See [[Chat view]]. Your draft is kept in the cases below.

| Message | Cause | Fix |
| --- | --- | --- |
| **The terminal is showing a full-screen view. Return to the CLI prompt first.** / **Claude Code is drawing its full-screen view…** | A full-screen program is open, or Claude Code uses its full-screen renderer. | Close the full-screen view. For the renderer: type `/tui default` in the terminal (`/tui` alone shows which is active), or turn on **Settings → Sessions → Classic terminal view for Claude tabs** and open a new tab. |
| **The current session could not be verified. Check the terminal.** | Most often a brand-new session: no transcript exists until the first message. | Type the first message in the terminal. If it persists, close the tab and reopen the session. |
| **Session changed in the terminal. Reopen the session to attach its transcript.** | The tab could not follow `/clear`, `/resume` or similar to the new session. (Normally it follows by itself.) | Use the Terminal layout, or close the tab and open the new session from Sessions. |
| **No quiet, empty Claude Code prompt is visible. Check the terminal.** | A command (chip or `/`) needs an idle, empty prompt, and none appeared in time. | Clear the input line or close any menu in the terminal. Try again, or type the command there. |
| **The CLI input line already contains text or an attachment.** | Something is typed in the terminal. From 0.1.4 a normal send is held instead, and goes once the input reads empty; typing in the terminal cancels the hold (draft kept). | Send or delete it there, then send again. |
| **The CLI input line is not visibly empty.** | Same, during **Send now** with nothing queued. From 0.1.4 a queued message waits instead (*Sends as soon as Claude Code's input reads empty.*). | Wait, or use the terminal. If the input looks empty to you, see *Screen reports* below. |
| **Close the CLI menu in the terminal before sending.** | A menu is open. | Finish it or press Esc there. |
| **Answer Claude's request above.** / **Answer Claude's question above.** | A permission, plan or question card is waiting in the chat. | Answer it on the card. |
| **Choose in Claude Code's menu above, or open the terminal.** | A menu card is showing. | Choose there, or press **Esc** on the card. |
| **Close Claude Code's panel above to send.** | A read-only panel (such as `/usage`) is open. | Press **Close (Esc)** on the card, or finish in the terminal. |
| **Answer the permission question in the terminal.** | Chat cannot answer this prompt safely. | Answer it there. Nothing overrides this. |
| **Claude Code may be waiting for your answer in the terminal.** | The terminal went silent with nothing Chat can read (or a tool is just slow). The drawer opens. | Check the terminal. |
| **The terminal rang its bell. Check the terminal.** | Claude Code wants attention. | Look there. |
| **Claude Code commands are shown in the terminal.** | A command's result is in the terminal. | Finish there. |
| **Bracketed paste is unavailable.** | The program cannot take pasted text safely now. | Type in the terminal. |
| **A turn is running. Use Queue to send after it ends.** | Claude is busy. | Queue, or wait. |
| **A turn is running. Wait for it to finish before running this command.** | Commands need an idle prompt. On 0.1.3 this also came after `/model` with nothing running, so the effort could not be changed: fixed in 0.1.4. | Wait, or Stop. |
| **Queue paused while the terminal has focus.** | You are in the drawer. | Click the composer. |
| **Queue cancelled by terminal input or layout change. Draft kept.** | You typed in the terminal or switched layout. | Send or queue again. |
| **The session changed or ended. The queue was cancelled; draft kept.** | As it says. | Check the terminal, then resend. |
| **Claude Code put your last message back on its input…** | You stopped before Claude answered, and Chat did not clear it (your box holds a draft, or clearing failed). | Send or clear it in the terminal, then send your draft. |
| **…check that its input is empty before you send.** | Your message came back to the box, but Claude Code kept drawing. | Look at the terminal's input line first. |
| **Claude Code has ended.** | The program exited. | Close the tab and open the session again. |
| **The draft has unsupported control characters.** | Hidden characters in pasted text. | Delete and retype that part. |
| **Remove attachments before running a slash command.** | Commands take no attachments. | Click **×** on each. |

### Screen reports

From 0.1.4, when Chat cannot send because of what it read on the screen (*not visibly empty*, *already contains text*, *No quiet, empty Claude Code prompt*, *Close the CLI menu*), or says *Claude Code may be waiting for your answer in the terminal*, it keeps what it read: the terminal screen (`screen-….ansi`) and a note of why (`screen-….txt`) in `%APPDATA%\claude-switch\screen-reports`. They stay on your computer; the newest 20 are kept, at most one a minute per tab.

If Chat refused while the terminal looked fine to you, attach the newest pair to a bug report. **Look at them first**: the screen holds your conversation's text.

### Text or pictures stuck half-way

| Message | Fix |
| --- | --- |
| **Input is already in the CLI. Use Press Enter…** | Click **Press Enter**. Do not resend. |
| **Staged input not confirmed.** | Check the terminal. Press Enter will not paste again. |
| **The command did not appear on the CLI input line** / **Command not submitted.** | Check the input line in the terminal, remove leftovers, retry. |
| **The message did not appear on the CLI input line, so Enter was not pressed.** / **Message not submitted.** | Check the input line in the terminal and remove leftovers, then retry. |
| **No image marker yet.** / **Image send interrupted.** | The CLI may already hold the picture. Remove it in the terminal, then retry. |
| **The clipboard changed.** | Paste the picture into Chat again. |
| **No empty CLI input line for the picture.** | Clear the input line in the terminal. |
| **Claude Code did not report a model / effort change.** | Check the terminal. |

### What still needs the terminal

- Text you typed on Claude Code's input line: Chat will not delete it.
- A permission prompt Chat cannot show whole (taller than the terminal, or a line that does not fit the card). Also declining with a comment a prompt from a subagent or from several calls made at once.
- Changing a permission rule (the `/permissions` tabs are read-only in Chat), and a blocked call Chat cannot show whole.
- A dialog Chat does not recognise (the drawer opens by itself after a few silent seconds).
- Claude Code's full-screen view, or another full-screen program.
- A session whose identity could not be verified.
- A card step the screen did not follow in time. The card says which and offers **Open terminal**.

Nothing is answered unless you click. Chat was not tried against every Claude Code version, so a new wording after a Claude Code update can land here. If it does, [open an issue](https://github.com/Kaan88/claude-switch/issues) and give your Claude Code version.

### Rewind

| Message | Fix |
| --- | --- |
| **Claude Code is not at an idle, empty prompt, so nothing was sent…** | Wait for the turn to end and clear the input line. |
| **The terminal's rewind list does not show this prompt…** / **… shows a later prompt the same way…** | Rewind in the terminal. |
| The conversation still shows the later messages | Expected. Claude Code keeps them in the transcript. |

## Opening a session

| Message | Cause | Fix |
| --- | --- | --- |
| **This session is already open in a terminal / the desktop app (account …, process …). Close it there first.** | Two copies would lose messages. | Close it there, or **Open a copy**. The desktop app keeps even idle sessions open. |
| **This session was opened a moment ago. Give it a few seconds to start.** | Short guard against a double start. | Wait about 20 seconds. |
| **A launch reservation is still active for the verified session.** | An earlier launch was interrupted. | Wait a minute. |
| **Could not verify that the session is closed in every account.** | Running-session records could not be read completely. | Press **F5** and retry. |
| **The account "…" is not signed in to the CLI yet.** | As it says. | **Accounts…** → **Sign in to CLI**. |
| **… cannot reach this transcript through its projects directory.** / **Could not use Main's projects directory for …** | That account has its own separate transcript folder, so it does not see shared sessions. The app will not replace it. | Open the session with the first account. Check **Accounts…** for what is not shared. |
| **A native .exe is required; batch shims are not supported** / **A native claude.exe on PATH is required…** | Only `claude.cmd`/`.bat` was found. | Install the native Claude Code CLI and make sure `claude.exe` is on `PATH`. Restart Claude Switch. |
| **That folder does not exist or is not accessible.** | New session folder is wrong. | Correct the path. |
| **The original session folder is not available.** | The folder was moved or deleted. | Restore it. |
| **Desktop handoff timed out after 30 seconds.** | Claude Code did not answer. | Look in Desktop before retrying. |
| **The Claude desktop app was not found on this computer.** | Not installed, or not in a known place. | Install it from Anthropic. |
| **The Claude desktop app was found, but its installation could not be verified.** | Signature or registration check failed. | Repair or reinstall the desktop app. |

## `--agent '…' not found`

The new handover chat ends with `--agent '…' not found. Available agents: …`. This comes from Claude Code.

The agent name is wrong for that account or project. Often a **model** name was put in the agent setting.

Fix: **Settings → Handovers → New chat starts as**: choose **None (plain Claude)** or an agent from the list. Then **Handovers…** in the session's details still has your saved text.

## Two windows

- Names, pins, hiding and settings from two windows are merged: each window applies only its own changes. Only the same field changed differently in both is refused, with a notice naming it. Nothing asks for a restart.
- **The second window does not save its tabs unless it is the last one.** While the first window runs, closing the second leaves the first window's saved tabs alone. If the second window closes after the first has gone, it saves its own tabs (when it has any).
- Only one window restores tabs at start, even if two start together.

## Saving names, pins and settings

| Message | Cause | Fix |
| --- | --- | --- |
| **… marks.json changed on disk. Restart before saving marks.** | Usually an older version with two windows. | Update. If it still shows, close all Claude Switch windows and open one, then redo the change. |
| **Settings changed on disk. Restart to use the current settings.** | Same, for settings. | Same. |
| **Another window changed these settings. Review the current values and retry.** | Both changed the same setting. | Check the value and set it again. |
| **Settings could not be read** | Damaged settings file. | **Reset settings** (keeps a backup). See [[Settings]]. |
| **Session marks are read-only** / **Repair marks.json before starting a handover session.** | The marks file in `%APPDATA%\claude-switch` is damaged. | Move it aside as a backup. Local names and pins start empty. |

## Handovers

| Message | Fix |
| --- | --- |
| `/switch-compact` fails and rejects `--background` | The `claude-switch` on your `PATH` is older than 0.1.2. Install 0.1.2, then check `where.exe claude-switch`. |
| **Could not read the transcript.** on a large session | An older `claude-switch` can do this. Update it, as above. |
| **OpenCode executable not found.** | Install OpenCode, or set `OPENCODE_EXE` to its full path and restart. |
| **OpenCode did not list any models.** | Set up a provider in OpenCode. Then **Refresh models**. |
| **OpenCode did not complete the summary.** / **returned no assistant text** / **returned a tool event in text-only mode** | Try again or pick another model. |
| **No consent for …** (command line, plugin) | Make one handover in the window and approve the provider. |
| **Choose a provider/model in the window or specify --model.** | Same. |
| **Session not verified** / **The terminal's session changed or could not be verified. Nothing was sent.** | Start the handover from the session's row in Sessions. |
| **Session not indexed yet** | Press **F5** and try again. |
| **Sign in to Claude Code as … first.** | **Accounts…** → **Sign in to CLI**. |
| **Timed out waiting for the handover window. The outcome is unknown…** | Look for the new tab before retrying. |
| The handover dialog closed and nothing opened yet | It is being written. See the strip above the [[Sessions]] list; the review opens when it is ready. |
| **Handover failed** in that strip | Read the reason, then **Retry**. |
| **Continue here** stopped with a reason and a saved file path | The handover is saved there. Fix what the reason says (a draft in the message box, a message sent after the handover was made, a full-screen view) and make it again, or paste the saved file into the chat. |
| **A transcript record exceeds 48 MiB** | This session cannot be handed over. |
| **Handover transcript exceeds 64 MiB** | Older version. Update the app. The current limit is 2 GiB. |

## Delete, search by meaning, OpenCode

| Problem | Fix |
| --- | --- |
| **Delete session…** is greyed | The session is running, open in a tab or pinned. Close it or unpin it. |
| The original was not deleted after a copy or handover | If a notice appeared, it says why. A copy's original waits until the copy's transcript is written. |
| **Search by meaning is off** | Turn on **Settings → Sessions → Search and group by meaning**. |
| **Ask about past sessions…** says to summarize first | Run **Summarize sessions for search by meaning…**. |
| A reopened OpenCode tab shows another session | It uses `--continue`: the folder's last OpenCode session. |

## Usage

See the table in [[Accounts and usage]]. After signing in outside the app, click **Refresh**.

## Other

| Problem | Fix |
| --- | --- |
| **Paste not sent** | Use the Chat composer for several lines. |
| **Not every link was made** | A file or folder is in the way, or in use. Close Claude Code and click **Link now** again. |
| **Tabs not reopened: …** | The list says why for each. Open them from Sessions. |
| A file link in chat does nothing | Only existing files in the session folder, or ones Claude wrote, are links. |
| **This file exceeds the 1 MiB preview limit.** / **is not UTF-8** | **Open in editor**. |
| An extra account's Desktop stays at sign-in | Use email sign-in. See [[Accounts and usage]]. |
| Dim text has darker patches on a transparent terminal | Known limit. Raise **Background opacity**. |
| Your own themes disappeared | A version older than 0.1.2 that shares your settings can drop them when it saves appearance changes. Use one version, and keep an **Export file…** copy. |

## Still stuck?

[Open an issue](https://github.com/Kaan88/claude-switch/issues). Quote the message exactly. Remove names, paths and conversation text from screenshots first: issues are public.
