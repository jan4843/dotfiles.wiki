# Installation

```sh
mkdir -p ~/.local/src
git clone --bare git@github.com:jan4843/dotfiles.git ~/.local/src/dotfiles.git
alias dotfiles='git --git-dir="$HOME/.local/src/dotfiles.git" --work-tree="$HOME"'
dotfiles config status.showUntrackedFiles no
dotfiles checkout
dotfiles submodule update --init --recursive
```
