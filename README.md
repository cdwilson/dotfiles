---
typora-copy-images-to: ./images
---

# :house: dotfiles

My dotfiles in `$HOME` automatically managed by [chezmoi](https://www.chezmoi.io/).

## :computer: System Setup

### :apple: macOS Setup

![](images/macos_fastfetch.png)

#### Command Line Tools for Xcode Setup

Once you have Xcode installed, open a terminal and run the following to install the required command line developer tools:

```sh
xcode-select --install
```

#### Package Manager Setup

> [!IMPORTANT]
> Homebrew 7.0 dropped support for Intel-based Macs. Use [Homebrew](https://brew.sh/) on Apple Silicon Macs and [MacPorts](https://www.macports.org/) on Intel Macs. Where the instructions below differ, both commands are shown; run the one for your package manager.

##### Homebrew Setup (Apple Silicon)

[Homebrew](https://brew.sh/) is a package manager for macOS that can be used to install packages that aren't included by Apple.

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

##### MacPorts Setup (Intel)

[MacPorts](https://www.macports.org/) is a package manager for macOS that still supports Intel-based Macs. Download and run the macOS package installer for your macOS version from the [MacPorts installation page](https://www.macports.org/install.php), then update the ports tree:

```sh
sudo port selfupdate
```

> [!NOTE]
> The MacPorts installer adds `/opt/local/bin` to `PATH` in `~/.zprofile`, which only affects zsh. [`dot_profile.tmpl`](dot_profile.tmpl) adds MacPorts to `PATH` for bash, so that line is redundant but harmless.

#### Git Setup

Install the latest versions of Git, Git LFS, and GnuPG:

```sh
# Homebrew
brew install git git-lfs gpg

# MacPorts
sudo port install git git-lfs gnupg2
```

#### 1Password Setup

Install the 1Password password manager:

```sh
# Homebrew
brew install --cask 1password
```

There is no MacPorts port for the 1Password app. On Intel Macs, download it from [1password.com](https://1password.com/downloads/mac/).

After installing, go to "Settings…" → "Developer" → "Set Up SSH Agent…" and make sure the SSH agent and CLI are enabled:

![](images/1password_developer_settings_mac.png)

#### 1Password CLI Setup

With [1Password CLI](https://developer.1password.com/docs/cli), you can automate administrative tasks and load secrets straight from your command line and in your scripts.

```sh
# Homebrew
brew install --cask 1password/tap/1password-cli

# MacPorts
sudo port install 1password-cli
```

#### Bash Setup

The older bash 3.2 provided by Apple with macOS is not compatible with modern bash completion (e.g. [bash-completion 2.x](https://github.com/scop/bash-completion) requires bash 4.2+ and [Click](https://click.palletsprojects.com/en/8.0.x/shell-completion/) requires bash 4.4+).  Instead, use a more recent bash + bash completion from your package manager:

```sh
# Homebrew
brew install bash bash-completion@2

# MacPorts
sudo port install bash bash-completion
```

Both install the completion loader at `<prefix>/etc/profile.d/bash_completion.sh`, which [`dot_bashrc.tmpl`](dot_bashrc.tmpl) sources automatically.

In addition, optionally install the [bash language server](https://github.com/bash-lsp/bash-language-server/blob/master/bash-lsp) to enable editor extensions like [Bash IDE](https://marketplace.visualstudio.com/items?itemName=mads-hartmann.bash-ide-vscode) for VSCode.

```sh
# Optional

# Homebrew
brew install bash-language-server

# MacPorts
sudo port install bash-language-server
```

#### Terminal.app Setup

On macOS, if you're using a custom shell installed via Homebrew or MacPorts, remember to configure the shell in your terminal preferences.

1. Change the Command preference to the full path of your shell:

   ![](images/macos_terminal_shell_command.png)

2. Add your shell to `/etc/shells`:

   ```
   # List of acceptable shells for chpass(1).
   # Ftpd will not allow users to connect who are not using
   # one of these shells.

   /bin/bash
   /bin/csh
   /bin/dash
   /bin/ksh
   /bin/sh
   /bin/tcsh
   /bin/zsh
   /opt/homebrew/bin/bash <-- Homebrew bash (Apple Silicon)
   /opt/local/bin/bash    <-- MacPorts bash (Intel)
   ```

3. To use the Terminal.app profile, just double click the [`cdwilson-tomorrow-night.terminal`](macOS/Terminal/cdwilson-tomorrow-night.terminal) file in Finder.

#### dotfiles Setup

Install the dotfiles from this repository using [chezmoi](https://www.chezmoi.io/).

> [!IMPORTANT]
> Make sure to change `cdwilson` to your GitHub username!

```sh
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init cdwilson --apply --ssh
```

#### Starship Setup

[Starship](https://starship.rs) is the minimal, blazing-fast, and infinitely customizable prompt for any shell!

Install starship:

```sh
# Homebrew
brew install starship

# MacPorts
sudo port install starship
```

> [!TIP]
> To [configure Starship](https://starship.rs/config/#prompt), add your changes to [`dot_config/starship.toml`](dot_config/starship.toml).

#### Font Setup

To install the [Monaspace](https://monaspace.githubnext.com/) font and the `Symbols Nerd Font` font from [Nerd Fonts](https://www.nerdfonts.com/#home):

```sh
# Homebrew
brew install --cask font-monaspace
brew install --cask font-symbols-only-nerd-font
```

There are no MacPorts equivalents (the `ttf-nerd-fonts-symbols` port installs into `/opt/local/share/fonts`, which macOS does not scan), so on Intel Macs download the fonts and copy them into `~/Library/Fonts`:

```sh
# MacPorts (manual install)
cd ~/Downloads
curl -sSLO https://github.com/githubnext/monaspace/releases/download/v1.400/monaspace-static-v1.400.zip
unzip -o monaspace-static-v1.400.zip -d monaspace
find monaspace -name '*.otf' -exec cp {} ~/Library/Fonts/ \;

curl -sSLO https://github.com/ryanoasis/nerd-fonts/releases/download/v3.5.1/NerdFontsSymbolsOnly.zip
unzip -o NerdFontsSymbolsOnly.zip -d SymbolsNerdFont
cp SymbolsNerdFont/*.ttf ~/Library/Fonts/
```

> [!NOTE]
> Although Monaspace added nerd fonts in the [`v1.200`](https://github.com/githubnext/monaspace/releases/tag/v1.200) release, it does not contain some of the symbols that the `font-symbols-only-nerd-font` font does. In addition, the nerd fonts bundled with with Monaspace are scaled so they fit within the monospaced "box", resulting in smaller icons.
>
> To avoid these issues, the `Monaspace Neon` font is used (instead of `Monaspace Neon NF` which includes nerd fonts) and `Symbols Nerd Font` is configured as a fallback font which provides the nerd font icons. Terminals that do not provide a fallback font configuration option (e.g. macOS Terminal.app & GNOME Terminal) are configured to use a simplified prompt which does not use nerd fonts.

#### Ghostty Setup

[Ghostty](https://ghostty.org/) is a fast, feature-rich, and cross-platform terminal emulator that uses platform-native UI and GPU acceleration.

```sh
# Homebrew
brew install --cask ghostty
```

There is no MacPorts port for Ghostty. On Intel Macs, download the universal DMG from [ghostty.org](https://ghostty.org/download).

> [!TIP]
> To [configure Ghostty](https://ghostty.org/docs/config), add your changes to [`dot_config/ghostty/config.tmpl`](dot_config/ghostty/config.tmpl). On macOS, the template launches the MacPorts bash when `/opt/local/bin/bash` exists and the Homebrew bash otherwise.

#### Rex Setup

[Rex](https://www.superlogical.com/rex/) is a terminal multiplexer with a native macOS app that renders terminals with Ghostty's engine.

> [!TIP]
> Rex keeps its appearance settings (theme, font, cursor, shell) in the Rex.app preferences rather than in `~/.config/rex/init.lua`, so [`run_after_configure-rex.sh.tmpl`](run_after_configure-rex.sh.tmpl) applies them through Rex's action API to match the Ghostty config above, importing [`cdwilson-tomorrow-night`](dot_config/ghostty/themes/cdwilson-tomorrow-night) as a Rex theme. The script needs Rex.app running with **Remote Control** turned on (Rex > Settings > General); until then `chezmoi apply` prints a reminder and tries again next time.

#### `uv` Setup

[uv](https://github.com/astral-sh/uv) is an extremely fast Python package and project manager, written in Rust.

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### `direnv` Setup

[direnv](https://direnv.net/) lets you easily load and unload environment variables depending on the current directory.

```sh
# Homebrew
brew install direnv

# MacPorts
sudo port install direnv
```

#### `rbenv` Setup

[rbenv](https://github.com/rbenv/rbenv) is a version manager that lets you easily install and switch between multiple versions of Ruby.

1. Install dependencies for building Ruby:

   ```sh
   # Homebrew
   brew install openssl readline

   # MacPorts
   sudo port install openssl readline libyaml
   ```

   > [!NOTE]
   > [ruby-build](https://github.com/rbenv/ruby-build) only auto-detects Homebrew. With MacPorts, point Ruby's configure script at `/opt/local` when installing a Ruby version:
   >
   > ```sh
   > RUBY_CONFIGURE_OPTS="--with-openssl-dir=/opt/local --with-libyaml-dir=/opt/local" rbenv install <version>
   > ```

2. Install `rbenv` using the [Basic GitHub Checkout](https://github.com/rbenv/rbenv#basic-github-checkout) instructions (I'm not using [rbenv-installer](https://github.com/rbenv/rbenv-installer) because I don't want rbenv installed via Homebrew on macOS):

   ```sh
   git clone https://github.com/rbenv/rbenv.git ~/.rbenv
   ```

3. Optionally, try to compile dynamic bash extension to speed up rbenv. Don't worry if it fails; rbenv will still work normally:

   ```sh
   cd ~/.rbenv && src/configure && make -C src
   ```

4. Install [ruby-build](https://github.com/rbenv/ruby-build) plugin that lets you easily install Ruby versions:

   ```sh
   mkdir -p "$(rbenv root)"/plugins
   git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
   ```

5. Verify the state of your rbenv installation:

   ```sh
   curl -fsSL https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-doctor | bash
   ```

#### `eza` Setup

[eza](https://eza.rocks) is a modern, maintained replacement for ls.

```sh
# Homebrew
brew install eza

# MacPorts
sudo port install eza
```

#### `ripgrep` Setup

[ripgrep](https://github.com/BurntSushi/ripgrep) is a line-oriented search tool that recursively searches the current directory for a regex pattern.

```sh
# Homebrew
brew install ripgrep

# MacPorts
sudo port install ripgrep
```

#### `bat` Setup

[bat](https://github.com/sharkdp/bat) is a *cat(1)* clone with syntax highlighting and Git integration.

```sh
# Homebrew
brew install bat

# MacPorts
sudo port install bat bat-extras
```

#### `fzf` Setup

[fzf](https://junegunn.github.io/fzf/) is a general-purpose command-line fuzzy finder.

```sh
# Homebrew
brew install fzf

# MacPorts
sudo port install fzf
```

#### `fastfetch` Setup

[fastfetch](https://github.com/fastfetch-cli/fastfetch) is a maintained, feature-rich and performance oriented, neofetch like system information tool.

```sh
# Homebrew
brew install fastfetch

# MacPorts
sudo port install fastfetch
```

#### `gh` Setup

[GitHub CLI](https://cli.github.com/) brings pull requests, issues, and other GitHub concepts to the terminal.

```sh
# Homebrew
brew install gh

# MacPorts
sudo port install gh
```

Then authenticate with GitHub:

```sh
gh auth login
```

> [!TIP]
> To [configure gh](https://cli.github.com/manual/gh_config), add your changes to [`dot_config/gh/config.yml`](dot_config/gh/config.yml).

------

### :penguin: Ubuntu Linux Setup

![](images/ubuntu_fastfetch.png)

#### `apt` Setup

Update package information from the package repository and install dependencies:

```sh
sudo apt update
sudo apt upgrade
sudo apt install bash bash-completion curl
sudo locale-gen en_US.UTF-8

# Optional: install a GUI desktop on a server image
sudo apt install ubuntu-desktop
sudo apt install gnome-software
```

<!--
#### `keychain` Setup

[Keychain](https://www.funtoo.org/Funtoo:Keychain) helps you to manage SSH and GPG keys in a convenient and secure manner. It acts as a frontend to ssh-agent and ssh-add, but allows you to easily have one long running ssh-agent process per system, rather than the norm of one ssh-agent per login session.

```bash
sudo apt install keychain
```
-->

#### Git Setup

Install the latest version of Git from the package repository:

```sh
sudo apt install git git-lfs gpg
```

#### 1Password Setup

##### 1Password Setup for amd64

```sh
curl -sS https://downloads.1password.com/linux/keys/1password.asc | sudo gpg --dearmor --output /usr/share/keyrings/1password-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/1password-archive-keyring.gpg] https://downloads.1password.com/linux/debian/$(dpkg --print-architecture) stable main" | sudo tee /etc/apt/sources.list.d/1password.list
sudo mkdir -p /etc/debsig/policies/AC2D62742012EA22/
curl -sS https://downloads.1password.com/linux/debian/debsig/1password.pol | sudo tee /etc/debsig/policies/AC2D62742012EA22/1password.pol
sudo mkdir -p /usr/share/debsig/keyrings/AC2D62742012EA22
curl -sS https://downloads.1password.com/linux/keys/1password.asc | sudo gpg --dearmor --output /usr/share/debsig/keyrings/AC2D62742012EA22/debsig.gpg
sudo apt update && sudo apt install 1password
```

##### 1Password Setup for arm64

```sh
cd ~/Downloads
curl -sSO https://downloads.1password.com/linux/tar/stable/aarch64/1password-latest.tar.gz
tar -xf 1password-latest.tar.gz
sudo mkdir -p /opt/1Password
sudo mv 1password-*/* /opt/1Password
sudo /opt/1Password/after-install.sh
cd ~
mkdir ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/config
cd /usr/share/applications/
sudo ln -s /opt/1Password/resources/1password.desktop 1password.desktop
cd /usr/share/icons/hicolor/256x256/apps/
sudo ln -s /opt/1Password/resources/icons/hicolor/256x256/apps/1password.png 1password.png
cd /usr/share/icons/hicolor/32x32/apps/
sudo ln -s /opt/1Password/resources/icons/hicolor/32x32/apps/1password.png 1password.png
cd /usr/share/icons/hicolor/512x512/apps/
sudo ln -s /opt/1Password/resources/icons/hicolor/512x512/apps/1password.png 1password.png
cd /usr/share/icons/hicolor/64x64/apps/
sudo ln -s /opt/1Password/resources/icons/hicolor/64x64/apps/1password.png 1password.png
sudo gtk-update-icon-cache /usr/share/icons/hicolor
```

After installing, go to "Settings…" → "Developer" → "Set Up SSH Agent…" and make sure the SSH agent and CLI are enabled:

![](images/1password_developer_settings_ubuntu.png)

#### 1Password CLI Setup

With [1Password CLI](https://developer.1password.com/docs/cli), you can automate administrative tasks and load secrets straight from your command line and in your scripts.

```sh
curl -sS https://downloads.1password.com/linux/keys/1password.asc | sudo gpg --dearmor --output /usr/share/keyrings/1password-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/1password-archive-keyring.gpg] https://downloads.1password.com/linux/debian/$(dpkg --print-architecture) stable main" | sudo tee /etc/apt/sources.list.d/1password.list

sudo mkdir -p /etc/debsig/policies/AC2D62742012EA22/
curl -sS https://downloads.1password.com/linux/debian/debsig/1password.pol | sudo tee /etc/debsig/policies/AC2D62742012EA22/1password.pol
sudo mkdir -p /usr/share/debsig/keyrings/AC2D62742012EA22
curl -sS https://downloads.1password.com/linux/keys/1password.asc | sudo gpg --dearmor --output /usr/share/debsig/keyrings/AC2D62742012EA22/debsig.gpg

sudo apt update && sudo apt install 1password-cli

op --version
```

#### dotfiles Setup

Install the dotfiles from this repository using [chezmoi](https://www.chezmoi.io/).

> [!IMPORTANT]
> Make sure to change `cdwilson` to your GitHub username!

```sh
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init cdwilson --apply --ssh
```

#### Starship Setup

[Starship](https://starship.rs) is the minimal, blazing-fast, and infinitely customizable prompt for any shell!

Install starship:

```sh
curl -sS https://starship.rs/install.sh | sh
```

> [!TIP]
> To [configure Starship](https://starship.rs/config/#prompt), add your changes to [`dot_config/starship.toml`](dot_config/starship.toml).

#### Font Setup

To install the [Monaspace](https://monaspace.githubnext.com/) font:

```sh
cd ~/Downloads
wget https://github.com/githubnext/monaspace/releases/download/v1.300/monaspace-static-v1.300.zip
mkdir -p ~/.local/share/fonts
rm -rf ~/.local/share/fonts/Monaspace*
mkdir -p ~/.local/share/fonts/Monaspace
unzip monaspace-static-v1.300.zip -d ~/.local/share/fonts/Monaspace/
fc-cache -fv
```

To install the `Symbols Nerd Font` font from [Nerd Fonts](https://www.nerdfonts.com/#home):

```sh
cd ~/Downloads
wget https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/NerdFontsSymbolsOnly.zip
mkdir -p ~/.local/share/fonts
rm -rf ~/.local/share/fonts/SymbolsNerdFont*
mkdir -p ~/.local/share/fonts/SymbolsNerdFont
unzip NerdFontsSymbolsOnly.zip -d ~/.local/share/fonts/SymbolsNerdFont/
fc-cache -fv
```

> [!NOTE]
> Although Monaspace added nerd fonts in the [`v1.200`](https://github.com/githubnext/monaspace/releases/tag/v1.200) release, it does not contain some of the symbols that the `font-symbols-only-nerd-font` font does. In addition, the nerd fonts bundled with with Monaspace are scaled so they fit within the monospaced "box", resulting in smaller icons.
>
> To avoid these issues, the `Monaspace Neon` font is used (instead of `Monaspace Neon NF` which includes nerd fonts) and `Symbols Nerd Font` is configured as a fallback font which provides the nerd font icons. Terminals that do not provide a fallback font configuration option (e.g. macOS Terminal.app & GNOME Terminal) are configured to use a simplified prompt which does not use nerd fonts.

#### GNOME Terminal Setup

1. To use the Monaspace font:

   ![](images/ubuntu_custom_font.png)

2. To use the custom `cdwilson-tomorrow-night` color scheme:

   ```sh
   sudo apt install uuid-runtime
   chezmoi cd
   # a new profile needs to be created in the terminal preferences UI before running the next command, otherwise it will appear to do nothing (it can be deleted afterwards)
   ./Ubuntu/color-scripts/cdwilson-tomorrow-night.sh
   ```

   ![](images/ubuntu_terminal_custom_colors.png)

3. Make sure the "Run command as a login shell" is checked to ensure that `.bash_profile` is sourced:

   ![](images/ubuntu_terminal_login_shell.png)

#### Ghostty Setup

[Ghostty](https://ghostty.org/) is a fast, feature-rich, and cross-platform terminal emulator that uses platform-native UI and GPU acceleration.

```sh
sudo apt install libonig5
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/mkasberg/ghostty-ubuntu/HEAD/install.sh)"
```

> [!TIP]
> To [configure Ghostty](https://ghostty.org/docs/config), add your changes to [`dot_config/ghostty/config.tmpl`](dot_config/ghostty/config.tmpl).

#### `uv` Setup

[uv](https://github.com/astral-sh/uv) is an extremely fast Python package and project manager, written in Rust.

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### `direnv` Setup

[direnv](https://direnv.net/) lets you easily load and unload environment variables depending on the current directory.

```sh
sudo apt install direnv
```

#### `rbenv` Setup

[rbenv](https://github.com/rbenv/rbenv) is a version manager that lets you easily install and switch between multiple versions of Ruby.

1. Install dependencies for building Ruby:

   ```sh
   # Depending on your version of Ubuntu, libgdbm6 won't be available.
   # In that case, try an earlier version such as libgdbm5.
   sudo apt install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm6 libgdbm-dev libdb-dev
   ```

2. Install `rbenv` using the [Basic GitHub Checkout](https://github.com/rbenv/rbenv#basic-github-checkout) instructions (I'm not using [rbenv-installer](https://github.com/rbenv/rbenv-installer) because I don't want rbenv installed via Homebrew on macOS):

   ```sh
   git clone https://github.com/rbenv/rbenv.git ~/.rbenv
   ```

3. Optionally, try to compile dynamic bash extension to speed up rbenv. Don't worry if it fails; rbenv will still work normally:

   ```sh
   cd ~/.rbenv && src/configure && make -C src
   ```

4. Restart the shell to make sure `rbenv` is available

   ```sh
   rbenv --version
   ```

5. Install [ruby-build](https://github.com/rbenv/ruby-build) plugin that lets you easily install Ruby versions:

   ```sh
   mkdir -p "$(rbenv root)"/plugins
   git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
   ```

6. Verify the state of your rbenv installation:

   ```sh
   curl -fsSL https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-doctor | bash
   ```

#### `eza` Setup

[eza](https://eza.rocks) is a modern, maintained replacement for ls.

First make sure you have the `gpg` command, and otherwise install it via:

```sh
sudo apt update
sudo apt install -y gpg
```

Then install `eza` via:

```sh
sudo mkdir -p /etc/apt/keyrings
wget -qO- https://raw.githubusercontent.com/eza-community/eza/main/deb.asc | sudo gpg --dearmor -o /etc/apt/keyrings/gierens.gpg
echo "deb [signed-by=/etc/apt/keyrings/gierens.gpg] http://deb.gierens.de stable main" | sudo tee /etc/apt/sources.list.d/gierens.list
sudo chmod 644 /etc/apt/keyrings/gierens.gpg /etc/apt/sources.list.d/gierens.list
sudo apt update
sudo apt install -y eza
```

#### `ripgrep` Setup

[ripgrep](https://github.com/BurntSushi/ripgrep) is a line-oriented search tool that recursively searches the current directory for a regex pattern.

```sh
sudo apt install ripgrep
```

#### `bat` Setup

[bat](https://github.com/sharkdp/bat) is a *cat(1)* clone with syntax highlighting and Git integration.

```sh
sudo apt install bat
```

> [!IMPORTANT]
>
> Note that the executable may be installed as `batcat` instead of `bat` (due to [a name clash with another package](https://github.com/sharkdp/bat/issues/982)). You can set up a `bat` -> `batcat` symlink or alias to prevent any issues that may come up because of this and to be consistent with other distributions:
>
> ```sh
> mkdir -p ~/.local/bin
> ln -s /usr/bin/batcat ~/.local/bin/bat
> ```

#### `fzf` Setup

[fzf](https://junegunn.github.io/fzf/) is a general-purpose command-line fuzzy finder.

```sh
# Installing via apt currently installs fzf < 0.48.0 which is needed for the --bash option
# sudo apt install fzf

# Instead, install the latest version from GitHub via go install
# TODO: switch back to the apt method once the Ubuntu fzf package is updated >= 0.48.0
sudo apt install golang-go
go install github.com/junegunn/fzf@latest
```

#### `fastfetch` Setup

[fastfetch](https://github.com/fastfetch-cli/fastfetch) is a maintained, feature-rich and performance oriented, neofetch like system information tool.

```sh
sudo add-apt-repository ppa:zhangsongcui3371/fastfetch
sudo apt update
sudo apt install fastfetch
```

#### `gh` Setup

[GitHub CLI](https://cli.github.com/) brings pull requests, issues, and other GitHub concepts to the terminal.

Install it from the [official apt repository](https://github.com/cli/cli/blob/trunk/docs/install_linux.md), since the `gh` package in the Ubuntu archive lags behind upstream releases:

```sh
sudo mkdir -p -m 755 /etc/apt/keyrings
wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null
sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh
```

Then authenticate with GitHub:

```sh
gh auth login
```

> [!TIP]
> To [configure gh](https://cli.github.com/manual/gh_config), add your changes to [`dot_config/gh/config.yml`](dot_config/gh/config.yml).

------

### 🔐 GitHub Commit Verification Setup

This allows git commits made via the GitHub web UI to be verified locally (e.g. `git verify-commit <commit>`:

```sh
curl https://github.com/web-flow.gpg | gpg --import
gpg --edit-key noreply@github.com trust quit # choose option 5 = I trust ultimately
```

------

### :snake: Install python-based tools via `uv`

#### `pre-commit` Setup

[pre-commit](https://pre-commit.com/) is a framework for managing git pre-commit hooks.

```sh
uv tool install pre-commit

# automatically enabling pre-commit on repositories
# https://pre-commit.com/#automatically-enabling-pre-commit-on-repositories
pre-commit init-templatedir ~/.git-template
```

------

## License Information

[![REUSE status](https://api.reuse.software/badge/github.com/cdwilson/dotfiles/)](https://api.reuse.software/info/github.com/cdwilson/dotfiles/)

This repository is compliant with version 3.2 of the [REUSE Specification](https://reuse.software/spec/).

License files are contained in the [LICENSES/](LICENSES/) directory and additional copyright & license information can be found in [REUSE.toml](REUSE.toml).

Install the [reuse tool](https://github.com/fsfe/reuse-tool) and run the following commands for detailed copyright & license information on individual files:

```sh
reuse spdx
```
