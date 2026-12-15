# Installation

The Hotoe CLI is a single file. Download it from the [Releases page](https://github.com/KartofellFirst/Hotoe/releases), put in your `PATH` and you are done.

Requirements: 
- only python 3.11 or newer with pip

## Linux / macOS

After the download is complete

1. Put the file in `~/.local/bin` and make it executable. (If you dont understand, just run the commands below)

```sh
mkdir -p ~/.local/bin
mv ~/Downloads/hotoe ~/.local/bin/hotoe
chmod +x ~/.local/bin/hotoe
```

2. Make sure `~/.local/bin` is in your `PATH` (many Linux distros add it automatically, macOS does not):

```sh
# bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc

# zsh (default on macOS)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc

# fish
fish_add_path ~/.local/bin
```

Restart your terminal, then check:

```sh
which hotoe && hotoe version
```

Or you can always call it directly with: `~/.local/bin/hotoe <command>` (useful when running as root on autostart)

Done.

## Windows

1. Put the downloaded file somewhere accessible, for example `C:\hotoe\hotoe`.

2. Run it with Python:

```bat
python "C:\hotoe\hotoe" <command>
```

### or 

To call it as just `hotoe`, after locating the file in `C:\hotoe\hotoe` create `C:\bin\hotoe.cmd`:

```bat
@python "C:\hotoe\hotoe" %*
```

and add `C:\bin` to your `PATH`. Now 

```bat
hotoe <command>
```

works everywhere

Done.
