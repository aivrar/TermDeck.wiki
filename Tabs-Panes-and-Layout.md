# Tabs, Panes and Layout

## The window

```
+-----------+-------------------------------+-------------------------------+-----------+
| SESSIONS  | pane 1: name  status  folder  | pane 2: name  status  folder  | LIBRARY   |
| Open…  New|-------------------------------|-------------------------------| search    |
| * tab     |                               |                               | snippets  |
| o tab     |          terminal             |          terminal             |  ...      |
| ! tab     |                               |                               |           |
|-----------|                               |                               |           |
| Updates   |                               |                               |           |
| Settings  +-------------------------------+-------------------------------+           |
| [1][2][3] | [quick] [quick] [quick] ...                    [+] [Library]  |           |
|  - 14 +   |                                                               |           |
+-----------+---------------------------------------------------------------+-----------+
```

| Area | What it is |
|---|---|
| Left panel | One row per session, plus **Open…**, **+ New**, **Updates**, **Settings**, the pane buttons **1 2 3**, **Reset sizes** and the zoom control. Drag its edge to resize it. |
| Panes | One to three terminals shown at once. Drag the line between two panes to resize them. |
| Quick bar | One-click snippets under the panes. See [Snippets and Quick Bar](Snippets-and-Quick-Bar). |
| Library panel | All snippets, searchable. Collapsible. Drag its edge to resize it. |

![TermDeck with three panes: Claude Code, Codex and Grok working, and several tabs in the left panel](images/hero.png)

## The left panel

Each session is one row. Every row has the same height, whatever the width of the panel, and is stacked in three lines:

| Line | Shows |
|---|---|
| 1 | The **name** of the tab. |
| 2 | The **status**, the **CLI** (`claude`, `codex` or `grok`) and the **topic or folder**. For a CLI tab the topic is the conversation's name when the CLI gives one. Otherwise it is the terminal title, then the folder. |
| 3 | On the left, the **usage figures**: CPU and memory of everything the tab has running. On the right, the pane buttons **1 2 3**, when two or more panes are shown. |

The close **×** sits over the top right corner and appears when the mouse is on the row. Hover a row to see its full name, shell, folder, CLI and session id.

The name and the second line get the whole width of the row. In a very narrow panel the usage figures are cut short at the right, but the name and the pane buttons always stay whole. The panel can be as narrow as 120 pixels.

Under the list, a line shows the whole PC: `PC · CPU 41% · RAM 27 GB / 64 GB`. It tells you whether the PC is slow in general or one tab is the reason. See [Usage and Emergency Stop](Usage-and-Emergency-Stop).

### Tab status

The dot in front of each row, and in each pane header, shows what the tab is doing.

| Dot | Words next to it | Meaning |
|---|---|---|
| Spinning amber ring | `working` (`running` for a plain shell with a program in it) | The CLI is answering, or a program is running. |
| Pulsing red | `needs you` (`needs you: …` when the CLI says what for) | The session waits for a permission or an answer. |
| Solid green | `finished` | Work finished while you were not looking at the tab. The dot clears when you look at the tab or type in it. |
| Hollow grey ring | (nothing), or `ready to resume` | Idle. |
| Grey square | `ended` | The shell has ended. Press **Enter** in the tab to start it again. |

