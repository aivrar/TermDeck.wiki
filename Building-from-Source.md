# Building from Source

TermDeck is a Tauri 2 app: a Rust backend and a web front end drawn with xterm.js. This page covers building it, assembling the portable folder, and running the tests.

## Prerequisites

| Needed | Notes |
|---|---|
| Windows 10 or 11, 64-bit | TermDeck is Windows-only. |
| Node.js and npm | Version 24 was used for 0.1.0 to 0.1.2. |
| Rust, stable toolchain, MSVC target | `stable-x86_64-pc-windows-msvc`. Install with `rustup`. |
| Visual Studio Build Tools | With the **Desktop development with C++** workload (the MSVC compiler and a Windows SDK). |
| WebView2 runtime | Needed to run the app. Built into Windows 11. |
| Git | To clone the repository. |

## Build

```
git clone https://github.com/aivrar/TermDeck.git
cd TermDeck
npm install
npm run app:release
```

`npm run app:release` runs `tauri build --no-bundle`. It checks the front-end types, bundles the front end with Vite, compiles the Rust backend in release mode and stops there. There is no installer step. The result is:

```
src-tauri\target\release\termdeck.exe
```

with `conpty.dll` and `OpenConsole.exe` beside it (the build copies them there, see [below](#the-bundled-console-layer)).

| Command | Does |
|---|---|
| `npm run app:release` | Release build, no installer. |
| `npm run app:debug` | Debug build, no installer: `src-tauri\target\debug\termdeck.exe`. Unlike the release build, a debug build also opens a console window. |
| `npm run build` | Only the front end: `tsc --noEmit` (type check), then `vite build` into `dist`. |

## The portable folder

```
powershell -File scripts\make-portable.ps1
```

The script builds the release app (the same as `npm run app:release`) and then assembles `portable\TermDeck` inside the repository folder:

| File | From |
|---|---|
| `TermDeck.exe` | `src-tauri\target\release\termdeck.exe`, renamed |
| `conpty.dll`, `OpenConsole.exe` | Copied from the release folder |
| `conpty-README.txt`, `conpty-LICENSE.txt` | `src-tauri\vendor\conpty\` |
| `LICENSE.txt`, `THIRD-PARTY-NOTICES.md`, `font-LICENSE.txt` | The repository root and `src\fonts\` |

It prints the file sizes when it finishes. Add `-SkipBuild` to assemble the folder from an existing release build without building again.

That folder is the app. Run `TermDeck.exe` from it, or copy the whole folder anywhere. The `data` folder appears beside the exe on first run. To publish a zip, zip the folder **without** `data`, so your own tabs, snippets and pasted images are not included.

**Building a release to share.** Rust writes the full paths of the source files it compiled into the exe (they appear in error messages), and those include your user folder, for example `C:\Users\<you>\.cargo\registry\…`. To keep it out, build with the paths rewritten:

```
$env:RUSTFLAGS = "--remap-path-prefix=$env:USERPROFILE\.cargo=/cargo --remap-path-prefix=$PWD=/termdeck -C link-arg=/PDBALTPATH:%_PDB%"
$env:CARGO_TARGET_DIR = "$PWD\src-tauri\target-public"
npx tauri build --no-bundle
```

A separate target folder keeps your normal build cache, which the changed flags would otherwise throw away.

## The bundled console layer

Two files, `conpty.dll` and `OpenConsole.exe`, are kept in `src-tauri\vendor\conpty\`. They come from Microsoft's NuGet package `Microsoft.Windows.Console.ConPTY` (version 1.25.261109001, from the Windows Terminal project; Microsoft-signed, MIT licence).

**Why they are there.** They replace the console layer that is built into Windows. On Windows 10 the built-in one turns some typed symbols, such as ✓, into blanks or other characters, and redraws badly on resize. The current Microsoft version does not.

**How they are used.** `build.rs` copies them beside the built exe, and `make-portable.ps1` copies them into the portable folder. The terminal library, `portable-pty`, uses them in preference to the built-in layer when it finds them beside the exe.

**To go without them,** delete the two files beside the exe. TermDeck then falls back to the console layer built into Windows.

## Project layout

| Path | Contents |
|---|---|
| `src\` | The window, in TypeScript: `main.ts` (tabs, panes, hotkeys, restore, dialogs), `tab.ts` (one terminal), `library.ts` (snippets), `history.ts` (History view) |
| `src-tauri\src\` | The backend, in Rust: `pty.rs` (pseudo-terminals), `status.rs` and `sessions.rs` (status), `picker.rs` (past sessions), `usage.rs` (usage, kill, priority), `updates.rs` (CLI updates), `transcript.rs` (session file reader), `single.rs` (one copy per data folder) |
| `src-tauri\tauri.conf.json` | Window settings and the content-security policy |
| `src-tauri\vendor\conpty\` | The bundled console layer |
| `tests\` | Playwright tests, with screenshots in `tests\out\` |

## Running the tests

The tests drive the **real app window**, with real shells and, for some tests, the real CLIs. They use Playwright (`playwright-core`, installed by `npm install`) over the web engine's debugging port.

First build the app, because the tests run `src-tauri\target\release\termdeck.exe` (or the debug build with `-Debug`). Then, from a PowerShell prompt in the repository folder:

```
npm run app:release
.\tests\run-all.ps1
```

Run the script from a PowerShell prompt as shown, so that a list such as `-Skip 04,15,20` is read as a list. If PowerShell refuses to run local scripts, allow them for your user with `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

| Option | Does |
|---|---|
| `-Skip 04,15,20` | Leaves out the tests that **send prompts to the real CLIs**. Use this if you do not want your Claude Code, Codex and Grok accounts used. |
| `-Debug` | Tests the debug build instead of the release build. |
| `-WslDistro <name>` | Names the WSL distribution for the tests that open a WSL shell. By default the first **running** distribution is used. Tests never start a distribution. With none running, the WSL checks are skipped. |

**Which tests send prompts:**

| Test | Sends |
|---|---|
| 04 | One short prompt to each of Claude Code, Codex and Grok. |
| 15 | Four short prompts each to Codex and Grok. |
| 20 | One short prompt to Claude Code. |

The other tests send no prompt to any CLI. Several of them still start the CLIs (to check how they are drawn, or to resume an existing scratch conversation), so the suite expects Claude Code, Codex and Grok to be installed and signed in, even with `-Skip 04,15,20`.

**What the tests do to your machine:**

* Each test uses its own **throw-away data folder** under `%TEMP%\termdeck-tests\` (`data-01`, `data-02` and so on), never your real one. The scratch work folder is `%TEMP%\termdeck-tests\work`.
* The tests that open the CLIs leave scratch conversations in each CLI's own history, filed under that work folder. The CLIs write them, not TermDeck.
* Tests 03, 06 and 23 use the clipboard. Your clipboard text is put back afterwards.
* Test 10 starts deliberately busy processes and keeps several processor cores busy for about 10 seconds.
* Tests 11 and 13 start TermDeck with `TERMDECK_UPDATE_DRYRUN` set, so "update" only asks the CLI for its version. Nothing is installed.
* Several tests start and end hidden `ping` and PowerShell processes. Tests that open WSL, Git Bash, PowerShell and cmd shells run one harmless command in each.
* Test 22 starts small idle `node` processes with no window and, with a running distribution, a `sleep` inside it, and ends them all afterwards. It also freezes its own TermDeck test window once and presses its ×, and ends its test window by force once, to check that the tabs' programs end both times.
* Screenshots go to `tests\out\`. The summary at the end lists any failed test file.

Test hooks in the app, active only when their variable is set: `TERMDECK_DATA_DIR` (use this data folder), `TERMDECK_DEBUG_PORT` (accept an automation connection on that local port), `TERMDECK_NO_FOCUS` (open the window without taking the keyboard) and `TERMDECK_UPDATE_DRYRUN`.

**What the tests cover:**

Tests 01 to 03 cover start-up, the three CLIs side by side with hard resizing and zooming, and the input paths. 04 and 05 cover real conversations (status, History, close and resume) and one busy tab not disturbing the others. 06 covers hotkeys. 08 and 09 drive the window with real mouse and keyboard and check that a command typed by TermDeck always arrives whole. 10 covers usage readouts, low priority and the emergency stop. 11 to 13 cover updates, restart with switches, Resume all and automatic resume. 14 covers one copy per data folder, Settings, notifications and past sessions. 15 covers same-folder sessions. 16 and 21 cover closing, saving and leftover processes. 17 and 18 cover quoting, following `cd` in Git Bash and WSL, and which processes belong to a tab. 19 covers choosing which tab is shown in which pane. 20 covers a Claude Code session with a command running in the background. 22 covers process control: programs started through Git Bash (as Claude Code runs its commands) staying in their tab and ending with it, low priority holding for programs started later, the WSL VM readout, Linux work started through `wsl.exe` ending with the app, a hung window still closing from its ×, and the crash guard ending a tab's programs when TermDeck itself is ended by force. 23 covers copying with the mouse: highlighting copies, right-click inserts without sending, OSC 52, and a program that has taken the mouse still getting clicks but not drags. 24 covers the dividers: dragging the lines between panes side by side and stacked, minimum sizes, sizes kept per arrangement and over a restart, double-click to make equal, and Reset sizes.
## Unit tests

```
cd src-tauri
cargo test
```

The Rust unit tests cover the backend: process handling, quoting and path helpers, reading session files, version parsing. They write a few small files under `%TEMP%`, start short-lived `ping` processes and end them, and read (never write) the names in the CLIs' session folders to look up ids that do not exist.

## Third-party components

| Component | Use | Licence |
|---|---|---|
| Tauri 2 | App shell | Apache-2.0 or MIT |
| xterm.js 6 and its fit, Unicode 11, web-links and WebGL add-ons | The terminal | MIT |
| portable-pty | Pseudo-terminals | MIT |
| arboard | Clipboard access | MIT or Apache-2.0 |
| Microsoft ConPTY (`conpty.dll`, `OpenConsole.exe`) | Console layer | MIT |
| Cascadia Mono NF | The built-in font | SIL Open Font License |

TermDeck itself is MIT-licensed.
