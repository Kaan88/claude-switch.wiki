# Installing and updating

## What you need

- Windows.
- The **Claude Code CLI** as a native `claude.exe` on your `PATH`. An install that only has `claude.cmd` or `claude.bat` is not supported.
- Optional: the **Claude desktop app**, if you want to open sessions there.
- Optional: **OpenCode**, if you want handovers ([[Handover and compact]]) or OpenCode tabs ([[Terminal tabs]]).

Check the CLI in a terminal:

```powershell
where.exe claude
```

At least one line should end in `claude.exe`.

## Install

1. Download the installer (`claude-switch-setup.exe`) from the [Releases page](https://github.com/Kaan88/claude-switch/releases).
2. Run it. It installs for your Windows user only and needs no administrator rights.
3. Choose the options:
   - **Add Claude Switch to PATH** (on by default). Needed to type `claude-switch` in a terminal. Restart your terminal and Claude Code afterwards.
   - **Create a desktop shortcut** (off by default).

The app installs to `%LOCALAPPDATA%\Programs\Claude Switch`.

A standalone `claude-switch.exe` is also published. If you use it, put it on your `PATH` yourself.

## Update

1. Quit Claude Switch. This ends the programs in its terminal tabs, so finish or note what is running. If you use **Close to tray**, choose Quit from the tray icon's menu.
2. Download the newer installer and run it.
3. Start the app again.

The version is under the **⋯** menu → **About**.

**If you use the plugin:** `/switch-compact` from 0.1.2 needs Claude Switch 0.1.2 or later. Install the app update, and check that the `claude-switch` on your `PATH` (`where.exe claude-switch`) is the new one. A standalone or self-built copy has to be replaced by hand. Update your copy of the repository too, so the plugin matches.

## Uninstall

Uninstall from Windows' list of installed apps. This removes the app and the `PATH` entry Setup added. It keeps your settings and all Claude profiles.

## Where your things are

| What | Where |
| --- | --- |
| Settings, names, pins, saved handovers, usage figures | `%APPDATA%\claude-switch` |
| First account | `~\.claude` (your existing Claude Code profile) |
| Extra accounts | `~\.claude-accounts\<account>` |

`~` means your user folder.

## Install the Claude Code plugin (optional)

The plugin adds a command that makes a handover from inside Claude Code.

1. Get a copy of the repository in a folder named `claude-switch`. Keep it there.
2. From its **parent** folder, run:

```powershell
claude plugin marketplace add ./claude-switch
claude plugin install switch-handover@kaan88-claude-switch
claude plugin list
```

This installs into the current Claude Code profile. To try it for one session without installing:

```powershell
claude --plugin-dir "<path-to-claude-switch>\plugin"
```

How to use it: [[Handover and compact]].

## Build from source

You need stable Rust with the MSVC toolchain (`x86_64-pc-windows-msvc`), Visual Studio Build Tools with **Desktop development with C++**, and a Windows SDK that includes `rc.exe`.

```powershell
cargo build --release --locked -p claude-switch
```

The program is `target\release\claude-switch.exe`.
