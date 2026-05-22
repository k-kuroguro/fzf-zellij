# fzf-zellij

> [!IMPORTANT]
> **Deprecated:** fzf now officially supports Zellij, so this script is no longer needed. See [junegunn/fzf#4145](https://github.com/junegunn/fzf/pull/4145).

**fzf-zellij** starts [fzf](https://github.com/junegunn/fzf) inside a [Zellij](https://zellij.dev) floating pane in Zellij.
It’s inspired by and based on [fzf-tmux](https://github.com/junegunn/fzf/blob/master/bin/fzf-tmux).

![demo](assets/demo.gif)

## Installation

Download `bin/fzf-zellij` and place it somewhere in your `$PATH`, for example:

```sh
curl -L https://raw.githubusercontent.com/k-kuroguro/fzf-zellij/refs/heads/main/bin/fzf-zellij -o ~/.local/bin/fzf-zellij
chmod +x ~/.local/bin/fzf-zellij
```

To make your fzf key bindings (e.g. ctrl-r, ctrl-t) open in a Zellij floating pane,
you can override the fzf command by adding this to your `.bashrc` or `.zshrc`:

```sh
fzf() {
   case "$1" in
      --bash|--zsh|--fish|--version|-h|--help|--man)
         command fzf "$@"
         ;;
      *)
         fzf-zellij "$@"
         ;;
   esac
}
```

When running outside Zellij, it will automatically fall back to the normal fzf,
so you don’t need to worry about compatibility.

## Usage

```sh
$ fzf-zellij [FZF OPTIONS]
```

### Environment Variables

You can customize the floating pane’s behavior with environment variables.
Each variable corresponds to the same option as in `zellij run`.

| Variable          | Description                                |
| ----------------- | ------------------------------------------ |
| FZF_ZELLIJ_HEIGHT | Pane height (integer or percentage)        |
| FZF_ZELLIJ_WIDTH  | Pane width (integer or percentage)         |
| FZF_ZELLIJ_X      | X coordinate (integer or percentage)       |
| FZF_ZELLIJ_Y      | Y coordinate (integer or percentage)       |
| FZF_ZELLIJ_NAME   | Pane name (default: fzf)                   |
| FZF_ZELLIJ_PINNED | Whether the pane is pinned (default: true) |

## Test

This script was tested with the following versions:

```sh
$ bash --version
GNU bash, version 5.2.21(1)-release (x86_64-pc-linux-gnu)
Copyright (C) 2022 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>

This is free software; you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

$ zsh --version
zsh 5.9 (x86_64-ubuntu-linux-gnu)

$ zellij --version
zellij 0.43.1

$ fzf --version
0.65.2 (416aff86)
```

Note: This script has not yet been tested with Fish shell.
