# Vim Cheat Sheet

### 1. Navigation (Movement)
| Key | Description |
| :--- | :--- |
| **h** | Left |
| **j** | Down |
| **k** | Up |
| **l** | Right |
| **w** | Jump to start of next **w**ord |
| **e** | Jump to **e**nd of word |
| **b** | Jump **b**ackward to start of word |
| **0** | Start of the line |
| **^** | Start of the line (first non-blank character) |
| **$** | End of the line |
| **gg** | Go to first line of file |
| **G** | Go to last line of file |
| **[n]gg** | Go to line number *n* (e.g., `12gg`) |

### 2. Insert Mode (Writing)
| Key | Description |
| :--- | :--- |
| **i** | Insert before cursor |
| **a** | **A**ppend after cursor |
| **I** | Insert at the start of the line |
| **A** | **A**ppend at the end of the line |
| **o** | Open new line **below** and insert |
| **O** | Open new line **above** and insert |

### 3. Editing & Deleting
| Key | Description |
| :--- | :--- |
| **r** | **R**eplace one character |
| **R** | **R**eplace mode (overwrite text) |
| **x** | Delete character under cursor |
| **[n]x** | Delete *n* characters |
| **cw** | **C**hange **w**ord (delete word and enter insert mode) |
| **cc** | **C**hange entire line (delete line and enter insert mode) |
| **dw** | **D**elete **w**ord |
| **[n]dw** | Delete *n* words |
| **d^** | Delete from start of line to cursor |
| **d$** | Delete from cursor to end of line |
| **dd** | **D**elete the entire line |
| **[n]dd** | Delete *n* lines |
| **dap** | **D**elete **a** **p**aragraph |
| **u** | **U**ndo changes |
| **Ctrl + r** | Redo changes |

### 4. Copy & Paste
| Key | Description |
| :--- | :--- |
| **yy** | **Y**ank (copy) current line |
| **[n]yy** | Copy *n* lines |
| **p** | **P**aste after cursor (or next line) |
| **P** | **P**aste before cursor (or previous line) |

### 5. Search & Replace
| Key | Description |
| :--- | :--- |
| **/pattern** | Search for "pattern" |
| **Enter** | Execute search |
| **n** | Jump to **n**ext match |
| **N** | Jump to previous match |
| **:s/old/new/** | Replace first occurrence in **current line** |
| **:s/old/new/g** | Replace **all** occurrences in **current line** |
| **:%s/old/new/g** | Replace all occurrences in **entire file** |
| **:%s/old/new/gc** | Replace all in file with **c**onfirmation |
| **:%s/old/new/gi** | Replace all case-**i**nsensitive |

### 6. Visual Mode & Block Editing
| Key | Description |
| :--- | :--- |
| **v** | Visual mode (select characters) |
| **V** | Visual Line mode (select whole lines) |
| **Ctrl + v** | Visual Block mode (select vertical columns) |
| **>** | Indent selection |
| **<** | Un-indent selection |
| **y** | Yank (copy) selection |
| **d** | Delete selection |
| **~** | Switch case (upper/lower) of selection |
| **U** | Make selection **U**PPERCASE |
| **u** | Make selection lowercase |

**Block Insert Trick:**
1. `Ctrl + v` (Select vertical block)
2. `Shift + I` (Type text)
3. `Esc` (Applies to all selected lines)

### 7. Files, Tabs, & Windows
| Key | Description |
| :--- | :--- |
| **:w** | **W**rite (save) changes |
| **:w /path** | Save to specific path |
| **:q** | **Q**uit |
| **:q!** | Force **q**uit (discard changes) |
| **:wq** | **W**rite and **q**uit (same as `:x` or `ZZ`) |
| **ZZ** | Save and quit (shortcut) |
| **ZQ** | Quit without saving (shortcut) |
| **:e!** | Reload file (revert to last saved state) |
| **:tabnew** | Open a new tab |
| **:tabnext** | Go to next tab (also `gt`) |
| **:tabprevious**| Go to previous tab (also `gT`) |
| **:new /path** | Open new file in split window |
| **Ctrl + ww** | Switch focus between split windows |

### 8. Diff & Settings
| Command | Description |
| :--- | :--- |
| **vimdiff a b** | Open files a and b in diff mode (terminal) |
| **:diffget** | Pull changes from the other window |
| **:diffput** | Push changes to the other window |
| **:set ic** | **I**gnore **c**ase in search |
| **:set noic** | Do not ignore case (case sensitive) |
| **:set hls** | **H**igh**l**ight **s**earch results |
| **:set number** | Show line numbers |
| **:! cmd** | Run a Linux command (e.g., `:!ls`) |
