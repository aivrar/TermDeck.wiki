# Getting Started

## Requirements

| Needed | Notes |
|---|---|
| Windows 10 or 11, 64-bit | |
| WebView2 runtime | Built into Windows 11. Normally already present on Windows 10. If TermDeck does not open, install the "Evergreen" WebView2 runtime from Microsoft. |
| The CLIs you want to use | Claude Code, Codex and Grok Build are **not** included. TermDeck hosts the real CLIs, so install each one separately, the way its vendor describes. |

You do not need administrator rights. Nothing is installed. TermDeck keeps its own files in a `data` folder beside the exe (see [Portable Data and Privacy](Portable-Data-and-Privacy)).

You can use TermDeck with none of the CLIs installed. It then works as a multi-tab terminal for PowerShell, cmd, Git Bash and WSL.

## Download and run

1. Open the [Releases page](https://github.com/aivrar/TermDeck/releases) and download the portable zip.
2. Unzip it anywhere: your desktop, another drive, a USB stick.
3. Run `TermDeck.exe`.

The unzipped folder is about 14 MB:

| File | Purpose |
|---|---|
| `TermDeck.exe` | The app |
| `conpty.dll`, `OpenConsole.exe` | Microsoft's current console layer. Keep them next to `TermDeck.exe`. See [Troubleshooting](Troubleshooting-and-Known-Limits#symbols-draw-as-blanks-or-boxes) |
| `conpty-README.txt`, `conpty-LICENSE.txt` | Where those two files come from, and their licence |
| `LICENSE.txt`, `THIRD-PARTY-NOTICES.md`, `font-LICENSE.txt` | TermDeck's licence and the third-party notices |

A `data` folder appears beside the exe the first time it runs. It holds your tabs, settings and snippets. To move TermDeck, copy the whole folder, `data` included.

TermDeck is not code-signed, so Windows SmartScreen may warn when you start it. Choose **More info**, then **Run anyway**, if you trust the download.

If the folder is in a place TermDeck cannot write to (for example `C:\Program Files`), it keeps its data in `%APPDATA%\TermDeck` instead.

Starting `TermDeck.exe` while it is already open does not open a second window. The open one comes to the front. See [One copy per data folder](Portable-Data-and-Privacy#one-copy-per-data-folder).

## First start

The very first start opens one PowerShell tab in your user folder. The window has three parts:

* **Left panel**: the list of sessions, with **Open…** and **+ New** at the top and **Updates**, **Settings**, the pane buttons **1 2 3** and the zoom control at the bottom.
* **Middle**: the terminal panes, and under them the quick bar.
* **Right panel**: the snippet library, with a few starter snippets. Hide it with the ✕ or the **Library** button.

![TermDeck with three panes and the session list on the left](images/hero.png)

After the first start, TermDeck opens the tabs you left, in their order. If you close every tab, the next start shows an empty window with a **+ New session** button.

Drag the edge of a side panel, or the line between two panes, to resize it. **Reset sizes** (bottom left) puts them all back. The window's size and position are remembered. The position is restored only if that monitor is still connected.

## Making a new session

Press **+ New** or **Ctrl+Shift+T**.

![The New session dialog](images/new-session.png)

| Field | What it does |
|---|---|
| **Folder** | Where the session starts. It begins with the focused tab's folder. **Browse…** opens a folder picker. The box also suggests the last 15 folders you used. In a WSL tab you can type a Windows path or a Linux path such as `~/project`. |
| **Shell** | **PowerShell** is always offered. **PowerShell 7**, **Git Bash** and **WSL** appear only when TermDeck finds them. **cmd** is always offered. |
| **WSL distro** | Shown when the shell is WSL. Pick the distribution to open. |
| **Start** | **Just the shell**, or **claude**, **codex** or **grok**. With a CLI chosen, TermDeck opens the shell and types the CLI's command for you. |
| **Switches for this session** | Shown once a CLI is chosen. Optional switches such as `--dangerously-skip-permissions`. See [Switches](Sessions-History-and-Resume#switches-flags). |
| **Tab name** | Optional. Left empty, the tab is named after its folder. |

Press **Open**. The tab appears in the focused pane.

What the new tab does:

* The shell is PowerShell with UTF-8 forced, so symbols and emoji draw correctly. cmd is set to UTF-8 too.
* `claude`, `codex` and `grok` work in every tab even if their folders are not on your PATH. TermDeck adds `%USERPROFILE%\.local\bin`, `%USERPROFILE%\.grok\bin` and `%APPDATA%\npm` to each tab's PATH when those folders exist.
* The CLI's own first-run questions (sign-in, trusting a folder) appear in the tab. Answer them there as usual.
* TermDeck recognises a CLI by its process, so a CLI you start by typing its command in any tab is tracked the same way.

You can also type `claude`, `codex` or `grok` in a plain shell tab yourself.

Web links printed in a terminal open in your default browser when clicked (http and https only).

## The Open picker

**Open…** (top left, beside **+ New**) or **Ctrl+Shift+O** lists past conversations, newest first. The list is read from each CLI's own session folder. Nothing is copied or changed.

![The Open… picker listing past conversations](images/past-sessions.png)

* Choose **Claude Code**, **Codex** or **Grok** at the top.
* Each row shows what the conversation is about, its folder, when it was last used and its size. The topic is the CLI's own title where it keeps one (Grok does). Otherwise it is the first thing that was said.
* **Search** filters on that text, the folder and the id.
* **Only conversations held in \<folder\>** narrows the list to the focused tab's folder.
* Double-click a row, or select it and press **Open in a new tab**. A tab opens in that conversation's folder and types the resume command.
* A conversation already open in a tab is marked **open in a tab**. Opening it again shows that tab instead of starting it twice.
* **Switches for this session** (below the list) works as in the New session dialog.

The list shows the newest 300 conversations per CLI. It covers CLIs installed on Windows, not inside WSL. A conversation whose folder no longer exists cannot be reopened from here.

More in [Sessions, History and Resume](Sessions-History-and-Resume).

## Where to go next

* [Tabs, Panes and Layout](Tabs-Panes-and-Layout): the left panel, status dots, 1 to 3 panes.
* [Sessions, History and Resume](Sessions-History-and-Resume): what happens when you restart.
* [Snippets and Quick Bar](Snippets-and-Quick-Bar): one-click prompts.
* [Hotkeys](Hotkeys): the keys TermDeck uses.
* [Settings](Settings): font, colours, notifications, startup.
