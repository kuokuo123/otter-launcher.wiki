Welcome to the otter-launcher wiki!

This wiki currently provides examples of module configuration, and is publicly editable. Feel free to share your config here.

# Module Examples

## Fzf as desktop application launcher

A simple script to open desktop application using fzf and gtk-launch. Not as powerful as [sway-desktop-launcher](https://github.com/Biont/sway-launcher-desktop) though.

```
[[modules]]
description = "launch desktop applications with fzf"
prefix = "app"
cmd = """
desktop_file() {
find /usr/share/applications -name "*.desktop" 2>/dev/null
find /usr/local/share/applications -name "*.desktop" 2>/dev/null
find "$HOME/.local/share/applications" -name "*.desktop" 2>/dev/null
find /var/lib/flatpak/exports/share/applications -name "*.desktop" 2>/dev/null
find "$HOME/.local/share/flatpak/exports/share/applications" -name "*.desktop" 2>/dev/null
}
selected="$(desktop_file | sed 's/.desktop$//g' | sort | fzf -m -d / --with-nth -1 --reverse --padding 1,3 --prompt 'Launch Apps: ')"
[ -z "$selected" ] && exit
echo "$selected" | while read -r line ; do setsid -f gtk-launch "$(basename $line)"; done
"""
```

## Archlinux wiki and packages search

```
[[modules]]
description = "search archwiki"
prefix = "aw"
cmd = "setsid -f xdg-open https://wiki.archlinux.org/index.php?search='{}'"
with_argument = true
url_encode = true

[[modules]]
description = "search for arch packages"
prefix = "pac"
cmd = "setsid -f xdg-open https://archlinux.org/packages/?q='{}'"
with_argument = true
url_encode = true

[[modules]]
description = "search for aur packages"
prefix = "aur"
cmd = "setsid -f xdg-open https://aur.archlinux.org/packages?K='{}'"
with_argument = true
url_encode = true
```

## Find notes with telescope.nvim, and grepping

Change '~/path/to/your/notes/ to the directory of your liking.

```
[[modules]]
description = "find notes with neovim"
prefix = "n"
cmd = "setsid -f $TERM -e nvim -c \":lua require'telescope.builtin'.find_files({ cwd = '~/path/to/your/notes', hidden = false, prompt_tilte = 'Find Notes', default_text = '{}' })\""
with_argument = true

[[modules]]
description = "grep notes with neovim"
prefix = "n"
cmd = "setsid -f $TERMINAL -e nvim -c \":lua require'telescope.builtin'.live_grep({ default_text = '{}' })\""
with_argument = true
```

## Launch cli program in a new terminal

"sh htop" instead of "sh kitty -e htop" to open the program in a new window.

```
[[modules]]
description = "launch program in a new terminal"
prefix = "sh"
cmd = "$TERM -e {}"
with_argument = true
```

## Network manager tui

Open nmtui for a keyboard centric way to configure network.

```
[[modules]]
description = "network manager TUI"
prefix = "nm"
cmd = "setsid -f $TERM -e sh -c 'sleep 0.1 && nmtui'"
```

## Rescan wifi

Rescan wifi using nmcli.

```
[[modules]]
description = "rescan Wifi"
prefix = "resc"
cmd = "nmcli device wifi rescan"
```

## Open files and folders with fzf and fd

```
[[modules]]
description = "open files with fzf"
prefix = "fo"
cmd = "fd --type f | fzf -0 -1 --padding 1,3 | xargs -r setsid -f xdg-open"


[[modules]]
description = "search for directories with yazi"
prefix = "yz"
cmd = "fd --type d | fzf -0 -1 --padding 1,3 -q '{}' | xargs -r setsid -f $TERM -e yazi"
with_argument = true
```

## Youtube and google map

```
[[modules]]
description = "search youtube"
prefix = "yt"
cmd = "setsid -f xdg-open 'https://www.youtube.com/results?search_query={}'"
with_argument = true
url_encode = true

[[modules]]
description = "search google map"
prefix = "gm"
cmd = "setsid -f xdg-open 'https://www.google.com/maps/search/{}'"
with_argument = true
url_encode = true
```

## Set battery charge limit for framework laptops

Require fw-ectool-git in the aur to be installed.

```
[[modules]]
description = "set charge limit for framework laptop"
prefix = "\u001B[33mchg\u001B[0m"
cmd = """
if [[ -n "$1" ]] && [[ "$1" =~ ^-?[0-9]+$ ]]
then
  /usr/bin/pkexec sh -c "ectool fwchargelimit $1";
else
  read -p 'Set charging limit: ' CHG
  if [ -n "$CHG" ]; then
  /usr/bin/pkexec sh -c "ectool fwchargelimit $CHG";
  fi
fi
"""
with_argument = true
```

## Eject usb drives with fzf

Require udiskie to be installed.

```
[[modules]]
description = "eject devices"
prefix = "\u001B[33mej\u001B[0m"
cmd = """
USB_NAME="$(ls /run/media/$USER | fzf --reverse --no-extended --color=gutter:-1 --no-scrollbar --padding 1,3 --prompt 'Eject Device: ')"

[ -z $USB_NAME ] && exit

udiskie-umount --detach "/run/media/$USER/$USB_NAME"
"""
```