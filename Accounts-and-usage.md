# Accounts and usage

## How accounts work

- The **first account** is the Claude Code and Claude Desktop setup you already have.
- Each **extra account** gets its own folders and its own sign-ins.
- Extra accounts **share** with the first one: transcripts and memory, skills, agents, plugins, MCP server files, `CLAUDE.md` and keybindings. So every account sees the same sessions.
- **Claude Code's settings** (`settings.json`, and a few `/config` preferences such as Chrome by default) are kept the same in every account by copying, from 0.1.4. A change made in one account, such as `/model`, reaches the others before the next launch and when the app starts. When several changed, the **master** account's wins. Replaced files are backed up in `%APPDATA%\claude-switch\settings-backups`. Before 0.1.4 `settings.json` was a link, which Claude Code broke whenever it saved the file, so accounts drifted apart.
- Logins and running-session records are never shared.
- MCP servers set at user level are copied once, when an extra account has no `.claude.json` yet.

## How do I add an account?

1. Open the **⋯** menu → **Accounts…**.
2. Click **Add account…** and type a name, for example `Work`.
3. Under the new account, click **Sign in to CLI**. A terminal tab opens. Finish the sign-in there.

The account's line then says **Signed in to the CLI**.

## How do I choose which account is used?

Use the account selector at the top of the window. It sets the account for new launches. The command palette also has **Switch to account …**.

A folder can remember its own account and app. See [[Sessions]].

To open one session as another account, use **Open as…** on it.

**Cost warning:** the prompt cache belongs to an account. If you continue a conversation under another account, the first message re-reads the whole conversation at full price. The app asks you before it does this.

## Rename, remove, relink

In **Accounts…**:

- **Rename** changes the name shown in the app.
- **Remove** takes the account off the list. Its folders and logins stay on disk. The first account cannot be removed.
- **Shared with the first account:** lists what is linked. If something says **Not linked yet**, click **Link now**.
- *"… is this account's own and is left alone."* means that account has its own copy of that file or folder. The app does not overwrite it.
- **Claude Code settings:** each account says whether it is the master, shares, or keeps its own. **Make master** makes its settings win when several accounts changed at once. **Keep own** stops sharing for that account; **Share** starts again. The settings themselves are in **Settings → Claude Code**.

## How do I open Claude Desktop as an account?

1. **Accounts…** → **Open Desktop as this account**.
2. For an extra account, sign in once in that window.

The app only starts a Claude desktop app whose installation it can verify.

### Signing in an extra account in Desktop

**Sign in with your email address**, not with the Google button.

1. In the window Claude Switch opened, choose **Continue with email**. If your account was made with Google, use that same address.
2. The browser link may open the *other* Claude window and show a code there.
3. Paste that code into the window Claude Switch opened.

With the Google button, the browser returns to the first profile, and the extra one stays signed out. The app does not remind you of this, so keep this page in mind.

## Usage

### How do I see my usage?

- The thin bars beside the account selector show the selected account. Hover over them for details. With the account selector focused, **Shift+Enter** opens the same pop-up.
- **Accounts…** shows every account: the plan, each limit, reset times, running sessions, and "This week by app" when Anthropic reports it.

**`—` means Claude did not report a value. It does not mean zero.**

### How fresh are the figures?

Each reading shows its age ("Read 5 min ago"). Opening the window or Accounts reads again if the figures are at least five minutes old.

**Refresh** reads again. After a successful reading it waits 30 seconds. After a failure it waits at least five minutes, or 30 minutes if Anthropic said "too many requests". The button is greyed meanwhile.

### Messages under an account

| Message | Do this |
| --- | --- |
| **Not signed in** | **Sign in to CLI**. If you signed in outside the app, click **Refresh**. |
| **Open a session to refresh** | The saved login expired. Open any session as that account, then Refresh. Claude Switch never renews logins itself. |
| **Could not read usage (…)** | Network or server problem. Try later. |
| **No limits reported** / **No usage reading yet** | Nothing to show yet. |

### Warnings

**Settings → Usage → Warn at 80% and 95% usage** is on by default. If another account has room, the usage pop-up offers **Open this session as …**. That starts a handover with the other account selected (see [[Handover and compact]]). It does not close your current tab, and sends nothing until you confirm.

### Turning usage off

**Settings → Usage → Show usage**. When on, the app reads each account's CLI login token and sends it only to Anthropic, over HTTPS. It stores the figures, not the token. Turn it off to stop both. The usage service is undocumented and may stop working.
