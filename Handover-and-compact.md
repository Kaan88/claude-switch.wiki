# Handover and compact

## Which one do I want?

| | Claude Code `/compact` | Claude Switch handover |
| --- | --- | --- |
| Where you continue | Same session | The same tab after `/clear` (default), a **new** tab, or OpenCode |
| Who writes the summary | Claude | An OpenCode model you choose |
| Can you edit it first? | No | Yes |
| Original conversation | Replaced in context by a summary | Left untouched |
| Account | The same | Any of your accounts |

Use `/compact` to make room and carry on. Use a handover to start clean, to move to another account, or to check what carries over.

The **Compact** chip in [[Chat view]] is Claude Code's `/compact`, not a handover.

## Before your first handover

- Install **OpenCode** with at least one model provider set up. The app looks on `PATH` and in common install folders. You can set `OPENCODE_EXE` to its full path.
- Sign in to the CLI for the account that will continue.

## How do I make one?

1. Right-click a session → **Compact and open…**. Or right-click a tab → **Compact and open as…**. Or use **Open as…** or the command palette.
2. Pick the **OpenCode model** (the summarizer) and **Open as** (the account).
3. Optional: edit **Focus**.
4. Click **Make handover** (**Ctrl+Enter**).
5. The first time for a provider, read **Allow this provider?** and confirm (**Allow and make handover**).
6. The dialog closes and the handover is written in the background, so you can carry on. The **Review handover** window opens by itself when it is ready. **Review the text.** Edit it freely.
7. Click **Continue here**. When a Claude Switch tab runs the session, Switch sends `/clear` in that tab, follows the tab to the new session and sends the handover as its first message, through the same checks as Chat. The old session is marked **Handed over** in its tab and in [[Sessions]].
8. If no tab of this window runs the session, or you chose **A new tab** in Settings, the button reads **Open in CLI** and a new tab opens in the same folder (check the **New session name** and **Agent** first).

At the review step you can also:

- Click **In OpenCode** to continue there instead. A new OpenCode tab opens in the session's folder, beside its tab, with the handover as its first prompt. A very long text, or one starting with `-`, is replaced by a request to read the saved file; OpenCode may ask permission to read it. The Claude session is left as it is. See OpenCode tabs in [[Terminal tabs]].
- Tick **Delete the original session afterwards** (**Alt+D**). It is off every time. It moves the original to the **Recycle Bin**, only after the handover has started successfully, with the same checks as **Delete session…** (see [[Sessions]]). A session that is pinned, running or open in a tab is kept, with a notice. So if a new tab opens while the original is still open, the original stays until you close its tab and delete it yourself.

Only the tab that continues switches to Chat. Your default for new tabs is kept. Once the first message has gone, Claude Code's own name follows with `/rename`.

**When Continue here stops.** It never clears the session if you sent a message after the handover was made (it says to make the handover again), and never clears under a draft in the message box. A tab that shows Claude Code's full-screen view stops at once and says how to fix it (see Classic terminal view in [[Settings]]). A step that does not happen in time stops with the reason and the path of the saved file, so nothing is lost. A handover made in the middle of a turn misses the rest of that turn.

You can also **Copy** it or **Save as…** a Markdown file (in a narrow window both are under **More ▾**). **Cancel** saves nothing. A model request times out after two minutes.

The summary sections are short. Long fields are cut at a line with a visible `[cut]`. Read them before you open.

The summary has an **In flight and promised** section: jobs, workers and reviews still running, and what was promised when they report. The instructions section holds only rules still in force, **Files** leaves out temporary paths and keeps the 30 most recent, and the task list is marked as possibly out of date.

## While it is being written

- You can have several handovers being written at once, one per session.
- The review waits until no dialog or menu is open and you have stopped typing for a moment, and ignores keys already on their way. To edit, click in its text, or press **Tab**.
- If the window is not in front, its taskbar button flashes (if it is hidden in the notification area, a notice says the handover is ready).
- A strip above the [[Sessions]] list shows **Writing handover** (with **Cancel**), **Handover failed** (with the reason and **Retry**) and **Handover ready** for a review you closed without acting on it (**Review**, or **✕** to discard it). The session's details show the same.
- Closing the app asks first while a handover is being written or waiting to be opened. A review you have not opened or saved is lost when the app closes.

## Focus text

Focus tells the summarizer what to stress, for example *"keep the open review findings"*. It changes emphasis only.

The box may be filled in already: if Claude wrote a line starting with `/compact …` in the conversation, its text is used.

