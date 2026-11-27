# Terminal tabs

By default a CLI session opens in a tab of the Claude Switch window. The tab runs the real Claude Code. The dot on the tab shows the account colour.

To use separate console windows instead: **Settings → Sessions**, turn off **Open CLI sessions in a tab of this window**.

## Tabs

| To… | Do this |
| --- | --- |
| Go to the next / previous tab | **Ctrl+Tab** / **Ctrl+Shift+Tab** |
| Jump to a tab by number | **Ctrl+1–9** from the Sessions tab (Ctrl+1 is Sessions). Inside a terminal, press **Ctrl+Shift+K** first. |
| Reorder | Drag a tab past the middle of its neighbour |
| Close | **Ctrl+Shift+W**, middle-click, or the close button |
| Open a plain shell in the selected session's folder | **Ctrl+Shift+T** |
| Rename, close others, open a copy as an account, make a handover | Right-click the tab |

- Closing a tab whose program is still running asks first. Closing it **ends** the program.
- When a program ends, the tab stays and shows **(ended)**. Press **Enter** to close it.
- **Renaming a tab that runs a Claude session renames the session** (list, search, restored tabs). At an idle prompt, Claude Code's own name follows with `/rename`. A plain terminal tab keeps a label-only rename, lost on restart.

## OpenCode tabs

Command palette → **New OpenCode tab…**, then choose a folder. It runs your normal OpenCode, with your own configuration and plugins. It needs a native `opencode.exe`. The tab is labelled **OpenCode ·** and the folder.

An OpenCode tab is a terminal only. It has no account colour, Chat or Session view, is not listed in Sessions, and has no handover of its own. You can continue a Claude session in one from a handover (**In OpenCode**, see [[Handover and compact]]).

When tabs are reopened, an OpenCode tab starts with `--continue`, which opens OpenCode's **last** session in that folder. That may not be the one the tab showed. Only one tab per folder does this; other tabs of the same folder start fresh.

## Classic terminal view

New Claude tabs start Claude Code with its classic renderer (**Settings → Sessions → Classic terminal view for Claude tabs**, on by default). Chat needs it to send. Handover tabs get it too. Tabs already open keep what they had. If a tab shows Claude Code's full-screen view, type `/tui default` there, or turn the setting on and open a new tab.

## Keys

Keys go to the program in the terminal. The window keeps only a few for itself (see [[Keyboard shortcuts]]). So **Ctrl+K** and **Ctrl+digits** reach Claude Code; use **Ctrl+Shift+K** for the command palette.

Some keys cannot be typed: **Insert** and **Shift+Insert**. Input-method composition (IME) does not work.

## Copy, paste, select

The mouse works as in Windows Terminal, with an arrow pointer.

- **Select:** drag. Double-click selects a word, triple-click a line, **Alt+drag** a block.
- **Right-click** copies the selection and clears it. With nothing selected, it pastes. In the Chat view's terminal drawer, it pastes into the terminal, not the message box.
- If the program is using the mouse (such as Claude Code's full-screen view), hold **Shift** while you drag or right-click. **Shift+right-click** copies the lines joined as one; use **Ctrl+C** to keep the line breaks.
- **Copy:** **Ctrl+Shift+C**, or **Ctrl+C** while text is selected. Releasing the mouse does not copy.
- **Ctrl+C** with nothing selected goes to the program (interrupt).
- **Paste:** **Ctrl+V** or **Ctrl+Shift+V**.
- **New line in Claude Code:** **Shift+Enter** in a Claude tab starts a new line without sending. Shells and other programs get a normal Enter.
- **Paste a picture:** with a picture and no text on the clipboard, paste sends Claude Code's own picture key (Alt+V).
- **Attach a picture or file:** drop it on the window. In the Terminal layout with Session view open, you can also use **Attach picture…**. The app types the path. It does not press Enter.

If you see **Paste not sent**, the program cannot take several lines safely. Use the Chat composer ([[Chat view]]).

## Scrolling

- Mouse wheel, or **Shift+Page Up / Page Down**.
- Each terminal keeps 10,000 lines.
- In a full-screen program the wheel is sent to the program. **Shift+wheel** keeps it for the app.

## Chat, Terminal, and the side view

For Claude sessions, pick **Chat** or **Terminal** at the right of the tab strip. It is the same running Claude Code either way. See [[Chat view]].

In the **Terminal** layout you can show a read-only **Session view** beside it: **Ctrl+Shift+E**. It has the pages Conversation, Tasks, Agents, Shells, Files and Outputs. It opens by itself in wide windows until you choose otherwise.

## Background shells

When Claude starts a background command, you can follow it without scrolling the terminal:

1. Click the **N shells running** chip, or a **background** badge on a tool row. Or open the **Shells** page in the Details panel or Session view.
2. Expand a running shell to see its last eight lines.
3. **Following** freezes or resumes the tail. **Full output** shows a text snapshot (the first 1 MiB).
4. **Stop…** asks, then helps you reach Claude Code's own shell manager.

**Claude Switch never stops a shell itself.** You choose the shell in the manager. If the app says **Open the shell manager manually**: click into the terminal at an empty prompt, press **↓** on "↓ to manage", and choose the shell there.

A shell with no reported result is not proof that it stopped.

To stop a background **agent**, or to send a running command to the background, see Background work in [[Chat view]].

## When a background tab needs you

A Claude tab you are not looking at gets a **Waiting** mark. Choose in **Settings → Sessions → Background session alerts**:

- **Toast and mark:** with the tray icon on, a Windows notice you can click. Without it, the taskbar flashes.
- **Mark only**
- **Off**

Detection reads the transcript, the terminal bell and English permission prompts. It can miss some.

## Tray icon

**Settings → Notification area → Show tray icon**. The tooltip shows usage. The menu opens running sessions, starts a new session, restores the window, or quits. With **Close to tray**, closing the window hides it; use **Quit** in that menu to exit.

## Reopen tabs next time

**Settings → Terminal → Reopen terminal tabs on startup**: **Ask** (default), **Always**, **Never**.

- Claude sessions and running OpenCode tabs are reopened (see OpenCode tabs above). Shell tabs and screen text are not saved.
- With two Claude Switch windows open, the second one does not save its tabs when it closes while the first still runs. A second window that closes last, after the first has gone, saves its own tabs (when it has any) so they come back next time.
- The usual warnings and refusals still apply. Sessions that cannot be opened are listed.

The window also remembers its normal size and position, even when you quit maximized. If the saved place is no longer on any screen, it opens centred on the main one.
