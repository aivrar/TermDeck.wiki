# Troubleshooting and Known Limits

Common problems first, then the limits of this version stated as plain facts.

## Problems and what to do

### TermDeck does not open, or the window is blank

TermDeck needs the WebView2 runtime. It is built into Windows 11 and normally present on Windows 10. If it is missing, install the "Evergreen" WebView2 runtime from Microsoft.

### Windows shows a warning when I start TermDeck.exe

The exe is not code-signed, so Windows SmartScreen may warn, especially on a PC you copied the folder to. Choose **More info**, then **Run anyway**, if you trust where the file came from.

### Starting TermDeck again only shows a message

The message "TermDeck was already open — this is it." means TermDeck was already running from that folder, so the open window came to the front. One copy runs per data folder. A copy of the folder in another place runs separately. See [Portable Data and Privacy](Portable-Data-and-Privacy#one-copy-per-data-folder).

### `claude`, `codex` or `grok` is not found in a tab

The CLIs are not included. Install the one you need. TermDeck adds `%USERPROFILE%\.local\bin`, `%USERPROFILE%\.grok\bin` and `%APPDATA%\npm` to each tab's PATH when those folders exist, so a normal install is found. In a WSL tab the CLI must be installed inside that distro.

### Symbols draw as blanks or boxes

* Check that `conpty.dll` and `OpenConsole.exe` are in the same folder as `TermDeck.exe`. Without them TermDeck falls back to the console layer built into Windows, which on Windows 10 can turn some typed symbols into blanks. See [Building from Source](Building-from-Source#the-bundled-console-layer).
* If you chose your own font in [Settings](Settings), a symbol it lacks is drawn from the built-in Cascadia Mono. Clear the **Font** box to use only the built-in one.
* TermDeck forces UTF-8 in every shell it starts.

### My tabs or snippets are gone

If `state.json` or `snippets.json` could not be read, TermDeck starts with defaults and first keeps a copy named `state.unreadable-<date>-<time>.json` (or `snippets.unreadable-…`) in the data folder. A message at startup names it. Your data is in that copy. Steps to restore it are in [Files that could not be read](Portable-Data-and-Privacy#files-that-could-not-be-read).

If you closed every tab, the next start shows an empty window with a **+ New session** button. That is expected.

### A tab shows idle although a CLI is open

A CLI that is open but has had nothing sent yet has no session file to read, so it shows idle until you send a first message. A Codex tab never shows "needs you", because Codex records no such state.

### There is no Resume bar after a restart

The bar appears only for a tab whose CLI was **still running** when TermDeck closed. If you quit the CLI yourself first, the tab comes back as a plain shell. A tab on which you pressed **Dismiss** also stays a plain shell.

### Resume did not type the command

TermDeck did not type it, and a message says why:

* Something is running at that tab's prompt. Press **Resume** again when it is back at its prompt.
* The CLI is being updated. Press **Resume** when the update has finished.
* The command could not be confirmed as typed, after four tries. The last attempt stays at the prompt without Enter, and the Resume bar returns.

See [Sessions, History and Resume](Sessions-History-and-Resume#how-resume-types-the-command-safely).

### A conversation cannot be reopened from Open…

The list is read from the CLIs' own folders. A row cannot be reopened if the folder it was held in no longer exists, or if the folder could not be read from the session file. The message says which.

### History says nothing is saved

The tab has a conversation of its own, but its session file has nothing in it yet or has been deleted. History never shows a different conversation in its place. See [Sessions, History and Resume](Sessions-History-and-Resume#history-view).

### Updates says "latest version unknown" or "could not be updated"

* **latest version unknown**: for Claude Code and Codex the latest version comes from the public npm registry. If npm is missing or you are offline, it cannot be looked up. **Update anyway** still works.
* **Codex is running outside TermDeck**: Codex cannot be replaced while it is running anywhere. Close it in the other window first.
* **could not be updated**: open **Updates** and read what the updater printed. You can run the same command (`claude update`, `codex update` or `grok update`) in a tab.

See [Updating the CLIs](Updating-the-CLIs).

### PowerShell 7, Git Bash or WSL is not offered for a new session

* **PowerShell 7** appears only when `pwsh.exe` can be found.
* **Git Bash** appears only when it is installed at `C:\Program Files\Git\bin\bash.exe` or `C:\Program Files (x86)\Git\bin\bash.exe`.
* **WSL** appears only when TermDeck got a list of distributions at start. If `wsl.exe` did not answer within 4 seconds, WSL is not offered until you restart TermDeck. WSL tabs saved earlier still reopen.

### A program I started from a tab closed with the tab

Closing a tab or the app ends everything the tab started, including a window program such as `notepad`, a freshly started VS Code, or a browser a CLI opened for sign-in. The close question names it first. See [Usage and Emergency Stop](Usage-and-Emergency-Stop#closing-a-tab-and-closing-the-app).

### Claude Code lost its full-screen mode

Claude Code counts being force-killed in full-screen mode as a crash, and switches its full-screen mode off after two. TermDeck's **Kill everything** and its update sequence let Claude Code quit first, to avoid this. **End** on the Claude Code process itself is a plain force-kill. Use **Kill everything** instead. To get full-screen back, change it in Claude Code's own settings.

### A tab uses a lot of memory

Lower **History kept per tab** in [Settings](Settings). Each tab keeps that many lines of scrollback in memory. If a program in the tab is the cause, end it from the process list, or use **Kill everything**. **Low priority** helps with processor load only.

### Codex quits by itself, or ignores a snippet's Enter

On a slow connection Codex can quit by itself with `account/read failed during TUI bootstrap … workspace routing discovery timed out`, and it can ignore the Enter of an "Insert and press Enter" snippet while it is still signing in, leaving the text in its input box. Neither comes from TermDeck. Press Enter, or start `codex` again.

## Known limits

### Status and notifications

* A CLI with nothing sent yet shows idle.
* **Needs you** is available for Claude Code and Grok, not for Codex.
* **Background job** is recognised for Claude Code only. For Codex and Grok, an idle session that left a command running closes without a question.
* Notifications are the taskbar flash and a sound. There are no Windows pop-up (toast) notifications.
* For tabs inside WSL, the CLIs' files are out of reach, so status follows screen activity.

### Sessions, resume and history

* Two fresh Codex sessions, each started with a prompt on the command line (`codex "do this"`) within a couple of seconds of each other in the same folder, can be attributed the wrong way round. Sessions started by Resume, Resume all or Open… cannot, because their id is on the command line.
* A Codex started with its own folder switch (`codex -C other\folder`) gets no status and no Resume id in its tab.
* Open… lists Windows-side conversations only, the newest 300 per CLI.
* In a WSL tab, Resume continues "the latest conversation in this folder". There is no id to resume by.
* Resume's "is this tab busy?" check is exact in PowerShell, cmd, Git Bash and WSL bash. In another shell inside WSL (zsh, fish), or in a bash whose start-up file sets its own `PROMPT_COMMAND`, it goes by whether output is flowing, and the tab does not follow `cd`.
* Git Bash folders with no Windows form (`/tmp`, `/usr/…`) are not remembered. The tab comes back in the last ordinary folder it was in.
* Closing the app ends running work. Conversations resume. A task that was in the middle of running does not continue.
* If Claude Code runs in its scrolling (non-full-screen) mode, resizing the window can leave duplicated lines in the scrollback. In full-screen mode this does not happen. The History view is the dependable way to re-read a conversation.

### Closing and stopping

* Kill on a CLI tab takes up to about 2 seconds longer than on a plain shell, because the CLI is given the chance to quit normally. What the CLI started is ended at once.
* Closing cannot reach inside WSL. A Linux program started with `nohup` or `&` inside a WSL tab can outlive the tab. Usage in a WSL tab shows only the WSL launcher. What Linux uses is shown as the **WSL VM** beside the PC totals, because the VM is shared by all distros and cannot be split between tabs. TermDeck never ends the WSL VM.
* A program started through WMI or the Task Scheduler is started by Windows, not by the tab, so it is not counted in the tab or ended with it.
* If TermDeck itself crashes or is ended from Task Manager, its crash guard (the second, hidden `TermDeck.exe`) ends its tabs' programs at once, with no grace period. Conversations resume as usual. If the guard itself is ended first ("End process tree" on TermDeck), that protection is gone.
* Closing, Kill or an update on a Claude Code that started only seconds ago waits until it is about 12 seconds old (at most 20 seconds), so Claude does not count it as a failed start. See [Usage and Emergency Stop](Usage-and-Emergency-Stop#how-it-ends-things).
* If a disk stops answering (a sleeping network drive, a failing disk), the CLIs' status shows what was last read until the disk is back. Usage, the process list and Kill keep working.
* **Low priority** helps with processor load only.

### Shells and quoting

* cmd expands `%NAME%` even inside quotes, so a path or switch value holding one is changed by cmd. Nothing typed at a prompt can prevent it.
* Git Bash rewrites a switch value that looks like a Unix path (`/c/x`, `--dir=/tmp`) into a Windows path before a Windows program gets it.
* Windows PowerShell 5.1 drops an empty switch value (`''`). PowerShell 7 before 7.3 handles quotes inside a value differently from what TermDeck assumes.

### Display and input

* **Ctrl+Space** does not reach programs. The Windows console layer drops it.
* Grok shows a pasted image as a file path, not as an image chip.
* Colours apply to the terminal area only. The side panels stay dark. Font, colours and history length are the same for every tab.
* Up to 3 panes, of equal size.

### Updates

* Updates cover the Windows installs only. A CLI installed inside WSL is separate. Update it from its own tab.
* Closing sessions for an update interrupts work in progress in them. It asks first.

### Files

* Pasted images pile up in `data\pastes\`. Nothing cleans them up.
* One copy runs per data folder. The same portable folder cannot be opened twice.
* TermDeck finds the CLIs' sessions in the default folders under `%USERPROFILE%`, or where `CLAUDE_CONFIG_DIR` or `CODEX_HOME` points. A folder set any other way is not found.

### Platform

TermDeck 0.1.0 and 0.1.1 have been run on Windows 10 only. Windows 11 and a PC without the CLIs installed have not been tried. If something differs for you, please report it.

## Not in this version

These are not available, so there is nothing to look for:

* Searching inside a terminal's scrollback. For a CLI conversation, use **History** and its filter.
* Keeping sessions running after the window closes or TermDeck crashes.
* Named sets of tabs (workspaces), tab colours and grouping.
* Per-tab font or colours, changeable hotkeys, and adjustable pane widths.
* Sending one snippet to several sessions, and snippet placeholders.
* Cleaning up old pasted images, and a hard cap on a tab's CPU or memory.
* Previewing a conversation before opening it from the Open… list.

## Reporting a problem

Open an issue at [github.com/aivrar/TermDeck/issues](https://github.com/aivrar/TermDeck/issues). Please include the TermDeck version, your Windows version, which CLI and shell were involved, and the steps that lead to the problem.
