# TermDeck

TermDeck is a portable Windows app that runs many terminals in one window. It is built for the **Claude Code**, **Codex** and **Grok Build** command-line tools, and it also hosts PowerShell, cmd, Git Bash and WSL shells.

Each CLI runs unchanged in a real terminal, so it looks and behaves as it does anywhere else. TermDeck adds what a pile of separate windows lacks: a tab list that shows which session is working or waiting for you, side-by-side panes, one-click resume after a restart, a snippet library, and a way to see and stop what a tab is using.

![TermDeck with three panes: Claude Code, Codex and Grok working, and the session list on the left](images/hero.png)

Version 0.1.0 · Windows 10 and 11, 64-bit · MIT licence · No installer: unzip and run.

## Download

Get the portable zip from the [Releases page](https://github.com/aivrar/TermDeck/releases), unzip it anywhere and run `TermDeck.exe`. See [Getting Started](Getting-Started) for requirements and the first start.

TermDeck hosts the real CLIs. It does not include them. Install Claude Code, Codex and Grok Build separately.

## What it does

| Feature | Where to read about it |
|---|---|
| Many sessions in one window, a tab list with live status, 1 to 3 panes, side by side or stacked | [Tabs, Panes and Layout](Tabs-Panes-and-Layout) |
| Each tab shows working, needs you, finished or idle, read from the CLIs' own session files | [Tabs, Panes and Layout](Tabs-Panes-and-Layout#tab-status) |
| After a restart every tab is back in its folder, with a Resume button, or Resume all, or automatic resume | [Sessions, History and Resume](Sessions-History-and-Resume) |
| Each session keeps its own switches, such as `--dangerously-skip-permissions`, and you can edit them | [Sessions, History and Resume](Sessions-History-and-Resume#switches-flags) |
| Open a past conversation from a list read from the CLIs' session folders | [Getting Started](Getting-Started#the-open-picker) |
| Read a whole conversation from the CLI's session file, even a very large one | [Sessions, History and Resume](Sessions-History-and-Resume#history-view) |
| A snippet library and a quick bar of one-click prompts and commands | [Snippets and Quick Bar](Snippets-and-Quick-Bar) |
| Paste text, files and clipboard images; drop files on a pane | [Paste, Drop and Images](Paste-Drop-and-Images) |
| Hotkeys that never take keys away from the CLIs | [Hotkeys](Hotkeys) |
| CPU and memory per tab and per process, an emergency stop, and a question before anything running is closed | [Usage and Emergency Stop](Usage-and-Emergency-Stop) |
| Update Claude Code, Codex and Grok from one panel, with open sessions handled for you | [Updating the CLIs](Updating-the-CLIs) |
| Font, colours, history length, notifications, startup behaviour | [Settings](Settings) |
| One folder holds everything; nothing is installed; nothing leaves the PC except version lookups | [Portable Data and Privacy](Portable-Data-and-Privacy) |

## More

* [Building from Source](Building-from-Source): build the app, run the tests.
* [Troubleshooting and Known Limits](Troubleshooting-and-Known-Limits): common problems and what the app does not do.
* [Hotkeys](Hotkeys): the full list of keys.

## Licence

MIT. See the repository for the licence text.
