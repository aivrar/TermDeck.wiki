# Paste, Drop and Images

## Pasting

Paste with **Ctrl+V** or **Shift+Insert**. If nothing is highlighted, **right-click** pastes too (with something highlighted it inserts that instead, see [Copying](#copying)). TermDeck reads the clipboard only at the moment you paste.

What gets pasted depends on what is on the clipboard, checked in this order:

| On the clipboard | Result |
|---|---|
| Files copied in Explorer | Their paths are inserted. |
| Text | The text is pasted. |
| An image | The image is saved as a file and its path is inserted. |

Text wins over an image. A spreadsheet or document often puts both on the clipboard, and then the text is pasted.

A multi-line paste goes in as one block, not line by line. See [Multi-line snippets](Snippets-and-Quick-Bar#multi-line-snippets) for how each CLI and shell receives it. In cmd each line runs as it arrives, as in any terminal.

## Images

Copy an image, click into a tab and press **Ctrl+V**.

1. The image is saved as `data\pastes\paste-<number>.png` in the data folder.
2. Its path is inserted at the cursor.
3. A message says "Image saved and its path inserted", with the file name.

How each CLI shows it:

| CLI | Result |
|---|---|
| Claude Code | The path turns into an `[Image #1]` chip. |
| Codex | The path turns into an `[Image #1]` chip. |
| Grok | The path stays as text. |

Pasted images are never cleaned up automatically. They pile up in `data\pastes\`. Delete files there by hand when you no longer need them.

## Dropping files

Drag one or more files or images from Explorer onto a pane. Their paths are inserted at the cursor of the tab in that pane. While you hold the files over a pane, that pane is highlighted. A drop outside any pane goes to the focused pane. Nothing is inserted into a tab whose shell has ended.

Paths are separated by spaces, and a space follows the last one so you can keep typing.

## How paths are written

TermDeck writes each path for whatever is in front of it, so a path with spaces or special characters arrives as one piece and nothing in it is expanded.

| In front | A path with spaces or special characters is written as |
|---|---|
| A CLI's input box | `"C:\My Files\a b.png"`. The CLIs expect double quotes here. |
| PowerShell prompt | `'C:\x\$HOME dir\it''s.txt'`. Single quotes, so `$name` and back-ticks are not expanded. |
| cmd prompt | `"C:\a&b\c.txt"` |
| Git Bash prompt | `'C:\Users\you\a.png'`. Always quoted, because bash eats bare backslashes. |
| WSL (prompt or a CLI) | `/mnt/c/Users/you/a.png`. The Windows path is turned into the Linux one. A file already inside a distro (`\\wsl$\<distro>\home\you\a.png`) becomes `/home/you/a.png`. |

A path with no spaces or special characters is inserted as it is.

In a CLI's input box, quotes are added only when the path contains a blank or one of `& ( ) ^ ; , =`.

## Copying

**Highlighting copies.** Drag over text: the moment you let go of the mouse button, it is on the clipboard, and a small **Copied** tag shows by the mouse for a second. The text stays highlighted until you click, type, scroll or right-click.

**Right-click puts text into the input**, at the cursor, without pressing Enter: the highlighted text if there is one, otherwise what is on the clipboard. It inserts exactly what was copied, even if the CLI has redrawn the screen under the highlight since. So to quote part of an answer back to the CLI: highlight it, right-click, type your question, Enter.

| Keys | Does |
|---|---|
| Highlight with the mouse | Copies. |
| **Right-click** | Inserts the highlighted text, or the clipboard when nothing is highlighted. Nothing is sent. |
| **Ctrl+C** | Copies **only if text is selected**. Otherwise it goes to the program, as an interrupt. |
| **Ctrl+Shift+C** | Copies the selection. |

**This works the same in a CLI that has taken over the mouse**, such as Claude Code's full-screen view. A drag always highlights with TermDeck's own selection. The CLI still gets a plain click (no drag) and the mouse wheel. While something is highlighted, plain mouse movement is not passed to the CLI, so the highlight does not disappear when you move the mouse. The right mouse button is always TermDeck's.

A program can also put text on the clipboard itself, with the standard OSC 52 code. TermDeck accepts text to copy this way, and never lets a program read the clipboard.

## New line without sending

**Shift+Enter** inserts a new line without sending, in Claude Code, Codex and Grok. TermDeck turns it into the key each CLI expects for "new line".

## Limits

* Grok shows a pasted image as a file path, not as an image chip.
* **Ctrl+Space** does not reach programs. The Windows console layer drops it. Other keys arrive unchanged.
* If a program stops reading its input and more than 32 MB is already waiting for it, TermDeck stops passing more on and says so in a message. Other tabs are not affected.
