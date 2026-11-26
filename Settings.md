# Settings

Open with the **⋯** menu → **Settings…**.

Changes apply at once. Switching pages fades quickly (instant with Reduce motion). In the category list use **↑ / ↓**; **Tab** enters the page; **Esc** closes. The window remembers the last page while it runs.

## Appearance

| Setting | What it does |
| --- | --- |
| Theme | System, Light or Dark. Windows high contrast wins. Dark and light palettes (such as Neutral, Near black, Warm, Paper, Cool, High contrast) are chosen from swatches. |
| Window backdrop | Off, Mica or Acrylic. Needs Windows 11 22H2 or later. |
| Accent source | Theme, System or Custom accent colour. |
| Window accent | The colour used when Accent source is Custom. |
| Reduce motion | Turns animations off. The Windows setting also counts. |
| Dialog and menu corners | Corner roundness, 0–16 px. |
| Soft shadows | Shadows under dialogs and menus. |

## Terminal

| Setting | What it does |
| --- | --- |
| Terminal colours | Colour preset. Automatic follows the theme. |
| Terminal font size | 9–24 px. |
| Cursor | Block, Bar or Underline, unless the program sets its own. |
| Blink | Blinking cursor. |
| Background opacity | 60–100%. Only with an active Mica or Acrylic backdrop. |
| Reopen terminal tabs on startup | Ask, Always or Never. Claude tabs only. |
| Terminal background | Used when Terminal colours is Custom. |
| Terminal text | Custom text colour, adjusted if needed to stay readable. |
| Terminal accent | Selection, cursor and active tab mark. |

A colour picker has **Apply** and **Cancel**: Enter or a click outside applies the colour, Esc restores the old one.

## Sessions

| Setting | What it does |
| --- | --- |
| Open CLI sessions in a tab of this window | Off: they open in a separate console window. |
| Classic terminal view for Claude tabs | On by default, for new tabs. Claude Code then uses its classic renderer, so Chat can send, also in a fresh chat. Turn it off only if you want Claude Code's full-screen view, in which Chat cannot send. |
| Show sessions archived in the desktop app | Claude Desktop's own archive. Switch's own archive is the **Archived here** chip. Off by default; when on, those sessions are listed dimmed and their details say **Desktop archive: yes**. |
| Show sessions started by tools | Shows sessions made by tools and subagents, not by you. |
| Show hidden | Shows hidden sessions and folders, and the Hidden filter. |
| Background session alerts | Toast and mark, Mark only, or Off. |
| Include topics when suggesting names | Adds topic suggestions, and sends your existing topic labels with the request. |

Claude Switch's own archive is separate: use the **Archived here** chip. See [[Sessions]].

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
