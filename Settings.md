# Settings

Open with the **⋯** menu → **Settings…**.

Changes apply at once.

**Peek** (the eye at the top right of every page) shows the window without Settings, with your changes applied. Hold it with the mouse, or hold **Space** when what has focus does not use Space (such as the category list). Let go and Settings returns where you were. Clicks and keys do nothing while you peek.

Switching pages fades quickly (instant with Reduce motion). In the category list use **↑ / ↓**; **Tab** enters the page; **Esc** closes. The window remembers the last page while it runs.

## Appearance

| Setting | What it does |
| --- | --- |
| Theme | System, Light or Dark. Windows high contrast wins. |
| Dark palette / Light palette | Chosen from a grid of small preview cards, such as Neutral, Near black, Warm, Paper, Cool or High contrast. Your own themes appear here too. |
| Window backdrop | Off, Mica or Acrylic. Needs Windows 11 22H2 or later. |
| Accent source | Theme, System or Custom accent colour. |
| Window accent | The colour used when Accent source is Custom. |
| Reduce motion | Turns animations off. The Windows setting also counts. |
| Dialog and menu corners | Corner roundness, 0–16 px. |
| Soft shadows | Shadows under dialogs and menus. |
| Theme library | **Customize…** the selected dark or light palette; **Import…** a theme file. |

### Your own themes

**Customize…** opens **Edit theme** with a draft. Built-in palettes are copied, never changed. Give it a **Theme name** and edit the window, terminal and ANSI colours. **Generate shades** rebuilds them from the background and accent. A contrast note flags hard-to-read pairs but does not stop you. **Save and use** applies it. When you edit one of your own themes, **Save as new** keeps the original. **Back** discards unsaved edits. **Export file…** writes the colours to a new file you can share, and **Import…** opens one.

## Terminal

| Setting | What it does |
| --- | --- |
| Terminal colours | Colour preset, shown as preview cards. Automatic follows the theme. |
| Terminal font size | 9–24 px. |
| Cursor | Block, Bar or Underline, unless the program sets its own. |
| Blink | Blinking cursor. |
| Background opacity | 60–100%. Only with an active Mica or Acrylic backdrop. Menus and dialogs do not turn it off. |
| Reopen terminal tabs on startup | Ask, Always or Never. Claude and OpenCode tabs. |
| Terminal background | Used when Terminal colours is Custom. |
| Terminal text | Custom text colour, adjusted if needed to stay readable. |
| Terminal accent | Selection, cursor and active tab mark. |

A colour picker has **Apply** and **Cancel**: Enter or a click outside applies the colour, Esc restores the old one.

## Sessions

| Setting | What it does |
| --- | --- |
| Open CLI sessions in a tab of this window | Off: they open in a separate console window. |
| Classic terminal view for Claude tabs | On by default, for new tabs. Claude Code then uses its classic renderer, so Chat can send, also in a fresh chat. Turn it off only if you want Claude Code's full-screen view, in which Chat cannot send. |
| Chat reading width | Narrow, Medium, Wide or Full, for the Chat conversation. The Markdown panel has its own control. |
| Show sessions archived in the desktop app | Claude Desktop's own archive. Switch's own archive is the **Archived here** chip. Off by default; when on, those sessions are listed dimmed and their details say **Desktop archive: yes**. |
| Show sessions started by tools | Shows sessions made by tools and subagents, not by you. |
| Show hidden | Shows hidden sessions and folders, and the Hidden filter. |
| Background session alerts | Toast and mark, Mark only, or Off. |
| Include topics when suggesting names | Adds topic suggestions, and sends your existing topic labels with the request. |

Claude Switch's own archive is separate: use the **Archived here** chip. See [[Sessions]].

### Search by meaning

| Setting | What it does |
| --- | --- |
| Search and group by meaning | Off by default. Asks before anything is sent. |
| Model | Claude Haiku through the CLI, or an OpenCode model. |
| OpenCode models → List models | Fills the model choices. |
| … summaries kept here → Forget | Removes the saved summaries. |

See [[Sessions]].

## Chat

| Setting | What it does |
| --- | --- |
| Chip 1 – Chip 7 (under **Quick commands**) | Which chips show under the message box, left to right: Model, Effort, Context, Permission mode, Compact, Clear, Command list (/ …) or None. Picking a chip used elsewhere swaps the two. |
| Own command 1 – 3 | A command line, such as `/review --strict`, shown as an extra chip when there is room. |
| Chips and own commands → Restore defaults | Resets the two rows above. |
| Answer menus from the chat | On by default. Off: menus, pickers, plans and permission prompts are answered in the terminal. |

## Claude Code

Claude Code's own settings, saved in the master account and shared with every account that shares settings (see [[Accounts and usage]]).

| Setting | What it does |
| --- | --- |
| Model | Claude Code's default model: its own default, Opus, Sonnet or Haiku (a value saved elsewhere is shown as it is). |
| Effort | The default effort, or the model's own. |
| Permission mode | Claude Code's default, Manual (ask before changes), Accept edits, Plan or Auto. |
| Theme | Claude Code's terminal theme. |
| Chrome by default, Auto-compact, Verbose output | `/config` switches; they apply to new sessions. |

## Usage

| Setting | What it does |
| --- | --- |
| Show usage | Reads each account's login token to ask Anthropic for usage. |
| Warn at 80% and 95% usage | Usage warnings. |

## Handovers

Rows appear in this order.

| Setting | What it does |
| --- | --- |
| Where it continues | **This tab** (default): `/clear`, then the handover as the first message. **A new tab**: a new tab opens as before. |
| Summary written by | The OpenCode model that writes the handover. |
| Default focus text | Used when you give no focus. Edit it; **Reset** restores the built-in text. |
| Focus for coordination | Used for sessions run by agents. Same editing and **Reset**. |
| Focus for non-code work | Used for sessions with no code edits. Same editing and **Reset**. |
| New chat starts as | The agent a new tab starts as (**None (plain Claude)** first). New tabs only; a tab that continues keeps its agent. |
| Hand over automatically | **Off**, **Ask first** or **Automatic**, instead of Claude Code's compaction. Tabs started from now on, same account. |
| When the context reaches | The point for the automatic handover, after the turn ends. |
| OpenCode provider consents → Forget consents | The app asks again before sending to any provider. |

## OpenCode

| Setting | What it does |
| --- | --- |
| Account the bridge's workers use | Only for users of the OpenCode worker bridge: which account its Claude Code workers run on. |
| OpenCode · … → Refresh | Shows the installed version and running sessions, and reads them again. |
| Restart OpenCode… | Restarts the service after a warning. **Running jobs are cut off.** |
| Open Config Studio | Shown only if OpenCode Config Studio is installed. |
| Sync bridge account settings → Sync | Writes the worker setting again, if that failed. |

## Notification area

| Setting | What it does |
| --- | --- |
| Show tray icon | Icon with usage tooltip and a menu. |
| Close to tray | Closing hides the window. Needs the tray icon. Quit from its menu. |

## If Settings cannot be read

A bar says **Settings could not be read**. Usage is off and settings are not saved. **Reset settings** keeps a backup of the old file next to the new one, then starts fresh.

To restore: close the app, keep a copy of the new `config.json`, and rename your `config.broken.….json` backup to `config.json` in `%APPDATA%\claude-switch`. Fix what was wrong with it first.

## Settings that live elsewhere

- Accounts: **⋯** → **Accounts…**
- Folder default account and app: **Change** in a session's details
- Chat or Terminal layout: the switch on the tab strip

*Coming: font choices.*