If you give no focus, Switch picks one from the session on your computer: one for coordination (sessions run by agents), one for non-code work, or the default. The dialog says which was picked and lets you edit it; an edit makes it your own. You can change or reset the three texts in **Settings → Handovers** (**Default focus text**, **Focus for coordination**, **Focus for non-code work**, each with **Reset**).

## What is sent, and what is not

**Sent to the model's provider through OpenCode:** Claude's reply text, fixed names for kinds of tools, and your focus.

**Not sent:** your prompts, tool arguments, command bodies, file paths from tool records, tool results, pictures, thinking.

**Added on your computer** to the finished text: excerpts of your prompts and the tool evidence.

Be aware: Claude's own replies and your focus can contain paths or private details. OpenCode keeps an archive of its run, and your provider's retention rules apply.

To withdraw permission: **Settings → Handovers → Forget consents**.

## Which agent does the new chat start as?

Two different settings are easy to mix up:

| Setting | Meaning |
| --- | --- |
| **OpenCode model** (in the dialog) / **Summary written by** (in Settings) | Who **writes the summary**, e.g. `provider/model` |
| **Agent** (in the dialog) / **New chat starts as** (in Settings) | What the **new Claude Code chat starts as** |

When you continue in place, the tab keeps its agent; the agent applies only to a new tab.

- **Default (Claude)** adds no agent. This is what most people want.
- **Alt+A** opens the agent picker. It lists the account's agents, the project's `.claude/agents`, and plugin agents.
- Set a default in **Settings → Handovers → New chat starts as**. It lists the agents your accounts really have, with **None (plain Claude)** first. An agent the target account lacks is skipped with a notice.
- Changing the account in the dialog resets the agent to your default.
- Agents work for the CLI only, not Desktop.

If an older setting still holds a wrong name, the new chat can fail with `--agent '…' not found`. See [[Troubleshooting]].

## The new session's name

When a new tab opens, its name is the old name plus ` · continued` (then ` · continued 2`, and so on). Edit it before opening (**Tab** moves to the field). One line, up to 200 characters.

The new session's row says **From** and the old name, and the Threads view shows it as the continuation of the old one (see [[Sessions]]), also after continuing in place.

## Where the files are

- Saved handovers: `%APPDATA%\claude-switch\handover`, named after the session and time.
- The newest 20 per session are kept.
- **Handovers…** in the details pane lists them. Click one to open it.
- A handover is saved there when you open it. **Save as…** writes a copy where you choose.

A very long handover (over 15,000 characters) is not passed on the command line. The new session is asked to **read the saved file** instead. Keep that file until it has.

## From inside Claude Code

With the plugin installed ([[Installing and updating]]):

```text
/switch-handover:switch-compact Keep the open review findings
/switch-handover:switch-compact agent:my-plugin:reviewer Keep the open review findings
```

- First, make one handover in the app with the same provider, so consent and model are saved.
- Only a **first** word starting with `agent:` sets the agent. Everything else is focus.
- There is **no review step**. It makes the handover and opens it.
- It **runs in the background**. The chat gets one line and its turn ends there, so the old session does not carry on.
- It continues in the tab that runs the session, as **Continue here** does. If there is none, it opens a tab beside it in the running Claude Switch window. Only when Switch is not running does it start it.
- If it fails, Claude Switch shows a notice, or a message box when no window is open.
- If the line says the handover may have started, check Claude Switch **before** running it again.
- It needs Claude Switch **0.1.2** or later. An older `claude-switch` on `PATH` refuses it.
- It never deletes the original.

## From a terminal

```powershell
claude-switch compact --session latest --cwd . --print
claude-switch compact --session latest --cwd . --as work --open --name "Weather app follow-up"
```

| Option | Meaning |
| --- | --- |
| `--session <id\|latest>` | Required |
| `--cwd <folder>` | Folder used to pick the session |
| `--model provider/model` | Overrides the remembered model |
| `--as <account>` | Account to use |
| `--focus-file <file>` | UTF-8 text file with the focus |
| `--print` | Print Markdown only (the default) |
| `--save` | Also keep a local copy |
| `--open` | Save and start the new session |
| `--background` | With `--open`: return at once; Claude Switch shows the result |
| `--agent <name>`, `--name <title>` | Only with `--open` |

You must have given consent for the provider in the window first.

## Automatic handover

**Settings → Handovers → Hand over automatically** has three choices: **Off**, **Ask first** and **Automatic**. It replaces Claude Code's own compaction in Claude Switch's own tabs (tabs started after you set it, same account). **When the context reaches** sets the point (after the turn ends). The handover continues in place, and the old chat is linked and marked handed over. It never deletes the original. If an automatic handover fails, Switch asks with the dialog the next time instead of leaving the session without compaction.