**Background job** (Claude Code only): the session has answered and you can talk to it, but a command it started in the background, such as a test run or a server, is still running. The row says `background job` (or `finished · background job`) in amber. The dot stays the idle or finished one, because the session is free. Closing the tab asks first. See [Usage and Emergency Stop](Usage-and-Emergency-Stop#closing-a-tab-and-closing-the-app).

![One tab waiting for a permission answer (red), beside a finished Claude Code session](images/needs-you.png)

The window title shows the totals, for example `TermDeck — 2 working, 1 need you, 1 finished`. The title is plain `TermDeck` when nothing is going on.

**Where the status comes from.** For Claude Code, Codex and Grok the status comes only from the files each CLI writes about its own session (see [Sessions, History and Resume](Sessions-History-and-Resume#where-the-information-comes-from)). Screen activity is not used for them, because start-up screens, typing and redraws look like work. So a CLI that is open but has had nothing sent yet shows as idle. For plain shells, and for anything inside WSL, the dot follows whether a program is running or output keeps coming.

"Needs you" is available for Claude Code and Grok. Codex records nothing that shows a waiting question, so Codex tabs never show it. A plain shell program that rings the terminal bell counts as needing you.

For how TermDeck tells you about a finished or waiting session when you are not looking, see [Settings](Settings#notifications).

## 1, 2 or 3 panes

The buttons **1 2 3** at the bottom left of the panel set how many terminals are shown at once. Every pane shows its number at the left of its header when two or more panes are shown. The arrangement of tabs in panes is kept over a restart.

### Resizing panes

Panes start out equal. **Drag the line between two panes** to move it: left and right when they are side by side, up and down when they are stacked. Only the two panes on either side of that line change, and each terminal and its program take the new size. A pane cannot be made smaller than about 160 pixels wide or 90 pixels tall. The line lights up blue when the mouse is on it.

* **Double-click a line** to make all panes equal again.
* Sizes are kept separately for side by side and stacked, so turning the monitor does not undo either one. They are kept over a restart.
* Changing the number of panes (**1 2 3**) starts them equal again.

**Reset sizes**, at the bottom left of the panel, puts everything back to how it starts: the left panel, the library panel and the panes.

### Side by side or stacked

Panes sit **side by side**, or **one above the other when the window is taller than it is wide**, such as on a monitor turned upright. Pane 1 is then on top.

![Three panes stacked in a portrait window](images/panes-stacked.png)

TermDeck decides from the shape of the area the panes share. It changes over by itself when you resize or turn the window. A window right at the turning point does not flip back and forth.

In [Settings](Settings), **Two or three panes are shown** can fix the choice:

| Choice | Result |
|---|---|
| Automatic (default) | Side by side, stacked when the window is taller than wide |
| Always side by side | |
| Always one above the other | |

### Which tab is in which pane

With two or three panes there are three direct ways to say where a tab goes. None of them depends on which pane has the focus.

1. **The 1 2 3 buttons on a tab's row.** Press **2** and that tab is shown in pane 2. The lit button shows where a tab is now. No lit button means the tab is not on screen.
2. **Drag a tab's row onto a pane.** The pane says **Show here** while you hold it over. (Dragging a row onto another row reorders the list instead.)
3. **Click a pane's number** for a list of all tabs, and pick the one that pane should show.

A tab that is already on screen **swaps** with the one in the target pane. Nothing is pushed off screen without you choosing it. Right-click a row and choose **Show in pane N** for the same thing.

A plain click on a row puts the tab in the focused pane (the one whose number is lit). If the tab is already on screen, the click focuses its pane instead.

An empty pane says "Nothing here yet." and offers **+ New session**.

## Working with tabs

| To | Do this |
|---|---|
| Rename a tab | Double-click its row, type, press **Enter**. **Esc** cancels. An empty name returns to the automatic name (the folder name). |
| Reorder tabs | Drag a row up or down. |
| Switch tabs | Click a row, or **Ctrl+Tab** and **Ctrl+Shift+Tab**, or **Ctrl+Alt+1** to **9** for tabs 1 to 9. See [Hotkeys](Hotkeys). |
| Close a tab | The **×** on its row, **Ctrl+Shift+W**, or right-click then **Close**. It asks first if something is running. |

### Right-click menu on a row

| Entry | Does |
|---|---|
| **Rename** | Same as double-click. |
| **Duplicate** | Opens a new plain shell tab with the same shell and folder. |
| **Show in pane N** | Listed when two or more panes are shown. |
| **CLI flags…** | Edit the switches of this tab's CLI. See [Switches](Sessions-History-and-Resume#switches-flags). |
| **Processes and usage…** | The live list of everything the tab has running. |
| **Run at low priority** / **Back to normal priority** | See [Usage and Emergency Stop](Usage-and-Emergency-Stop#slowing-a-tab-down-instead). |
| **Kill everything in this tab** | The emergency stop. |
| **Close** | Closes the tab. |

## The pane header

Each pane has a header with:

* the pane number (with two or more panes),
* the status dot, the tab's name, its status and CLI, and its folder,
* when the tab has processes, a usage button such as `CPU 3.1% · 840 MB`, which opens the process list,
* the size of the terminal in columns × rows,
* a **History** button when the tab has a CLI. See [Sessions, History and Resume](Sessions-History-and-Resume#history-view).

When a tab comes back after a restart with a CLI to resume, a **Resume bar** appears under the header. See [Sessions, History and Resume](Sessions-History-and-Resume#after-a-restart).

When you scroll up in a plain shell, a **↓ Latest** button appears. Scrolling is covered in [Sessions, History and Resume](Sessions-History-and-Resume#scrolling).

## Quick bar and library

The **quick bar** under the panes holds pinned snippets, one click each. It changes with the CLI in the focused pane, so a Claude Code tab can show different buttons from a PowerShell tab. The **Library** panel on the right lists every snippet. Both are described in [Snippets and Quick Bar](Snippets-and-Quick-Bar).

## Text size

The zoom control at the bottom left shows the size (default 14). Use **−** and **+**, **Ctrl+=**, **Ctrl+-**, **Ctrl+0**, or **Ctrl + mouse wheel**. Double-click the number to reset it to 14. The range is 8 to 32. The size applies to every tab, and each terminal and its program are resized together.
