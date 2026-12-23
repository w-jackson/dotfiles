# dotfiles

A place for my shared config managed with [GNU Stow](https://www.gnu.org/software/stow).

## Usage

Each app gets it's own package folder.

```text
zsh -> ~/dotfiles/zsh
git -> ~/dotfiles/git
...
```

The package folder for an app should mirror the structure its config would normally take in the home directory. This means making a `.config/<app-name>` folder in most cases.

```text
~/.zshrc -> ~/dotfiles/zsh/.zshrc
~/.config/git/config -> ~/dotfiles/git/.config/git/config
...
```

To update the symlink for a single app (from `~/dotfiles`):

```bash 
stow <app-name>
```

To update all symlinks (from `~/dotfiles`):

```bash
stow */
```
## Git

To use the shared git configuration without issues follow these guidelines:

* Tracked repositories should go in either `Code/personal` or `Code/work`
* Use SSH instead of HTTPS
* Create a separate `dotfiles/git/.config/git/work` configuration file on work machines

