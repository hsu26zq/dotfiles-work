# dotfiles (Work)

Everything is locked in `all.locked`. Only this page and the start script `dotfiles` can be read.

You need one thing: the **Work password**.

## A new Work machine

    sudo dnf install git           # Ubuntu: sudo apt install git
    git clone https://github.com/hsu26zq/dotfiles-work ~/dotfiles
    ~/dotfiles/dotfiles

Type the password, then answer the questions.

## Every day

Nothing. This machine only downloads, every 30 minutes. What you change here stays here. To do more, type `~/dotfiles/dotfiles` and pick a number.

The unlocked files are in `~/.local/share/dotfiles/home`: `shared` (configs), `tools.txt`, `claude` (notes that Claude reads), `machines` (names and addresses for ssh).

## Unlock it by hand, without the program

You need `age` 1.3 or newer: https://github.com/FiloSottile/age/releases

    cd ~/dotfiles
    age -d -o key.txt key.locked                                     # asks for the password
    mkdir open
    age -d -i key.txt all.locked | tar -xz -C open
    rm key.txt

Now everything is in the folder `open`. The configs in `open/shared` go to the same place in your home folder.

## If something is wrong

- `~/dotfiles/dotfiles` shows problems when you open it.
- Your old files are kept in `~/.local/state/dotfiles/backup` and `~/.local/state/dotfiles/replaced`.
- Start again: `mv ~/.local/share/dotfiles ~/old-dotfiles`, then run `~/dotfiles/dotfiles`.
- Take everything off again: `~/dotfiles/dotfiles`, Remove everything.
