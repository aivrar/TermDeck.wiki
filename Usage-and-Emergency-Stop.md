# Usage and Emergency Stop

TermDeck shows how much processor and memory each tab is using, lets you see every process in a tab, and can stop a tab and everything it started. It also asks before it closes anything that is running.

## Seeing what a tab uses

![The process and usage view of a tab](images/usage.png)

* Every tab row shows two small numbers: **CPU %** and **RAM** for everything that tab has running. The pane header shows the same, for example `CPU 3.1% · 840 MB`.
* CPU is a share of the **whole PC**, as in Task Manager. On a PC with 12 cores, one fully busy core reads 8.3%. On 8 cores it reads 12.5%.
* RAM is the working set: the memory the processes are actually using, added up.
* The numbers update once a second.
* At the bottom of the left panel one line shows the whole PC: `PC · CPU 41% · RAM 27 GB / 64 GB`. It is highlighted when the processor or memory is above 90%. It tells "the PC is slow" from "this tab is why".
* While WSL is running, the same line adds the **WSL VM**: `· WSL VM 24% · 6.3 GB`. Hover it for an explanation. See [WSL and the WSL VM](#wsl-and-the-wsl-vm) below.

"Everything that tab has running" includes the shell, the CLI, whatever the CLI launched, and background programs that have no terminal of their own. TermDeck puts each shell in its own Windows job when it starts. Everything the shell starts stays in that job, even when the program that started it quits, and nothing can leave it. That includes what Claude Code runs through Git Bash, such as a test run, a dev server or a headless browser started in the background. This is also what makes the emergency stop reliable. No administrator rights are needed.

A window program you start from a tab (`notepad`, `code .`, a browser) belongs to that tab. It counts in the tab's numbers, and **Kill** ends it too.

### Heavy tabs

| Level | Default | What you see |
|---|---|---|
| **Heavy** (amber) | 40% of the processor figure below, or half the memory figure: 24% CPU or 15% of the PC's RAM | The numbers turn amber. |
| **Hot** (red) | 60% CPU or 30% of the PC's RAM | The row gets a red outline and a **Kill** button. |

Both thresholds are set in [Settings](Settings) under **What counts as a heavy tab**. Amber always starts at 40% of your processor figure and half of your memory figure.

### The process list

Click a tab's numbers, or right-click the tab and choose **Processes and usage…**. The dialog lists every process in the tab, heaviest first, updating live:

| Column | |
|---|---|
| **Process** | The program name. |
| **PID** | Its process id. |
| **CPU**, **RAM** | Its own usage. |
| **End** | Stops just that one process, by force. |

The dialog's buttons are **Kill everything**, **Low priority** (or **Back to normal priority**) and **Close**. The list does not reshuffle while the mouse is over it, so **End** does not move away just as you click.

In a WSL tab only the WSL launcher shows. Programs running inside Linux are not visible from Windows. Their use shows in the **WSL VM** figure instead (see below).

A tab whose shell has ended still shows anything it left running, and that can still be killed.

### WSL and the WSL VM

Linux programs, whether in a WSL tab or started by a CLI through `wsl.exe`, run inside one virtual machine that Windows shows as `vmmem` or `vmmemWSL`. It is shared by every distro and by other apps that use WSL, such as Docker Desktop, so its use cannot be split between tabs. TermDeck shows it on its own, beside the PC totals, and a tab's process list says when that tab has Linux work running there.

TermDeck never ends the WSL VM. When a tab's `wsl.exe` launcher is ended (Kill, closing the tab or the app), WSL ends the Linux program behind it. WSL itself stops a distro once nothing runs in it, and then the VM.

## Emergency stop

The emergency stop ends every process a tab started: the CLI, what the CLI launched, and programs whose starter has already quit. Then it starts the shell again in the same folder. If a CLI was running, the Resume bar is offered, so the conversation is not lost. Only the running work is. **Other tabs are not touched.**

Three ways to do it:

| Way | Presses |
|---|---|
| The red **Kill** button on a hot tab's row | Click it. It changes to **Sure?**. Click again within 3 seconds. |
| **Ctrl+Shift+K** for the focused tab | Press twice within 3 seconds. The first press only shows "Press Ctrl+Shift+K again to stop everything in …". |
| Right-click a tab, then **Kill everything in this tab**, or **Kill everything** in the process list | Acts at once. |

Apart from the second press of the first two ways, the emergency stop never asks a question. Unlike closing a tab or the app, it does not warn about anything running.

A message afterwards says how many processes were stopped, for example `Stopped 14 processes in "api". The conversation can be resumed.`

TermDeck then checks that they are really gone. If Windows refused to end something, for example a program running as administrator, the message and the tab both name it, such as `[could not be stopped, still running: setup.exe …]`, so you can end it from Task Manager. Closing a tab reports such programs the same way.

**It is not a blunt kill of the CLI.** Programs the CLI started are ended by force at once, because they are what is eating the PC. The CLI itself is then asked to quit the way you would, with Ctrl+C. It gets up to about 2 seconds before force is used on whatever is left. The reason: Claude Code counts being force-killed in full-screen mode as a crash and switches its own full-screen mode off after two. So Kill on a CLI tab takes up to about 2 seconds longer than on a plain shell. **End** on a single process is a plain force-kill. To stop a CLI itself, use **Kill everything**.

A process is ended only if it is still the one that was listed (same id and same start time), so a reused process id never ends an unrelated program.

### Slowing a tab down instead

**Low priority** (in the process list, or right-click a tab and choose **Run at low priority**) lets the tab keep working, but only on processor time nothing else wants. The PC is responsive again and no work is thrown away. It is set on the tab's job, so every program the tab starts afterwards is low priority too, whatever starts it. The usage button in the pane header starts with `low ·` while it is on. If Windows refuses, a message says so and the mark is not shown. Switch back the same way with **Back to normal priority**. Each program then gets back the priority it had before.

Low priority helps with processor load only. It does **not** free memory. A tab that eats memory has to be killed. If the PC is out of memory, every program is slow, TermDeck included. TermDeck itself runs one step above normal priority, so the Kill button still answers when a tab is hammering the processor.

## Closing a tab and closing the app

Closing a tab (the **×**, **Ctrl+Shift+W**) or the app **ends everything those tabs started**: the shell, the CLI, what the CLI launched, and background programs that have no terminal of their own (a hidden `Start-Process`, a `Start-Job`, a `start /b`). If a tab's shell ended and you started it again with Enter, programs the first shell left behind are still that tab's. They are listed, asked about, and ended with it.

### When it asks

![The question shown when closing a tab that has something running](images/close-ask.png)

| Closing | Asks when | The question names |
|---|---|---|
| A tab | A CLI in it is **working or waiting for your answer**, or a command is running at its prompt, or it has a program that is not part of an idle CLI (a server, a background job). | The programs, for example `claude`, `ping ×2`, `node`. For a CLI it adds that the conversation can be reopened from **Open…**. |
| The app | Any tab does. | Each such tab with its programs, and how many are in the middle of work. |

The dialogs are **Close this session?** (button **Close tab**) and **Close TermDeck?** (button **Close anyway**). **Enter** confirms and **Esc** cancels.

**An idle CLI is not "something running".** A CLI sitting at its prompt, together with its launcher and the helper programs it keeps open the whole time (MCP servers and the like), closes without a question, like an idle shell. Nothing is lost, and the conversation comes back with Resume.

**A CLI that has answered but left a command running in the background**, such as a test run or a server, is asked about, and the tab says so:

* The tab shows **background job** (or **finished · background job**).
* Closing the tab or the app asks first and names it, for example "Claude Code and a background command it started: ping". **Close, update, resume** in the Updates panel warns about it too.
* When the command ends, the mark goes and closing asks nothing again.

This is known for **Claude Code only**. Its status file records exactly this state. Codex and Grok record nothing like it, so for them a command left running by an idle CLI still looks like the CLI's helpers and is ended without a question. Something you started in the tab **before** a CLI is asked about for all three.

### How it ends things

It does not use force first.

1. The shell is ended and the tab's terminal is closed. Windows then tells every console program in it to finish, exactly as when a terminal window is closed.
2. The CLIs get up to **4 seconds** to do that by themselves. When no CLI is among what is left, the wait is 1.2 seconds. A background program with no terminal never hears that the tab closed, so waiting longer would only make closing slow.
3. What is still running then is ended by force.

**A Claude Code that was started only seconds ago is given a moment first.** Claude Code checks its first seconds of full-screen drawing. If it is ended during them, it counts that as a failed start, and after two such starts it switches full-screen off on the whole PC. So TermDeck waits until a just-started Claude is past that point (about 12 seconds after it started, never more than 20 seconds of waiting) before closing it, asking it to quit (Kill, update) or ending it. What that Claude started is not kept waiting: on Kill it is ended at once. You only notice this when you close a Claude right after starting it.

Closing a tab does this in the background, and the tab is gone at once. Closing the app waits for it. The window dims, and a message says "Closing…". With a background program running this takes about 2 seconds.

### Safety net and limits

* If the window goes away any other way than its own close button, such as a crash of the page or an exit from outside, TermDeck does the same on its way out.
* If TermDeck itself ends unexpectedly (it crashes, or is ended from Task Manager), its **crash guard** ends every tab's programs. The guard is a second, hidden `TermDeck.exe` that starts with the app and holds on to each tab's job. It notices at once when TermDeck is gone. Nothing is left running where no TermDeck can see or stop it. There is no grace period then: a CLI that was in the middle of work is ended at once. Its conversation is still in the CLI's own files and comes back with Resume.
* If the window **stops responding**, its **×** still works. When the window does not answer within 5 seconds, TermDeck closes from behind the scenes: the tabs are ended the usual way, then the app goes. What was not saved in the last moments before the window hung (a tab just renamed, say) can be lost.
* **Mind:** a window program you started from a tab (`notepad`, `code .` when VS Code was not already open, a browser a CLI opened for sign-in) belongs to that tab and **closes with it**. The question names it first. To keep one open past the tab, start it from outside TermDeck.
* Closing cannot reach inside **WSL**. Windows only sees the WSL launcher. A Linux program started with `nohup` or `&` *inside* a WSL tab can outlive the tab, as in any terminal. A WSL tab with only a background job and an idle prompt closes without a question, because the job is inside Linux. Linux work a tab started through `wsl.exe` from Windows, such as a CLI running `wsl.exe -d … -- …`, ends with the tab, because its `wsl.exe` launcher is in the tab's job.
* A program started through Windows' management service (WMI) or the Task Scheduler is started by Windows, not by the tab, so it is not the tab's.
* A command that runs inside PowerShell itself and prints nothing, such as `Start-Sleep 600`, is not seen as running, so closing that tab asks nothing. A command that starts a program, or prints, is seen.
