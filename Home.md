Welcome to the otter-launcher wiki!

This wiki provides examples of module configuration, and is publicly editable. Feel free to share your config here.

# Module Examples

## Fzf as desktop application launcher

A simple script to open desktop apps using fzf and gtk-launch. Not as powerful as [sway-desktop-launcher](https://github.com/Biont/sway-launcher-desktop) an [fsel](https://github.com/Mjoyufull/fsel) though.

```
[[modules]]
description = "desktop programs"
prefix = "app"
cmd = """
desktop_file() {
find /usr/share/applications -name "*.desktop" 2>/dev/null
find /usr/local/share/applications -name "*.desktop" 2>/dev/null
find "$HOME/.local/share/applications" -name "*.desktop" 2>/dev/null
find /var/lib/flatpak/exports/share/applications -name "*.desktop" 2>/dev/null
find "$HOME/.local/share/flatpak/exports/share/applications" -name "*.desktop" 2>/dev/null
}
selected="$(desktop_file | sed 's/.desktop$//g' | sort | fzf --padding 1,3 --info-command 'echo -e " desktop apps ($FZF_POS/$FZF_TOTAL_COUNT)"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ' -m -d / --with-nth -1 )"
[ -z "$selected" ] && exit
echo "$selected" | while read -r line ; do setsid -f gtk-launch "$(basename $line)"; done
"""

```

## Arch wiki and package searching

```
[[modules]]
description = "search archwiki"
prefix = "aw"
cmd = "xdg-open https://wiki.archlinux.org/index.php?search='{}'"
with_argument = true
url_encode = true
unbind_proc = true

[[modules]]
description = "search packages"
prefix = "pac"
cmd = "xdg-open https://archlinux.org/packages/?q='{}'"
with_argument = true
url_encode = true
unbind_proc = true

[[modules]]
description = "search the AUR"
prefix = "aur"
cmd = "xdg-open https://aur.archlinux.org/packages?K='{}'"
with_argument = true
url_encode = true
unbind_proc = true
```

## Find text with snacks.nvim, and grepping

```
[[modules]]
description = "find notes with neovim"
prefix = "n"
cmd = "$(printf $TERM | sed 's/xterm-//g') -e nvim -c \":lua Snacks.picker.smart( { pattern = '{}' } )\""
with_argument = true
unbind_proc = true

[[modules]]
description = "grep notes with neovim"
prefix = "ng"
cmd = "$(printf $TERM | sed 's/xterm-//g') -e nvim -c \":lua Snacks.picker.grep( { search = '{}', live = true } )\""
with_argument = true
unbind_proc = true

```

## Launch program in a new terminal

"sh htop" instead of "sh kitty -e htop" to open the program in a new window.

```
[[modules]]
description = "shell commands"
prefix = "sh"
cmd = "$(printf $TERM | sed 's/xterm-//g') -e sh -c \"{}\""
with_argument = true
unbind_proc = true
```

## Network manager tui

Open nmtui to configure networking.

```
[[modules]]
description = "network manager TUI"
prefix = "nm"
cmd = "$(printf $TERM | sed 's/xterm-//g') --class nmtui -e nmtui"
unbind_proc = true
```

## Rescan wifi

Rescan wifi using nmcli.

```
[[modules]]
description = "rescan Wifi"
prefix = "resc"
cmd = "nmcli device wifi rescan"
```

## Search for files and folders

```
[[modules]]
description = "open files (fzf)"
prefix = "fo"
cmd = """
find $HOME -type f -not -path '*/.cache/*' 2>/dev/null | fzf --padding 1,3 --info-command 'printf " files ($FZF_POS/$FZF_TOTAL_COUNT)"' --cycle --gutter ' ' --pointer ' ▌' --color 'bg+:-1,pointer:1,info:8,separator:8,scrollbar:0' --prompt '  ' | setsid -f xargs -r -I [] xdg-open '[]'
"""

[[modules]]
description = "open dirs (yazi)"
prefix = "yz"
cmd = """
find $HOME -type d -not -path '*/.cache/*' 2>/dev/null | fzf --padding 1,3 --info-command 'printf " directories ($FZF_POS/$FZF_TOTAL_COUNT)"' --cycle --gutter ' ' --pointer ' ▌' --color 'bg+:-1,pointer:1,info:8,separator:8,scrollbar:0' --prompt '  ' | xargs -r -I [] setsid -f "$(echo $TERM | sed 's/xterm-//g')" -e yazi '[]'
"""

```

## Youtube and google map

```
[[modules]]
description = "search youtube"
prefix = "yt"
cmd = "xdg-open 'https://www.youtube.com/results?search_query={}'"
with_argument = true
url_encode = true
unbind_proc = true

[[modules]]
description = "search google map"
prefix = "gm"
cmd = "xdg-open 'https://www.google.com/maps/search/{}'"
with_argument = true
url_encode = true
unbind_proc = true
```

## Battery charge limit for framework laptops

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

## Eject usb drives

Require udiskie to be installed.

```
[[modules]]
description = "eject devices"
prefix = "ej"
cmd = """
USB_NAME="$(ls /run/media/$USER | fzf --no-extended --color=gutter:-1 --no-scrollbar --padding 1,3 --prompt 'Eject Device: ')"

[ -z $USB_NAME ] && exit

udiskie-umount --detach "/run/media/$USER/$USB_NAME"
"""
```

## Power menu

```
[[modules]]
description = "power menu (fzf)"
prefix = "po"
cmd = """
function power {
if [[ -n $1 ]]; then
case $1 in
"logout") session=`loginctl session-status | head -n 1 | awk '{print $1}'`; loginctl terminate-session $session ;;
"suspend") systemctl suspend ;;
"hibernate") systemctl hibernate ;;
"reboot") systemctl reboot ;;
"shutdown") systemctl poweroff ;;
esac fi }
power $(echo -e 'reboot\nshutdown\nlogout\nsuspend\nhibernate' | fzf --padding 1,2 --info-command 'printf " power menu ($FZF_POS/$FZF_TOTAL_COUNT)"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ' | tail -1)
"""
```

## Tailscaled

```
[[modules]]
description = "connect to tailscale"
prefix = "\u001B[33mtsc\u001B[0m"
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

## Vpn connection

```
[[modules]]
description = "connect to a vpn"
prefix = "vpn"
cmd = """
selected=$(nmcli connection show | rg ' vpn | wireguard ' | cut -d ' ' -f 1 | fzf --padding 1,2 --info-command 'printf " vpn"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ')
 
if [ -n "$selected" ]; then
  if [ "$(nmcli connection show --active | rg "$selected")" ];
    then
      nmcli connection down "$selected" > /dev/null 2>&1
    else
      nmcli connection up "$selected" --ask
  fi
fi
"""
```

## Switch wifi connection

```
[[modules]]
description = "switch wifi connection"
prefix = "wifi"
cmd = """
selected=$(echo -e "$(nmcli -f ssid device wifi list | gawk '{print $1}' | grep -v SSID | sort | uniq)" | fzf --padding 1,2 --info-command 'printf " wifi"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ')
 
if [ "$(nmcli connection show --active | rg "$selected")" ]
  then
    nmcli connection down "$selected"
  else
    nmcli connection up "$selected"
fi

"""
```

## Color picker

Show the hex or srgb code of a clicked point on the screen, using slurp, grim, magick, rg, and fzf.

```
[[modules]]
description = "color picker"
prefix = "cp"
cmd = """
selected=$(echo -e 'hex\nrgb' | fzf --padding 1,2 --info-command 'echo -e " color picker"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ')

swaymsg [app_id="otter-launcher"] move scratchpad

case $selected in
  hex )
    position="$(slurp -p)"
    color="$(grim -g "$position" -t ppm - | magick - txt:- | rg '#\w.' | cut -d ' ' -f 4 )"

    [ -z $color ] && exit

    notify-send "Color Picked" "$color"
    wl-copy "$color"
    ;;
  rgb )
    position="$(slurp -p)"
    color="$(grim -g "$position" -t ppm - | magick - txt:- | rg '#\w.' | cut -d ' ' -f 6 )"

    [ -z $color ] && exit

    notify-send "Color Picked" "$color"
    wl-copy "$color"
    ;;
esac
"""
```

## ChatGPT web interface

Open ChatGPT in browser and paste into the input field the texts typed in otter-launcher. Jq is required.

```
[[modules]]
description = "ChatGPT"
prefix = "gpt"
with_argument = true
unbind_proc = true
cmd = """
function chat {
  xdg-open "https://chat.openai.com/?temporary-chat=true&prompt="$(jq -rn --arg x "$*" '$x|@uri')""
}

chat "{}"
"""
```

## KeepassXC & gpg integration

You must have known how to modify this script if you're considering keepassxc-cli... so explination saved.

```
[[modules]]
description = "keepassxc"
prefix = "kee"
cmd = """

KPDB="$HOME/your/path/to/keepassxc/database"
KPPW="$(gpg -dq $HOME/your/gpg/decryption)"

export KPPW=${KPPW}
export KPDB=${KPDB}

KPVALUE=$(echo "${KPPW}" | keepassxc-cli ls --recursive --flatten "${KPDB}" 2>/dev/null | fzf --padding 1,2 --info-command 'printf " keepassxc-cli"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ' --no-extended )


if [[ -n "$KPVALUE" ]]; then
  case "$(echo -e "pass\npass+totp\naccount\nall-three\nnotes" | fzf --padding 1,2 --info-command 'printf " keepassxc-cli"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ' --no-extended)" in
    "pass")
      printf "\ndecrypting...\n"
      echo "${KPPW}" | keepassxc-cli clip "${KPDB}" "${KPVALUE}" 0 2> /dev/null
      ;;
    "pass+totp")
      printf "\ndecrypting...\n"
      echo "${KPPW}" | keepassxc-cli clip --totp "${KPDB}" "${KPVALUE}" 0 2> /dev/null
      echo "${KPPW}" | keepassxc-cli clip "${KPDB}" "${KPVALUE}" 0 2> /dev/null
      ;;
    "account")
      printf "\ndecrypting...\n"
      echo "${KPPW}" | keepassxc-cli clip "${KPDB}" "${KPVALUE}" -a username 0 2> /dev/null
      ;;
    "all-three")
      printf "\ndecrypting...\n"
      echo "${KPPW}" | keepassxc-cli clip "${KPDB}" "${KPVALUE}" -a username 0 2> /dev/null
      echo "${KPPW}" | keepassxc-cli clip --totp "${KPDB}" "${KPVALUE}" 0 2> /dev/null
      echo "${KPPW}" | keepassxc-cli clip "${KPDB}" "${KPVALUE}" 0 2> /dev/null
      ;;
    "notes")
      printf "\ndecrypting...\n"
      echo "${KPPW}" | keepassxc-cli clip "${KPDB}" "${KPVALUE}" -a notes 0 2> /dev/null
      ;;
  esac
fi
"""
```

## Switch power profiles with tuned-ppd

```
[[modules]]
description = "power profile setting"
prefix = "ppd"
cmd = """
profile="$( tuned-adm list | grep -v 'Current active profile:' | grep -v 'Available profiles:' | awk '{print $2}' | fzf --padding 1,2 --info-command 'echo -e " power profiles"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ' -0 -1 )"

if [[ -n $profile ]]; then
  tuned-adm profile "$profile"
  notify-send "tuned-ppd" "$profile"
fi
"""
```

## Start printer/CUPS service

If you have cups set up and don't want it to be always active.

```
[[modules]]
description = "cups printer service"
prefix = "prt"
cmd = """
entries="start stop" 
selected=$(printf '%s\n' $entries | fzf --padding 1,2 --info-command 'printf " cups"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ' | gawk '{print tolower($1)}')
 
case $selected in
  start)
      /usr/bin/pkexec sh -c "systemctl start cups"
      ;;
  stop)
      /usr/bin/pkexec sh -c "systemctl stop cups";
    ;;
esac
"""
```

## Niri window switcher

Working with niri wm, using jq and fzf.

```
[[modules]]
description = "niri window switcher"
prefix = "sw"
cmd = """
niri msg -j windows | 
  jq -r '.[] | ((.id |tostring) + " [" + (.app_id)) + "] " + (.title)' | 
	#rg [[:alpha:]] | rg -v otter-launcher |
	rg [[:alpha:]] |
	fzf --padding 1,2 --info-command 'printf " windows"' --cycle --gutter " " --pointer " ▌" --color "bg+:-1,pointer:1,info:8,separator:8,scrollbar:0" --prompt '  ' | { 
		read -r id name 
		if [ -n "$id" ]; then
		  niri msg action focus-window --id $id
		fi
	}
"""
```
