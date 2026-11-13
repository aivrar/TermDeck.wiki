# Hotkeys

**Only the combinations on this page belong to TermDeck. Everything else goes to the program in the terminal untouched**, including Ctrl+C, Ctrl+R, Ctrl+P, Ctrl+T, Ctrl+W, Ctrl+S, Ctrl+X, Esc, Shift+Tab, F1 to F12 and Alt+arrows.

The shortcuts follow Windows Terminal's conventions. They are not configurable in this version.

## Tabs and windows

| Keys | Does |
|---|---|
| **Ctrl+Shift+T** | New session. Opens the New session dialog. |
| **Ctrl+Shift+W** | Close the focused tab. It asks first if something is running. |
| **Ctrl+Tab** / **Ctrl+Shift+Tab** | Next / previous tab in the list. |
| **Ctrl+Alt+1** to **9** | Go to tab 1 to 9 of the list. Plain Ctrl+digit is left for the CLI. |
| **Ctrl+Shift+O** | Past sessions: pick a conversation to reopen. See [Getting Started](Getting-Started#the-open-picker). |
| **Ctrl+Shift+H** | History view for the focused tab. See [Sessions, History and Resume](Sessions-History-and-Resume#history-view). |

"Go to a tab" shows the tab in the focused pane, or moves the focus to its pane if it is already on screen.

## Text size

| Keys | Does |
|---|---|
| **Ctrl+=** (or **Ctrl++**) | Zoom in. |
| **Ctrl+-** | Zoom out. |
| **Ctrl+0** | Reset to the default size (14). |
| **Ctrl + mouse wheel** | Zoom in or out. |

The size ranges from 8 to 32.

## Snippets

| Keys | Does |
|---|---|
| **Ctrl+Shift+P** | Opens the library if it is hidden and focuses its search box. **Enter** sends the first match to the focused tab. **Esc** clears the search. |

## Copy, paste and new lines

| Keys | Does |
|---|---|
| **Ctrl+V**, **Shift+Insert** | Paste text, a copied file, or a clipboard image. See [Paste, Drop and Images](Paste-Drop-and-Images). |
| **Ctrl+C** | Copy **only if text is selected**. Otherwise it goes to the program, as an interrupt. |
| **Ctrl+Shift+C** | Copy. |
| **Shift+Enter** | New line without sending, in Claude Code, Codex and Grok. |
| **Right-click** | Insert the highlighted text into the input (not sent), or paste when nothing is highlighted. Highlighting itself copies, also in a CLI that has taken over the mouse (it still gets plain clicks and the wheel). |

## Stopping a tab

| Keys | Does |
|---|---|
| **Ctrl+Shift+K**, twice within 3 seconds | Emergency stop: ends everything the focused tab started. One press only shows a warning. See [Usage and Emergency Stop](Usage-and-Emergency-Stop#emergency-stop). |

## In dialogs, menus and boxes

| Keys | Does |
|---|---|
| **Enter** | Presses the dialog's main button, such as **Open**, **Save** or **Close anyway**. In a multi-line text box, Enter starts a new line. |
| **Esc** | Cancels the dialog, closes a menu, or cancels renaming a tab. |
| **Enter** while renaming a tab | Keeps the new name. |

While a dialog is open, the other hotkeys do nothing.

## Browser keys are blocked

The web engine inside TermDeck has shortcuts for reload, find and print, such as F5 and Ctrl+Shift+R. TermDeck blocks them so that a stray key cannot reload the window and end your sessions. Inside a terminal, the keys still reach the program you are running.

## Known gap

**Ctrl+Space** does not reach programs in a tab. The Windows console layer drops it.
