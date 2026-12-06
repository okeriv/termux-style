<!-- Links -->
[bmac]: https://www.buymeacoffee.com/adi1090x
[ko-fi]: https://ko-fi.com/adi1090x
[paypal]: https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=U3VK2SSVQWAPN
[patreon]: https://www.patreon.com/adi1090x

**`LAST Updated`** : `August 2023`

> Unmaintained : Due to Termux not working properly on new Android versions and also Termux not getting maintained properly.

---

# Termux Style

<p align="left">
  <img src="https://img.shields.io/badge/Maintained%3F-No-red?style=for-the-badge">
  <img src="https://img.shields.io/github/license/adi1090x/termux-style?style=for-the-badge">
  <img src="https://img.shields.io/github/stars/adi1090x/termux-style?style=for-the-badge">
  <img src="https://img.shields.io/github/forks/adi1090x/termux-style?color=teal&style=for-the-badge">
  <img src="https://img.shields.io/github/issues/adi1090x/termux-style?color=violet&style=for-the-badge">
</p>

Simple script to change color-schemes and fonts for [Termux](https://termux.com) terminal emulator.

![gif](images/main.gif) <br />

> **`termux-style` provides color-schemes and powerline-ready fonts to customize the appearance of the Termux terminal.**

### How to install

Follow the steps below - 

```bash
# Go to home dir - 
cd $HOME

# Clone this repository (use `gh repo clone adi1090x/termux-style` if you want to use the GitHub CLI)- 
git clone https://github.com/adi1090x/termux-style

# Change to termux-style dir -
cd termux-style

# To install it, run -
./install

# And follow the steps, it'll be installed on your system.
```

### Run

Run `termux-style` & select the right option -

```bash
$ termux-style

    ┌──────────────────────────────────────────────────┐
    │░▀█▀░█▀▀░█▀▄░█▄█░█░█░█░█░░░░░█▀▀░▀█▀░█░█░█░░░█▀▀░░│
    │░░█░░█▀▀░█▀▄░█░█░█░█░▄▀▄░▄▄▄░▀▀█░░█░░░█░░█░░░█▀▀░░│
    │░░▀░░▀▀▀░▀░▀░▀░▀░▀▀▀░▀░▀░░░░░▀▀▀░░▀░░░▀░░▀▀▀░▀▀▀░░│
    └──────────────────────────────────────────────────┘
    [*] By- Aditya Shakya // adi1090x

    [C] Colors (181)
    [F] Fonts (50)
    [R] Random
    [V] Live Preview
    [I] Import
    [A] About
    [Q] Quit
    
    [Select Option]: 
```

### Features

+ **181 color-schemes** (dark & light), including Catppuccin, Rosé Pine, Tokyo Night, Kanagawa, Everforest, Nightfox, GitHub, Atom One, Ayu, Monokai Pro, Gruvbox Material, Flexoki, Modus, Iceberg, Melange, Oxocarbon, Vesper, Poimandres, Sonokai, Synthwave, Dracula, Nord, Solarized, and the Base16 suite.
+ **50 monospace fonts**, including Powerline / Nerd Font v3 patched fonts (JetBrainsMono, CascadiaCode, FiraCode, VictorMono, IBM-Plex-Mono, Hack, Iosevka, Meslo, Mononoki, Agave, SpaceMono, Lilex, Cousine, Terminus, 3270, ShareTechMono, BigBlueTerm, ProggyClean, etc.) and modern coding fonts (GeistMono, 0xProto, IntelOneMono, MartianMono, Monaspace Neon/Argon/Xenon/Radon/Krypton, ComicMono, DM-Mono, FragmentMono, B612Mono, etc.).
+ Instant, tear-free adaptive multi-column browsing with live 16-color palette bar, surgical ANSI row patching, and DEC 2026 synchronized frames.
+ Single-key **live preview mode** (`[V]` from the main menu or `v` inside any list) with arrow keys, syntax/font sample card, zero-disk OSC scrubbing on Termux (writes & reloads once on `Enter`), and `Esc` to revert.
+ Multi-token quick filtering (e.g. `base dark`, `gruv dark`), next/previous cycling (`n`/`p`), random switching (`r`), undo history (`u`), and back navigation (`b`/`0`) without exiting.
+ Instant live OSC color preview on Termux (zero-fork theme switching) and direct CLI options for scripting.
+ Import color-schemes from *local file* (with tab completion) or *file URL* (`curl`/`wget`) with format validation.
+ Set colors and fonts in place.

### CLI Shortcuts

```bash
termux-style -c dracula -f FiraCode   # Apply color scheme & font in a single reload
termux-style -c "gruv dark"           # Multi-token fuzzy matching
termux-style -c next                  # Cycle to next/prev color or font (next|prev)
termux-style --random                 # Apply a random color scheme
termux-style --import <path|url>      # Import from local file or http(s) URL
termux-style --list [colors|fonts]    # List available schemes and/or fonts
termux-style --status                 # Show currently active color scheme & font
termux-style --help                   # Show all options
```

### Use Import
```bash
    [Select Option]: I

    [L] Local File    (Enter path to .properties file)
    [I] Internet File (Enter http/https URL)
    [B] Back          (Return to main menu)
    [Q] Quit

    [Select Option]: I

    [Color-scheme URL (Enter to cancel)]: https://raw.githubusercontent.com/adi1090x/termux-style/master/colors/gruvbox-dark.properties

    [*] Downloading...
    [*] Applied imported color: gruvbox-dark
```

+ To import *local file*, enter the full path (e.g. - `/data/data/com.termux/files/home/spiderman.properties`) of the color-scheme.
+ To import *web file*, enter the file url (e.g. - `https://raw.githubusercontent.com/adi1090x/termux-style/master/colors/gruvbox-dark.properties`) of the color-scheme.
<br />

### Previews

|Colorschemes|Fonts|
|--|--|
|![img](images/colors.gif)|![img](images/fonts.gif)|

|Import - URL|Import - Local|
|--|--|
|![img](images/url.gif)|![img](images/local.gif)|

|Install|Uninstall|
|--|--|
|![img](images/install.gif)|![img](images/uninstall.png)|

### FYI
- An `uninstall` script is also added, in case you want to remove this program.
- Again... If you can improve it, sure...
- Have fun!
