# VSCode Vim Settings

My personal VSCode Vim settings for macOS, designed for an enhanced Vim experience while preserving Mac's native keybindings.

## Overview

This configuration is designed for macOS users who appreciate Vim's modal editing but also value the smooth text-navigation experience of macOS's native Emacs-style keybindings.

In insert mode, I often want to make small cursor adjustments without leaving the flow of typing. Instead of switching back to normal mode for every tiny movement, I use familiar `Ctrl+A` (beginning of line), `Ctrl+E` (end of line), `Ctrl+B`/`F` (left/right), and `Ctrl+P`/`N` (up/down).

This approach blends two philosophies: **Vim for structured editing, Emacs-style shortcuts for lightweight navigation.** It combines the best of both worlds and makes everyday editing in VS Code feel effortless and natural on macOS.

## Key Features

- **Emacs-style keybindings in Insert Mode** - Use `Ctrl+A`/`E`/`B`/`F`/`P`/`N` for cursor movement without leaving Insert Mode
- **Custom Vim keybindings that avoid Ctrl** - Fast movement with `J`/`K`/`H`/`L`, quick Esc with `jj`, redo with `U`
- **Automatic input method switching** - Switches to English in Normal Mode, restores Japanese (or other languages) in Insert Mode

## Requirements

- macOS
- [Visual Studio Code](https://code.visualstudio.com/)
- [VSCodeVim extension](https://marketplace.visualstudio.com/items?itemName=vscodevim.vim)
- [im-select](https://github.com/daipeihust/im-select) - For automatic input method switching

## Setup

Copy the configuration files to the appropriate locations:

```bash
# Copy VSCode settings (or merge with your existing settings)
cp settings.json ~/Library/Application\ Support/Code/User/settings.json

# Copy Vim settings
cp .vimrc ~/.vimrc

# Install im-select for input method switching
brew install im-select

# Reload VSCode
```

The [`.vscode/extensions.json`](.vscode/extensions.json) file recommends the VSCodeVim extension and can be placed in your project root.

## Configuration Details

### [`settings.json`](settings.json)

**Emacs-style Keybindings (`vim.handleKeys`)**

Delegates Ctrl keys to macOS/VSCode instead of Vim, preserving Mac's native Emacs-style shortcuts. Essential for cursor movement in Insert Mode without returning to Normal Mode:

| Key | macOS/VSCode Function | Vim's Original Function |
|-----|----------------------|------------------------|
| `Ctrl+A` | Move to beginning of line | Increment number |
| `Ctrl+E` | Move to end of line | Scroll down one line |
| `Ctrl+F` | Move forward one character / Find | Scroll down one page |
| `Ctrl+B` | Move backward one character / Toggle sidebar | Scroll up one page |
| `Ctrl+N` | Move to next line / New window | Move down |
| `Ctrl+P` | Move to previous line / File search | Move up |
| `Ctrl+K` | Delete from cursor to end of line / Command prefix | Delete line above cursor |
| `Ctrl+D` | Delete character / Multi-cursor | Scroll down half page |

**Automatic Input Method Switching (`vim.autoSwitchInputMethod.*`)**

Automatically switches between input methods when changing Vim modes:
- **Normal Mode** → ABC (English) keyboard
- **Insert Mode** → Previous input method (e.g., Japanese)

This prevents accidentally typing Vim commands in Japanese. Uses `im-select` to detect and switch input methods.

**Note:** The path `/opt/homebrew/bin/im-select` is for Apple Silicon Macs. Intel Macs should use `/usr/local/bin/im-select`.

### [`.vimrc`](.vimrc)

Custom Vim keybindings designed to avoid Ctrl keys (reserved for macOS/VSCode shortcuts):

**Enhanced Movement**
- `J` - Move 10 lines down
- `K` - Move 10 lines up
- `H` - Move to beginning of line (99 characters left)
- `L` - Move to end of line (99 characters right)

**Mode Switching**
- `jj` - Exit insert mode (alternative to Esc)

**Visual Mode**
- `v` - Switch to block visual mode (`Ctrl+V` alternative)

**Undo/Redo**
- `U` - Redo (`Ctrl+R` alternative)
