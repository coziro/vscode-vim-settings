# VSCode Vim Settings

My personal VSCode Vim settings for macOS, designed for an enhanced Vim experience while preserving Mac's native keybindings.

## Overview

This configuration is designed for macOS users who appreciate Vim's modal editing but also value the smooth text-navigation experience of macOS's native Emacs-style keybindings.

In insert mode, I often want to make small cursor adjustments without leaving the flow of typing. Instead of switching back to normal mode for every tiny movement, I use familiar `Ctrl+A` (beginning of line), `Ctrl+E` (end of line), `Ctrl+B`/`F` (left/right), and `Ctrl+P`/`N` (up/down).

This approach blends two philosophies: **Vim for structured editing, Emacs-style shortcuts for lightweight navigation.** It combines the best of both worlds and makes everyday editing in VS Code feel effortless and natural on macOS.

## Features

### Vim Integration
- **`.vimrc` support enabled** - Uses custom Vim settings from `.vimrc` file
- **Hybrid keybindings** - Preserves essential VSCode shortcuts while maintaining Vim workflow

### Emacs-style Keybindings (macOS System-wide)
The following Ctrl keys are delegated to VSCode/macOS instead of Vim, preserving Mac's native Emacs-style text editing shortcuts. This is especially useful in **Insert Mode** for cursor movement without returning to Normal Mode:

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

### Automatic Input Method Switching (macOS)
Automatically switches input method when changing Vim modes, perfect for bilingual users:

- **Normal mode** → Switches to ABC (English) keyboard
- **Insert mode** → Restores previous input method (e.g., Japanese)

This prevents the common issue of typing Vim commands in the wrong language.

## Requirements

- macOS
- [Visual Studio Code](https://code.visualstudio.com/)
- [VSCodeVim extension](https://marketplace.visualstudio.com/items?itemName=vscodevim.vim)
- [im-select](https://github.com/daipeihust/im-select) - For automatic input method switching

```bash
brew install im-select
```

## Usage

This repository contains three configuration files:

**[`settings.json`](settings.json)**
Copy to `~/Library/Application Support/Code/User/settings.json` (or merge with your existing settings)

**[`.vimrc`](.vimrc)**
Copy to `~/.vimrc`

**[`.vscode/extensions.json`](.vscode/extensions.json)**
Recommends the VSCodeVim extension. This file can be placed in your project root to suggest the extension to other users.

```bash
# Copy settings
cp settings.json ~/Library/Application\ Support/Code/User/settings.json
cp .vimrc ~/.vimrc

# Install required tool
brew install im-select

# Reload VSCode
```

## Configuration Files

### [`settings.json`](settings.json)
VSCode Vim extension settings with two main configurations:

**1. Emacs-style Keybindings (`vim.handleKeys`)**
Preserves macOS's native Ctrl keybindings for cursor movement in Insert Mode:
- `Ctrl+A`/`E` - Beginning/End of line
- `Ctrl+B`/`F` - Backward/Forward one character
- `Ctrl+P`/`N` - Previous/Next line
- `Ctrl+K` - Delete to end of line
- `Ctrl+D` - Delete character

**2. Automatic Input Method Switching (`vim.autoSwitchInputMethod.*`)**
Automatically switches between input methods when changing Vim modes:
- **Normal Mode** → Switches to ABC (English) keyboard
- **Insert Mode** → Restores previous input method (e.g., Japanese)

This prevents accidentally typing Vim commands in Japanese. The configuration uses `im-select` to detect and switch input methods. Note that the path `/opt/homebrew/bin/im-select` is for Apple Silicon Macs; Intel Macs use `/usr/local/bin/im-select`.

### [`.vimrc`](.vimrc)
Custom Vim keybindings designed to avoid Ctrl keys (reserved for Mac/VSCode shortcuts).

**Enhanced Movement:**
- `J` - Move 10 lines down (fast vertical navigation)
- `K` - Move 10 lines up (fast vertical navigation)
- `H` - Move to beginning of line (99 characters left)
- `L` - Move to end of line (99 characters right)

**Mode Switching:**
- `jj` - Exit insert mode (alternative to Esc)

**Visual Mode:**
- `v` - Switch to block visual mode (Ctrl+v alternative)

**Undo/Redo:**
- `U` - Redo (Ctrl+r alternative, since Ctrl is reserved for Mac shortcuts)

## Customization

Feel free to modify the settings to match your preferences:

- **Add/remove key delegations** in `vim.handleKeys`
- **Adjust input method switching** by modifying `vim.autoSwitchInputMethod.*` settings
- **Customize Vim behavior** in the `.vimrc` file

## Notes

- This configuration is designed specifically for macOS
- Emacs-style keybindings work system-wide on macOS, providing consistent cursor movement across all text fields
- The default input method is set to ABC (US English) keyboard layout
