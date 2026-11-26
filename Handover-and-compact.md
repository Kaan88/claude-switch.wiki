# Handover and compact

## Which one do I want?

| | Claude Code `/compact` | Claude Switch handover |
| --- | --- | --- |
| Where you continue | Same session | A **new** session |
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
5. The first time for a provider, read **Allow this provider?** and confirm.
6. **Review the text.** Edit it freely.
7. Check the **New session name** and **Agent**.
8. Click **Open in CLI**. A new tab opens in the same folder.

You can also **Copy** it or **Save as…** a Markdown file. **Cancel** saves nothing. A model request times out after two minutes.

The summary sections are short, and a long one can be cut off. Read them before you open.

## Focus text

Focus tells the summarizer what to stress, for example *"keep the open review findings"*. It changes emphasis only.

The box may be filled in already: if Claude wrote a line starting with `/compact …` in the conversation, its text is used.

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
| **OpenCode model** (in the dialog) | Who **writes the summary**, e.g. `provider/model` |
| **Agent** (in the dialog) / **Default CLI agent** (in Settings) | What the **new Claude Code chat starts as** |

- **Default (Claude)** adds no agent. This is what most people want.
- **Alt+A** opens the agent picker. It lists the account's agents, the project's `.claude/agents`, and plugin agents.
- Set a default in **Settings → Handovers → Default CLI agent**. Leave it blank for plain Claude.
- Changing the account in the dialog resets the agent to your default.
- Agents work for the CLI only, not Desktop.

**Careful:** the Settings field accepts any well-formed name. A model name there makes the new chat fail with `--agent '…' not found`. See [[Troubleshooting]].

## The new session's name

It is the old name plus ` · continued` (then ` · continued 2`, and so on). Edit it before opening (**Tab** moves to the field). One line, up to 200 characters.

The new session's row says **From** and the old name, and the Threads view links them (see [[Sessions]]).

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
- It opens in a **new Claude Switch window**, even if one is already open. Two windows can clash when saving names or settings. Close one when you are done (closing a window ends its tabs). See [[Troubleshooting]].
- If it reports a timeout, look for the new tab **before** running it again.

*Coming: opening it as a tab in the running window.*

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
| `--agent <name>`, `--name <title>` | Only with `--open` |

You must have given consent for the provider in the window first.

*Coming: continuing in the same tab, and automatic handovers in place of auto-compact.*
