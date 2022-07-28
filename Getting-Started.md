a out of the box nvim configuration for frontend development.

## Installation

```bash
# Move to .config directory
cd ~/.config
# Back up our current config (Recommended)
cp -r nvim nvim.backup
# Clone repository
git clone https://github.com/pauchiner/chiner.nvim ~/.config/nvim
```

Or [download the repository](https://github.com/pauchiner/chiner.nvim/archive/refs/heads/main.zip) and copy the folder on your config directory.

## Installing the plugin manager

This neovim config uses [vim-plug](https://github.com/junegunn/vim-plug) as plugin manager.

### Why doesn't work ⁉️
By default when you run the configuration for the first time, vim-plug is autoloaded.
If you have any problem see the [vim-plug installation guide](https://github.com/junegunn/vim-plug#installation).

# Usage

## Keybindings

### Basic key binds

|                 |               |
|-----------------|---------------|
| Leader Key      |      `;`      |
| Escape Key      |`<leader> ;`   |

### Buffers

|  Function       |  keybind      |
|-----------------|---------------|
| Buffer Next     |`<tab>`        |
| Buffer Previous |`<Shift> <tab>`|

### Browser

|  Function       |  keybind      |
|-----------------|---------------|
| Toggle Nerdtree | `<leader> l`  |


To see all check [maps.vim](https://github.com/pauchiner/chiner.nvim/blob/main/maps.vim).

