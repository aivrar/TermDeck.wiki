# Snippets and Quick Bar

A **snippet** is a saved piece of text: a prompt for a CLI, or a command for a shell. The **Library** panel on the right holds all of them. Snippets you **pin** also appear as buttons in the **quick bar** under the panes, one click each.

![The snippet library on the right and the quick bar under the panes](images/library.png)

## Using a snippet

Click a snippet in the library, or a button in the quick bar. The text goes to the tab in the **focused pane**. If no session is open, TermDeck says "Open a session first."

A snippet has one of two behaviours:

| Behaviour | What happens | Marked |
|---|---|---|
| **Insert only** | The text lands in the input and waits. You review it and press **Enter**. | |
| **Insert and press Enter** | The text is inserted and sent at once. | ↵ |

For "Insert and press Enter", TermDeck presses Enter separately after the CLI has drawn the pasted text and gone quiet. This takes at least 250 ms and at most 1.5 s. Sent too close behind the text, some CLIs read the Enter as part of the paste instead of "send".

### Multi-line snippets

A multi-line prompt goes in as **one block**, not line by line:

| Where | How |
|---|---|
| Claude Code, Codex, Grok | As one pasted block when the CLI asks for that. Otherwise the lines are joined with the CLI's own "new line without sending" key. |
| PowerShell prompt | The lines are joined with Shift+Enter, so nothing runs until you press Enter. |
| cmd prompt | Each line runs as it arrives, as when pasting into any terminal. |

## The library panel

Open or hide the panel with the **✕** in its header or with the **Library ›** button at the right end of the quick bar. When hidden, the button reads **‹ Library**. Drag the panel's edge to resize it. The open or closed state is remembered.

| Part | What it does |
|---|---|
| **Search…** | Filters on the snippet's label, its text and its group name. |
| **+ New** | Opens the editor for a new snippet. |
| Group headings | Snippets are listed under their group name. A snippet without one is under **General**. |
| ★ / ☆ | Pins the snippet to the quick bar, or removes it. |
| ✎ | Opens the editor. |

Hover a snippet to see its full text and what clicking does.

**Search from the keyboard.** **Ctrl+Shift+P** opens the library if it is hidden and puts the cursor in the search box. Type, then press **Enter** to send the first match to the focused tab. **Esc** clears the search.

The library lists every snippet, whatever its "Show for" setting. The quick bar shows only the pinned snippets that fit the focused tab.

## The quick bar

* It shows the pinned snippets that suit the CLI in the focused pane, so a Claude Code tab and a plain PowerShell tab can show different buttons. It follows the focus.
* Buttons for "Insert and press Enter" snippets end with an amber ↵.
* **Right-click** a button to edit that snippet.
* The **+** button at the right makes a new snippet.
* If the bar is crowded, scroll it sideways with the mouse wheel.
* With nothing to show, the bar says: "No quick buttons for this session. Star a snippet in the library to pin it here."

## The snippet editor

![The snippet editor](images/snippet-edit.png)

| Field | Meaning |
|---|---|
| **Button label** | The name shown on the button. Left empty, the first line of the text (up to 28 characters) is used. |
| **Text** | The prompt or command. It is required. Any number of lines. |
| **When clicked** | **Insert only**, or **Insert and press Enter**. |
| **Show for** | **Everywhere**, **Claude Code**, **Codex**, **Grok**, or **Plain shell**. This decides which tabs show the button in the quick bar. **Plain shell** means a tab with no CLI running. |
| **Group** | An optional group name. Existing group names are suggested. |
| **Show as a quick button under the terminal** | Pins the snippet. |

Buttons: **Save**, **Cancel**, and **Delete** (when editing an existing snippet).

## The starter library

The first time TermDeck runs, the library holds these snippets:

| Label | Text | Behaviour | Show for | Group | Pinned |
|---|---|---|---|---|---|
| claude | `claude` | Insert and press Enter | Plain shell | Start a CLI | yes |
| codex | `codex` | Insert and press Enter | Plain shell | Start a CLI | yes |
| grok | `grok` | Insert and press Enter | Plain shell | Start a CLI | yes |
| git status | `git status` | Insert and press Enter | Plain shell | Commands | yes |
| Summarize | Summarize what you changed, what you verified, and what is still left to do. | Insert only | Everywhere | Prompts | yes |
| Plan first | Before changing anything, explain your plan and wait for my go-ahead. | Insert only | Everywhere | Prompts | yes |
| Continue | Continue. | Insert and press Enter | Everywhere | Prompts | no |

Edit or delete them freely.

## Where snippets are kept

In `snippets.json` in the data folder, next to the exe. To move your library to another copy of TermDeck, copy that file into the other copy's `data` folder while TermDeck is closed. If the file cannot be read, TermDeck keeps a copy first and shows the starter library. See [Portable Data and Privacy](Portable-Data-and-Privacy#files-that-could-not-be-read).

## Limits

* A snippet goes to one tab, the focused one. There is no "send to several sessions".
* Snippets are inserted as written. They have no placeholders such as the clipboard or the current folder.
