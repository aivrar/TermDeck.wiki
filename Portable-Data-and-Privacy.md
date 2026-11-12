# Portable Data and Privacy

TermDeck is portable. It has no installer. Everything it keeps lives in one `data` folder beside `TermDeck.exe`. Copy the whole folder to another drive or a USB stick and it works there with the same tabs, snippets and settings.

## The data folder

| Where | When |
|---|---|
| `data` beside `TermDeck.exe` | Normally. Created on first run. |
| `%APPDATA%\TermDeck` | Only if the folder beside the exe cannot be written to, for example under `C:\Program Files`. |

The folder shown at the bottom of [Settings](Settings#where-termdeck-keeps-its-own-files) is the one in use.

An environment variable, `TERMDECK_DATA_DIR`, can point TermDeck at another folder. The test suite uses it to keep test runs apart from real data. See [Building from Source](Building-from-Source#running-the-tests).

### Files

| File or folder | What it holds |
|---|---|
| `state.json` | Your tabs and their order, the pane layout, panel widths, text size, the 15 most recent folders, the last shell used, startup choices, the switches for every session, and everything on the [Settings](Settings) screen. |
| `snippets.json` | Your snippet library. See [Snippets and Quick Bar](Snippets-and-Quick-Bar). |
| `window.json` | The window's position, size and whether it was maximized. |
| `pastes\` | Images pasted from the clipboard, as `paste-<number>.png`. See [Paste, Drop and Images](Paste-Drop-and-Images). Nothing cleans this folder up. |
| `webview\` | The web engine's own working files for TermDeck's window. Nothing in it needs to be kept. |
| `state.unreadable-<date>-<time>.json`, `snippets.unreadable-<date>-<time>.json` | Copies of a saved file that could not be read. See [below](#files-that-could-not-be-read). |

For each tab, `state.json` stores its name, shell, WSL distro name, folder, the CLI that was open, that conversation's id and the tab's switches. It does **not** store conversations or terminal text. The conversation lives only in the CLI's own files. The contents of a terminal's scrollback exist only in memory and are gone when the tab or the app is closed.

Switches are saved as you typed them, in plain text. Do not put secrets in them.

Saving is crash-safe. A new file is written next to the old one, flushed to disk and only then given the old one's name, so a power cut cannot leave a half-written file.

## What TermDeck reads outside its folder

| What | Why |
|---|---|
| The CLIs' session folders: `%USERPROFILE%\.claude`, `%USERPROFILE%\.codex`, `%USERPROFILE%\.grok` | Status, the Open… list, History and the session id for Resume. **Read-only.** TermDeck never writes to them and keeps no copy. The Open… list reads only the first part of each of the newest 300 files. History reads one file, in pages from its end. |
| The list of processes under each tab | CPU and memory, which CLI is running, what closing would end. Only the processes TermDeck's own tabs started. No administrator rights are needed. |
| The clipboard | Only when you paste. TermDeck also writes to it when you copy a selection. |
| Windows facts at startup | The Windows build, whether PowerShell 7 and Git Bash are installed, and the list of WSL distros (`wsl.exe -l -q`). Each question has a 4-second limit. |
| Folders you open | Whether a folder exists, before opening a session in it. |

TermDeck adds `%USERPROFILE%\.local\bin`, `%USERPROFILE%\.grok\bin` and `%APPDATA%\npm` to the PATH of its own tabs when they exist. This changes only the tabs' environment. It does not change your system or user PATH.

## What TermDeck writes

TermDeck writes its own files only into the data folder. It never writes to the CLIs' folders. The CLIs write to those themselves.

## Network use

TermDeck's own code opens no network connections. There is no account, no sign-in, no analytics and no usage reporting. The window's content-security policy lets the page connect only to the app's own backend and load scripts only from its own files.

The traffic that TermDeck does cause is limited to these:

| What | When | Who talks to the network |
|---|---|---|
| Version lookups for **Claude Code** and **Codex**: `npm view @anthropic-ai/claude-code dist-tags --json` and `npm view @openai/codex version` | At startup (unless updates are set to **Do nothing**), every 6 hours while the app is open, and whenever you open the Updates panel or press **Check again** | `npm`, against the public npm registry. Only the package name is sent. |
| Version lookup for **Grok**: `grok update --check --json` | The same moments | Grok itself. |
| `claude update`, `codex update`, `grok update` | Only when you press **Update**, or when updates are set to **Update automatically** | The CLI's own updater. |
| Web links | Only when you click a link in the terminal | Your default browser opens it. |

The CLIs you run in tabs talk to their own services as they always do. TermDeck sits between you and the terminal only. It does not see or change those connections.

The WebView2 runtime that draws TermDeck's window is a Microsoft component and follows its own Windows settings.

## One copy per data folder

Starting `TermDeck.exe` while it is already open does not open a second window. The open one comes to the front and shows "TermDeck was already open — this is it." Two copies sharing saved tabs would each restore, and with automatic resume each resume, the same sessions, and would overwrite each other's settings.

The rule is **one copy per data folder**:

* The *same* portable folder cannot be opened twice.
* A second portable folder copied to another place is a separate TermDeck with its own tabs. It runs alongside the first.

## Files that could not be read

If `state.json` or `snippets.json` cannot be read, or is not in a form this version understands (damaged, cut off, from another version), TermDeck starts with defaults. **First it copies the file** to `state.unreadable-<date>-<time>.json` (or `snippets.unreadable-…`) beside it, and a message gives the name. Your tabs or snippets only look gone. The copy holds them.

If even the copy cannot be made, for example because another program has the file locked, **nothing is saved for that file for the rest of the run**, and TermDeck says so. The file on disk stays as it is. The next start reads it normally.

To get a kept file back:

1. Close TermDeck.
2. Delete the new `state.json` (or `snippets.json`).
3. Rename the `…unreadable-…` copy to `state.json` (or `snippets.json`).

If it cannot be read the next time either, open it in a text editor to see what is wrong. A file written by a newer version of TermDeck may not be readable by an older one.

## Backup, move and reset

| To | Do this |
|---|---|
| Back up | Close TermDeck and copy the `data` folder. |
| Move to another PC or drive | Copy the whole TermDeck folder, `data` included. The exe is not code-signed, so Windows SmartScreen may warn on the new PC. TermDeck also needs the WebView2 runtime there. |
| Reset everything | Close TermDeck and delete the `data` folder. The next start is a first start. |
| Reset only tabs and settings | Close TermDeck and delete `state.json`. |
| Reset only snippets | Close TermDeck and delete `snippets.json`. The starter library returns. |
| Free disk space | Delete old files in `pastes\`. |
