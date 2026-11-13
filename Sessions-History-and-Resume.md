# Sessions, History and Resume

The CLIs keep their conversations in their own folders. TermDeck keeps **no copy** of any conversation. It reads those folders, read-only, to show status, to list past conversations, to show History and to resume. It never writes to them.

## Where the information comes from

| CLI | What TermDeck reads |
|---|---|
| Claude Code | `%USERPROFILE%\.claude\sessions\<pid>.json` for the live state. Conversations are in `%USERPROFILE%\.claude\projects\<folder>\<id>.jsonl`. |
| Codex | The rollout files in `%USERPROFILE%\.codex\sessions\YYYY\MM\DD\rollout-…-<id>.jsonl`. |
| Grok | `%USERPROFILE%\.grok\sessions\<folder>\<id>\` (including `events.jsonl` and `chat_history.jsonl`) and `%USERPROFILE%\.grok\active_sessions.json`, Grok's own list of running sessions. |

TermDeck looks in these default folders under your user profile. If Claude Code or Codex is set to keep its files elsewhere with its own variable (`CLAUDE_CONFIG_DIR` or `CODEX_HOME`, set for your user before TermDeck starts), TermDeck looks there instead. A folder set any other way is not found.

Session files are looked at every 4 seconds, and every second for 15 seconds after you press Enter in a CLI tab. A file is read again only when its size or time changes, so a large folder of old sessions does not slow the app down.

CLIs installed **inside WSL** keep their files where Windows cannot see them. For those tabs, status follows screen activity, History and the Open… list cannot see their conversations, and Resume uses "continue the latest conversation in this folder".

### Same-folder sessions: which conversation belongs to which tab

Two or more tabs can run the same CLI in the same folder. Each tab keeps its own conversation: its status, History and Resume id never swap.

* **Claude Code** names its session per process, so there is nothing to match.
* **Grok** keeps a list of its running sessions with the process id of each. A Grok tab is on the session Grok lists for its own process, including a session opened or started anew inside Grok.
* **Codex** has no such list. A session id on the command line settles it, which is true for everything Resume, Resume all and Open… start. A new session goes to the tab where Enter was last pressed before the session file appeared. A tab keeps its session until a later one is attributed to it. A session in the same folder that no tab caused (a Codex in another window) is left alone.

Limits: two fresh Codex sessions started with a prompt on the command line (`codex "do this"`) within a couple of seconds of each other in the same folder can be attributed the wrong way round. A Codex started with its own folder switch (`codex -C other\folder`) is looked for under the tab's folder, so that tab gets no status and no Resume id. If a tab ever shows another conversation's status, restart the CLI in that tab to put it right.

## Scrolling

* The mouse wheel scrolls back.
* All three CLIs draw full-screen and do their own scrolling. TermDeck passes the wheel through to them.
* Plain shells use TermDeck's scrollback: 10,000 lines per tab unless you change it in [Settings](Settings), oldest lines dropped first.
* A **↓ Latest** button appears when a plain shell is scrolled up.

To re-read a long CLI session, use the History view. It is the dependable way, whatever mode the CLI is in.

## History view

![The History view reading a conversation from the CLI's session file](images/history.png)

Press the **History** button on a pane header (it shows when the tab has a CLI), or **Ctrl+Shift+H**. The view shows the conversation read from the CLI's session file, in place of the terminal. Press **Back to terminal** to return.

| Control | Does |
|---|---|
| **Filter…** | Hides messages that do not contain the text. |
| **Refresh** | Reads the session file again and goes to the newest messages. |
| **Load earlier** | Adds the previous page above. It says how many MB of older history are not loaded yet. |
| **Back to terminal** | Closes the view. |

Messages are labelled **You** and the CLI's name. Tool calls and their results are short grey lines. Click one to expand it. Long tool output is shortened.

How big sessions are handled:

* Only the last ~3 MB of the file is loaded at first. **Load earlier** pages back from there. A session of 1 GB costs no more than a small one.
* At most **6 pages** stay on screen. Read further back and the newest pages are let go again. A line at the bottom says so, and **Back to the newest** returns.
* A single record too big for a page, such as a pasted image or a huge tool result, is not shown. A line says so and gives its size.

History shows **this tab's conversation, or nothing**:

* A tab that has a conversation of its own is looked up by that conversation's id. If no file with that id exists, because nothing has been said yet or the file was deleted, the view says so and names the id. It does not show a different conversation from the same folder.
* A tab whose conversation has not been identified yet (usually a CLI that was only just started, before anything was said) shows nothing and says so. It does not guess with the newest conversation of the folder, which could be another tab's. Past conversations of the folder are listed under **Open…**.

## After a restart

Tabs come back in their folders with their shells running, in the same order, with the same names and the same pane arrangement.

"Their folder" is the folder the tab was last in. PowerShell and cmd report every `cd`. Git Bash and WSL do too, by asking bash to report its folder before each prompt. If your bash start-up file sets its own `PROMPT_COMMAND`, or the WSL shell is not bash, the tab comes back in the folder it started in. A Git Bash folder with no Windows form (`/tmp`, `/usr/…`) is not remembered. The tab then comes back in the last ordinary folder it was in.

A tab that had a CLI **open** shows a **Resume bar** under its pane header:

![A tab after a restart with the Resume bar showing the exact command](images/resume.png)

> This tab was running claude. Resume the conversation with: `claude --resume 0f3c…`

The bar shows the exact command, with the tab's switches. The commands are:

| CLI | Resume command |
|---|---|
| Claude Code | `claude --resume <id>` |
| Codex | `codex resume <id>` |
| Grok | `grok --resume <id>` |

Buttons on the bar:

| Button | Does |
|---|---|
| **Resume** | Types the command into the tab and runs it. |
| **Flags…** | Edit the switches for this tab. See [Switches](#switches-flags). |
| **Dismiss** | Keeps the tab as a plain shell. The session and its switches are forgotten by this tab. |

Cases that differ:

* A CLI that was open with nothing sent yet has no saved conversation. The bar then says "had claude open with nothing sent yet" and offers a fresh start of the CLI. Claude Code leaves a small session file even when nothing was said, but a conversation counts as resumable only when its file holds a message.
* If you quit the CLI yourself before closing TermDeck, nothing is offered. The tab comes back as a plain shell.
* In a WSL tab, Resume uses "continue the latest conversation": `claude --continue`, `codex resume --last` or `grok --continue`.

### Three ways to bring sessions back

1. **One at a time.** Press **Resume** on a tab's bar.
2. **All, one click.** With two or more waiting, **Resume all N sessions** appears above the tab list. The sessions start one after another, 0.7 seconds apart, each with its own command. Tabs that are not shown in a pane are resumed too.
3. **All, automatically at startup.** In [Settings](Settings) (or the Updates panel), under **When TermDeck starts**, set **Sessions that were open** to **Resume all of them automatically**. It is off by default.

### Automatic resume and updates

Automatic resume always waits for the startup update step, so it can never block an update.

| Updates set to | What automatic resume does |
|---|---|
| Update automatically | Updates are installed first. Then every session resumes. |
| Check, and tell me | Sessions of a CLI with an update waiting are **held back**. They still show Resume, and a message says why. All others resume. Update from the Updates panel and the held sessions resume by themselves. |
| Do nothing | Every session resumes straight away. |

"Update automatically" together with automatic resume is the fully hands-off setting. See [Updating the CLIs](Updating-the-CLIs).

### How Resume types the command safely

* Resume types the command, checks that the shell has echoed it back whole, and only then presses Enter. A damaged line is cleared and typed again.
* If the echo cannot be confirmed after four tries, **Enter is not pressed**. The last attempt stays at the prompt, a message says so, and the Resume bar comes back.
* Resume **never types into a busy tab**. A tab where a command is running at the prompt is left alone, by Resume, Resume all and automatic resume alike, and a message names the tab. The check is made again at the moment typing begins and before each retry.
* **Automatic** resume also skips a tab you have already typed in since it opened. Pressing Resume yourself still clears the line first.
* While a CLI is being updated it is not started. Resume then waits. See [Updating the CLIs](Updating-the-CLIs).

PowerShell, cmd, Git Bash and WSL bash report their prompts to TermDeck, so "busy" is exact there. A half-typed multi-line command (the `>>` prompt) counts as busy. Other cases are in [Troubleshooting and Known Limits](Troubleshooting-and-Known-Limits#sessions-resume-and-history).

**Limit.** Closing the app ends running work. Conversations resume. A task that was in the middle of running does not continue by itself.

## Switches (flags)

Each session keeps its **own switches**. Start a session by typing

```
claude --resume 0f3c… --dangerously-skip-permissions
```

and after a restart it comes back as `claude --resume 0f3c… --dangerously-skip-permissions`. While a CLI runs, TermDeck reads the command line it was started with and keeps the switches for that tab. You do not need the full path to the program, because `claude`, `codex` and `grok` are on the PATH of every tab.

Each CLI has its own resume form and its own switches:

| CLI | Resume | Switches that are carried over, among others |
|---|---|---|
| Claude Code | `claude --resume <id> …` | `--dangerously-skip-permissions`, `--permission-mode <mode>`, `--model …`, `--verbose` |
| Codex | `codex resume <id> …` | `--dangerously-bypass-approvals-and-sandbox`, `-s <sandbox>`, `-a <approval>` |
| Grok | `grok --resume <id> …` | `--always-approve`, `--permission-mode <mode>` |

What is carried over is deliberately cautious, because **a restart must never send a prompt again**:

* **Kept:** plain switches (`--verbose`), `--name=value`, and the value-taking switches in the table.
* **Dropped:** anything that picks a conversation (`--resume`, `--continue`, `--last`), print-and-exit (`-p`), and **any unknown switch followed by a separate word**. TermDeck cannot tell a value from a prompt, so both go.

The Resume bar always shows the exact command before you click.

### Editing switches

![Editing a session's switches](images/flags.png)

Open the **CLI flags** dialog from **Flags…** on the Resume bar, or right-click a tab and choose **CLI flags…**.

| Field | Meaning |
|---|---|
| **This tab (Claude Code)** | The switches of this one tab. Filled in from how the CLI in the tab was started. Change it and TermDeck stops reading it from the process. |
| **This tab will be started with** | The exact command as it will be typed. |
| **Every Claude Code session started or resumed here**, **Every Codex session**, **Every Grok session** | Switches added to every session of that CLI that TermDeck starts or resumes. Put `--dangerously-skip-permissions` here once if you always want it. |

The same standing switches are in [Settings](Settings), under **Switches added to every session the app starts or resumes**.

Rules:

* Switches you type for a tab are kept as typed. They belong to the CLI they were typed for. If you start a different CLI in that tab, they are let go, and that CLI's own switches are read from how it was started.
* Standing switches apply to sessions TermDeck starts: New session, Open…, Resume and Resume all. A CLI you start by typing its command is left exactly as you typed it, and its switches are then remembered for that tab.
* Standing switches and a tab's own are joined **whole**: a switch together with its value. Only an exact repeat is left out. `-c a=1 -c b=2` stays exactly that.
* In the New session dialog and the Open… picker, the part called **Switches for this session** has a box, one button that adds the "work without asking permission" switch of the chosen CLI (`--dangerously-skip-permissions` for Claude Code, `--dangerously-bypass-approvals-and-sandbox` for Codex, `--always-approve` for Grok), and a line **It will be started with** that shows the exact command. Tick **Use these for every … session from now on** to make them that CLI's standing switches instead of this one tab's.
* Switches are saved in plain text in `state.json`. Do not put secrets in them.

### Quoting

Switches are remembered as plain values and written out, each time, by the rules of the shell the tab runs. Whatever a switch value holds, the CLI receives exactly that value, and the shell runs none of it.

| Shell | A value that needs it is written as |
|---|---|
| PowerShell | `'single quotes'` (a `'` doubled) |
| cmd | `"double quotes"`, with `\"` for a quote |
| Git Bash, WSL | `'single quotes'` (`'\''` for one) |

In the Flags box, write values that contain blanks in `"double"` or `'single'` quotes, as you would anywhere. Shell syntax in a switch is **not** carried out: `--add-dir $HOME` reaches the CLI as the five characters `$HOME`. Write the real value.

A few shells have quoting limits of their own, such as cmd and `%NAME%`. See [Troubleshooting and Known Limits](Troubleshooting-and-Known-Limits#shells-and-quoting).

## Past conversations

**Open…** lists past conversations from the CLIs' session folders and reopens one in a new tab, with its switches. It is described in [Getting Started](Getting-Started#the-open-picker).
