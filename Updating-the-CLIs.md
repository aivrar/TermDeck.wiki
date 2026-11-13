# Updating the CLIs

TermDeck can check and update Claude Code, Codex and Grok from one panel, and it handles sessions that are open while an update runs. It does not update itself. A new TermDeck version is a new download from the [Releases page](https://github.com/aivrar/TermDeck/releases).

## The Updates panel

Press **Updates** at the bottom left. The button turns blue and shows a count (`Updates · 1`) when something is waiting. It reads `Updating…` while an update runs.

![The Updates panel listing the three CLIs with their versions](images/updates.png)

The panel is called **Updates and startup**. It lists the three CLIs. Each row has:

| Part | Meaning |
|---|---|
| Name | **Claude Code**, **Codex** or **Grok**. |
| Version | The installed version, or `—` if it could not be read. |
| State | `up to date`, `<version> available`, `latest version unknown`, `not installed` or `updating…`. It adds `open in N tabs` when the CLI is running in tabs. |
| Button | **Update** when one is waiting, **Update anyway** otherwise. Disabled if the CLI is not installed. Hover it to see the command it runs. |

At the bottom: **Check again**, **Update all** (goes through every CLI that has an update waiting, one after another) and **Close**. Under the list are the two startup choices, described below.

When a CLI's updater has run, a line under its row says whether it finished without error. Expand it to read what the updater printed (the end of it, if it was long). A failed run opens by itself.

## How versions are found

| CLI | Installed version | Latest version |
|---|---|---|
| Claude Code | `claude --version` | The public npm registry (`npm view`) |
| Codex | `codex --version` | The public npm registry (`npm view`) |
| Grok | `grok update --check --json`, or `grok --version` | Grok itself reports it |

Looking up versions installs nothing. For the two npm lookups, only the package name is sent. If npm is missing or you are offline, the panel says `latest version unknown`, and **Update anyway** still works.

Someone on Claude Code's slower **stable** channel is treated as up to date on that version. The row then notes "on the stable channel (…); newest is …".

## What Update does

**Update runs the CLI's own command, exactly as if you typed it**: `claude update`, `codex update` or `grok update`. It runs hidden, with the same PATH the tabs get. It cannot ask questions. The panel shows what the updater printed. If the updater does not finish in 15 minutes, it is stopped and the panel says so.

If an update fails, read the output in the panel. You can also run the same command in a tab.

If you close TermDeck while an update is running, it asks first (**An update is still running**), because stopping an installer half way can leave the CLI broken. **Close anyway** lets the updater finish by itself in the background. A version check, by contrast, is simply ended.

## Open sessions

If the CLI is open in tabs, pressing **Update** opens a dialog (for example **Update Claude Code**) that asks what to do with them:

| Choice | Result |
|---|---|
| **Close, update, resume** | Those sessions are closed, the update runs, and each conversation is resumed in the same tab on the new version. Sessions are resumed also if the update fails. It warns first if any of them is in the middle of work or has a background command running. |
| **Update, leave them running** | Only offered for Claude Code and Grok. The update runs. Open sessions stay on the old version until you restart them. |
| **Cancel** | Nothing happens. |

**What "closed" covers.** The CLI, the launcher that started it, and everything the CLI itself started (its tools, its MCP servers). **Anything else in the tab stays**, such as a dev server, a watcher or a background job you started from that shell before the CLI. The CLI is asked to quit with Ctrl+C first, up to about 5 seconds. Whatever is left of it is then ended by force. A program in the same tab that shares the terminal may react to that Ctrl+C by itself, as it would if you pressed it. The tab's shell stays, and the tab shows its Resume bar until the resume runs.

Only sessions inside TermDeck can be closed for you. Closing interrupts work in progress in those sessions, which is why it asks first. The conversations themselves are kept in the CLI's own files.

**While a CLI is being updated it is not started.** If you press **+ New** or **Open…** for that CLI during an update, the tab opens with **Resume** offered and a note, instead of typing the command. Press **Resume** when the update has finished. With automatic resume on, it resumes by itself. Pressing **Resume** on a waiting tab during an update shows a message and waits.

## Codex is the one that can be blocked

Codex is installed through npm, and npm cannot replace a program that is running. So:

* Codex sessions are always closed before the update. There is no "leave them running" choice for Codex.
* If Codex is also open in a terminal window **outside** TermDeck, TermDeck tells you and does not start an update that would fail and could leave Codex half installed. The dialog **Codex is running outside TermDeck** offers **Try anyway** if you want to go ahead. With automatic updates at startup, that Codex is skipped and a message says so.

Claude Code and Grok update themselves in the background. Codex does not, so it is the one that most needs this panel.

## When TermDeck starts

Two choices at the bottom of the Updates panel, also in [Settings](Settings):

**Updates of the CLIs**

| Choice | Result |
|---|---|
| Do nothing | No check at startup. |
| **Check, and tell me if there is an update** (default) | A message appears and the **Updates** button turns blue. |
| Update automatically | Installs what is waiting, **before** any session is resumed. At startup nothing is running yet, so this is the one moment an update cannot be blocked by an open session. |

While TermDeck is open, the check repeats every 6 hours, unless you chose "Do nothing". Opening the panel always checks.

**Sessions that were open**

| Choice | Result |
|---|---|
| **Wait for me — Resume on each tab, or Resume all** (default) | Every tab shows its Resume bar. |
| **Resume all of them automatically** | Sessions resume at startup, after the update step. |

"Update automatically" together with "Resume all of them automatically" is the fully hands-off setting. The exact interplay is in [Sessions, History and Resume](Sessions-History-and-Resume#automatic-resume-and-updates).

## Limits

* Updates cover the **Windows installs only**. A CLI installed inside WSL is separate and is not touched. Update it from its own tab.
* The updaters run exactly as each CLI provides them. TermDeck reports what they print and does not change how they work.
