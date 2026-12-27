# Ubuntu dotfiles

Personal settings for Zsh, tmux, Neovim, mintty and [JupyterLab](jupyter-lab/README.md).

Back up existing settings and copy only the files you need. Start by testing the minimal tmux configuration from the repository root in a separate server.

```sh
tmux -L dotfiles-demo -f "$PWD/CDB.tmux.conf" new-session
```

- [Full tmux configuration](.tmux.conf) uses TPM and `xsel`. Older mouse options may need updating.
- [Zsh](.zshrc) depends on local paths and plugins. Adjust them before sourcing it.
- [Neovim](nvim/) belongs in `~/.config/nvim/`. First launch can download plugins.

[Plugin setup and optional Ubuntu settings](docs/README-details.md)
