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
prefix = "chg"
cmd = """
  read -p 'Set charging limit: ' CHG
  if [ -n "$CHG" ]; then
  /usr/bin/pkexec sh -c "ectool fwchargelimit $CHG";
  fi
"""
with_argument = true
```

## Eject usb drives with fzf

Require udiskie to be installed.

```
[[modules]]
description = "eject devices"
prefix = "ej"
cmd = """
USB_NAME="$(ls /run/media/$USER | fzf --reverse --no-extended --color=gutter:-1 --no-scrollbar --padding 1,3 --prompt 'Eject Device: ')"

[ -z $USB_NAME ] && exit

udiskie-umount --detach "/run/media/$USER/$USB_NAME"
"""
```

## Power menu using fzf

```
[[modules]]
description = "power menu"
prefix = "po"
cmd = """
function launch_prog {
    if [[ -n $1 ]]; then
        case $1 in
            "logout")
	      session=`loginctl session-status | head -n 1 | awk '{print $1}'`
	      loginctl terminate-session $(loginctl session-status | head -n 1 | awk '{print $1}')
              ;;
            "suspend")
              systemctl suspend
              ;;
            "hibernate")
              systemctl hibernate
              ;;
            "reboot")
	      systemctl reboot
              ;;
            "shutdown")
              systemctl poweroff
              ;;
        esac
    else echo 'exit without input...'
    fi
}

launch_prog $(echo -e 'reboot\nshutdown\nlogout\nsuspend\nhibernate' | fzf --reverse --print-query --no-scrollbar --padding 1,3 --color=gutter:-1 --bind 'ctrl-t:execute-silent( setsid st -z 14 -e {q} & exit & )+abort' --prompt 'Power Menu: ' | tail -1)
"""
```

## Tailscaled

```

[[modules]]
description = "connect to tailscale"
prefix = "\u001B[33mtsc\u001B[0m"
#cmd = "$HOME/.config/otter-launcher/scripts/tsc"
cmd = """
entries="start stop" 
selected=$(printf '%s\n' $entries | fzf --reverse --padding 1,3 --prompt 'Tailscale: ' | awk '{print tolower($1)}')

case $selected in
  start)
    /usr/bin/pkexec sh -c "systemctl start tailscaled && tailscale up"
    ;;
  stop)
    /usr/bin/pkexec sh -c "tailscale down && systemctl stop tailscaled"
    ;;
esac

"""
```

## Vpn connection using fzf and nmcli

```
[[modules]]
description = "connect to a vpn"
prefix = "vpn"
cmd = """
selected=$(echo -e "$(nmcli connection show | rg ' vpn | wireguard ' | cut -d ' ' -f 1)" | fzf --reverse --padding 1,3 --prompt 'VPNs: ')
 
if [ "$(nmcli connection show --active | rg "$selected")" ]
  then
    nmcli connection down "$selected"
  else
    nmcli connection up "$selected" --ask
fi
"""
```

## Switch wifi with fzf

```
[[modules]]
description = "switch wifi connection"
prefix = "wifi"
cmd = """
selected=$(echo -e "$(nmcli -f ssid device wifi list | awk '{print $1}' | grep -v SSID)" | fzf --reverse --padding 1,3 --prompt 'Available Networks: ')
 
if [ "$(nmcli connection show --active | rg "$selected")" ]
  then
    nmcli connection down "$selected"
  else
    nmcli connection up "$selected"
fi
"""
```

# Styling Examples

## Default Config File

![Default Config](https://github.com/kuokuo123/otter-launcher/blob/main/assets/default.png)

```
[interface]
header = """
\u001B[32m
░█▀█░▀█▀░▀█▀░█▀▀░█▀█░░░░░█░░░█▀█░█░█░█▀█░█▀▀░█░█
░█░█░░█░░░█░░█▀▀░█▀▄░▀▀▀░█░░░█▀█░█░█░█░█░█░░░█▀█
░▀▀▀░░▀░░░▀░░▀▀▀░▀░▀░░░░░▀▀▀░▀░▀░▀▀▀░▀░▀░▀▀▀░▀░▀
            ————————————————————————\u001B[0m
"""
prompt_prefix = "\u001B[34m \u001B[0m otter-launcher \u001B[34m>\u001B[0m"
list_prefix = "    "
highlighted_prefix = " \u001B[31m > \u001B[0m"
scroll_up_prefix = " \u001B[31m ^ \u001B[0m"
scroll_down_prefix = " \u001B[31m v \u001B[0m"
help_message = ""
place_holder = "type and search..."
suggestion_lines = 3
```

## Two-liner

![One-liner Config](https://github.com/kuokuo123/otter-launcher/blob/main/assets/one-liner.png)

```
[interface]
prompt_prefix = "  \u001B[34m \u001B[0m otter-launcher \u001B[34m> \u001B[0m"
list_prefix = "     "
highlighted_prefix = "  \u001B[31m > \u001B[0m"
scroll_up_prefix = "  \u001B[31m # \u001B[0m"
scroll_down_prefix = "  \u001B[31m # \u001B[0m"
help_message = ""
place_holder = "type and search"
suggestion_lines = 1
```

## Pfetch Integration

![Pfetch Config](https://github.com/kuokuo123/otter-launcher/blob/main/assets/pfetch.png)

```
[interface]
header_cmd = "echo ' '; pfetch"
header_cmd_trimmed_lines = 2
header = """
               \u001B[30m———\u001B[0m\u001B[31m———\u001B[0m\u001B[32m———\u001B[0m\u001B[33m———\u001B[0m\u001B[34m———\u001B[0m\u001B[35m———\u001B[0m\u001B[36m———\u001B[0m\u001B[37m———\u001B[0m
"""
prompt_prefix = " \u001B[34m \u001B[0m otter-launcher \u001B[34m>\u001B[0m"
list_prefix = "    "
highlighted_prefix = "    "
scroll_up_prefix = "    "
scroll_down_prefix = "    "
help_message = ""
place_holder = "type and search..."
suggestion_lines = 1
```

## Fastfetch & Krabby Integration

![Quilava Config](https://github.com/kuokuo123/otter-launcher/blob/main/assets/quilava.png)

```
[interface]
header_cmd = "fastfetch --structure break:colors:break:os:wm:kernel:uptime:packages:memory:datetime:break --key-type icon --logo-type data --logo \"$(krabby name quilava --no-title)\""
header_cmd_trimmed_lines = 1
header = ""
prompt_prefix = " \u001B[34m \u001B[0m otter-launcher \u001B[34m>\u001B[0m"
list_prefix = "    "
highlighted_prefix = "    "
scroll_up_prefix = "    "
scroll_down_prefix = "    "
help_message = ""
place_holder = "type and search..."
suggestion_lines = 1
```

## Chafa & Kitty Integration

![Kitty Config](https://github.com/kuokuo123/otter-launcher/blob/main/assets/kitty.png)

[Image Source: Artist Kat Corrigan & MWMO Stormwater Park](https://www.mwmo.org/learn/visit-us/exhibits/waterways-and-otterways/)

```
[interface]
header_cmd = "chafa --fit-width $HOME/.config/otter-launcher/ascii/waterways_and_otterways.jpg"
prompt_prefix = "  \u001B[34m \u001B[0m otter-launcher \u001B[34m> \u001B[0m"
list_prefix = "     "
highlighted_prefix = "  \u001B[31m > \u001B[0m"
scroll_up_prefix = "  \u001B[31m ^ \u001B[0m"
scroll_down_prefix = "  \u001B[31m v \u001B[0m"
help_message = ""
place_holder = "type and search"
suggestion_lines = 5
```
