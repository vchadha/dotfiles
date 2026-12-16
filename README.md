# dotfiles

My shell and app configs for my machines. Each top-level folder is a Stow
*package*: `common/` holds settings shared by every machine, and each machine
adds packages for its OS and hardware. `install.sh` symlinks them into `~/`
with [GNU Stow](https://www.gnu.org/software/stow/).

These are set up for my machines. To use them yourself, fork the repo and
[add your own profile](#adding-a-machine).

## Layout

| Package | Goes on | Contains |
|---|---|---|
| `common/` | every machine | shell, vim, tmux |
| `macos/` | every Mac | Homebrew, dev toolchains |
| `arch/` | every Arch machine | sway desktop |
| `host-thinkpad/` | my ThinkPad | touchpad, media apps |
| `host-macbookpro-home/` | my personal MacBook Pro | game dev tools |

`profiles/` lists which packages each machine gets. Files in each package are
linked to the same path under `~`, so `common/.vimrc` becomes `~/.vimrc`. The
wiki's [Features](https://github.com/vchadha/dotfiles/wiki/Features) page lists
what each package sets up.

`hooks/pre-commit` blocks common credential files, private keys, and AWS, GitHub
and Anthropic tokens. It won't catch other secrets, such as passwords.
`install.sh` turns it on.

## Requirements

- **macOS**: install [Homebrew](https://brew.sh), which also sets up git, then
  `brew install stow tmux`
- **Arch**: `sudo pacman -S git stow zsh vim tmux ttf-nerd-fonts-symbols`. The
  last one is the icon font Waybar and rofi ask for by name.
- **zsh as your login shell**: already the default on macOS. On Arch,
  `chsh -s /usr/bin/zsh`
- **A [Nerd Font](https://www.nerdfonts.com)** set in your terminal, for the
  icons in vim and tmux's status bar

`install.sh` links config; it doesn't install apps. Config for an app you
don't have is linked but never read, and shell setup for a missing tool (nvm,
uv, Colima, …) is skipped. The wiki's
[Arch Setup](https://github.com/vchadha/dotfiles/wiki/Arch-Setup) page lists what
to install for the Arch desktop.

## Install

Clone the repo anywhere and install your machine's profile
(`./install.sh --help` lists them). On a Mac with nothing extra, that's
`macbookpro-work`:

```sh
git clone https://github.com/vchadha/dotfiles ~/Developer/dotfiles
cd ~/Developer/dotfiles
./install.sh <profile>
```

Open a new terminal to load the new config.

### Flags

Stow won't overwrite real files. If any file `install.sh` wants to link already
exists, it lists the conflicts and changes nothing. Rerun with a flag to
resolve them:

| Flag | What it does | Use it when |
|---|---|---|
| `--backup` | Moves existing files to `~/.dotfiles-backup/<timestamp>/`, then links | The existing files can go |
| `--adopt` | Moves existing files *into the repo*, then links. Review with `git diff` | The machine has edits worth keeping |

`--adopt` needs a clean working tree, because git is how you undo it. Then
`git add -p` keeps the changes you want and `git restore -p` drops the rest.

### Uninstall

From the repo, remove the links, then copy back a backup if you made one:

```sh
stow -D $(cat profiles/<profile>)
cp -R ~/.dotfiles-backup/<timestamp>/. ~
```

## Where settings go

Shell config loads in layers, most general first: `common`, then `os/`,
`host/` and `local/`.

- **`os/`** comes from `macos/` or `arch/`: things true of every machine of that kind.
- **`host/`** comes from `host-<machine>/`: things only that machine has.
- **`local/`** is **never tracked**: secrets and one-off tweaks.

Each layer has two files, in `~/.shell/` for `common` and `~/.shell/<layer>/`
for the rest (zsh-only bits go in `~/.zsh/` the same way):

- **`env`**: environment variables and `PATH`. `sh`, bash and zsh all read it, so
  it must be plain `sh` and print nothing.
- **`interactive`**: aliases, functions, completions, slow tool setup.
  Terminals only.

Which file to use:

- A token goes in `local/env` if scripts need it, or `local/interactive` if only
  your terminal does.
- Cron jobs don't load `env`. Source `~/.shell/env` in them.
- Override zsh-only settings, like the `ll` alias, in `~/.zsh/local/`. zsh loads
  it last.

The `local` folders don't exist until you make them. For example, to change the
editor on one machine:

```sh
mkdir -p ~/.shell/local
echo 'export EDITOR=nano' >> ~/.shell/local/env
```

## Making changes

Installed files are symlinks into this repo, so editing `~/.zshrc` *is* editing
`common/.zshrc`. `dots` runs git in the repo from anywhere, and
`dots install` runs `install.sh` (same flags):

```sh
dots status
dots diff
dots commit -am "..."
dots pull && dots install <profile>   # get upstream changes
```

Re-running `dots install` links new files and removes links to deleted ones.
Two things to know first:

- It resets any plugin you've updated but not committed, so commit those first.
- It doesn't clean up after a deleted *folder*. The links stay behind, broken,
  and you delete them by hand. `find -L ~/.vim/pack -type l` lists the broken
  links in a folder.

If a change affects something the [wiki](https://github.com/vchadha/dotfiles/wiki)
describes, update it too.

There are two ways a change can bypass git:

- **An app creates a new config file.** It's a real file in `~`, not in the
  repo. To track it, move it into the right package and re-run the install:

  ```sh
  mkdir -p ~/Developer/dotfiles/common/.config/foo
  mv ~/.config/foo/new.conf ~/Developer/dotfiles/common/.config/foo/
  dots install <profile>
  dots add common/.config/foo
  ```

- **A program replaces a symlink with a regular file.** This happens with
  programs that save by writing a new file and renaming it over the old one.
  From then on, edits to that file stop reaching the repo.

  To find these, re-run `dots install <profile>`. It reports each one as a
  conflict and changes nothing. Then `dots install --adopt <profile>` moves the
  files back into the repo, and `dots diff` shows what changed.

### Installers that edit your shell config

nvm, bun, opam and the like add lines to `~/.zshrc`, which is `common/.zshrc`
in this repo, so every machine would get them. They show up in `dots status`.
Move them into the right layer's file (see [Where settings go](#where-settings-go)),
e.g. `macos/.shell/os/env` or `~/.shell/local/interactive`.

## Adding a machine

1. Add `profiles/<name>`, listing the packages the machine gets on one line:

   ```sh
   $ cat profiles/macbookpro-home
   common macos host-macbookpro-home
   ```

2. If the machine needs something no other machine does, add a
   `host-<name>/` package and list it in the profile.
3. If it runs a new OS (e.g. Debian), add an `<os>/` package with
   `.shell/os/{env,interactive}` and `.tmux.clipboard.conf` (tmux won't load its
   config cleanly without it). Add the OS to the check at the top of
   `tests/test-startup.sh` too.
4. Add any new package to the [Layout](#layout) table and the wiki's Features page.

Two packages in one profile can't contain the same file; Stow refuses to
install it. That also stops `macos` and `arch` from going in one profile.

## Tests

```sh
tests/run.sh
```

Run it before pushing; it takes about 15 seconds. The tests use throwaway
home folders, so your own is never touched. Each suite in `tests/` says at the
top what it checks, and also runs on its own.

The tests need `git`, `stow`, `zsh` and `python3`. If `dash`, `vim` or `tmux`
is missing, its checks are skipped and listed as skipped. Only the profiles for
the OS you're on get the startup checks.

## Credits

Inspired by and stolen from many creative and amazing people whose names will
one day be listed here. Borrowed files:

- `common/.zsh/plugins/sudo/` is from [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh)
- `arch/.config/waybar/modules/mediaplayer.py` is from [Waybar](https://github.com/Alexays/Waybar)

Both are MIT-licensed; the licences are in `LICENSES/`.
