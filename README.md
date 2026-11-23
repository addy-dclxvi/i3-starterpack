# i3-starterpack

*Initial commit: March 10, 2018*

## Introduction

A simple guide (and sample configuration) for installing **i3** along with its essential packages and giving them a bit of eye candy—or at least keeping them from looking bare-bones.

The configuration in this repository is minimal, straightforward, and easy to understand without sacrificing usability. It contains only about 140 lines of i3 configuration—mostly stock, with no custom scripts, custom packages, or patches. In fact, this is my daily driver i3 setup. Everything here relies only on packages available in the official repositories of most Linux distributions, so you won't need the AUR, PPAs, `xbps-src`, or `sudo make install`.

I use Debian with the stock `i3` metapackage (which pulls in `i3-wm`, `i3bar`, `i3status`, `i3lock`, `i3-sensible-terminal`, and `i3-dmenu-desktop`), which is why I named this repository *i3-starterpack*. Accordingly, the installation commands and package names below are written for Debian.

## Preview

![clean](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/master/preview/clean.png)

**Clean** — No open applications; only `i3bar` is visible.

![dmenu](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/master/preview/launcher.png)

**dmenu** — Application launcher (`i3-dmenu-desktop`), which filters for desktop applications as a minimal Start menu replacement.

![monocle](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/master/preview/monocle.png)

**Single Window** — Writing this guide in Vim inside URxvt. When only one window is open, gaps and borders disappear automatically.

![splitscreen](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/master/preview/split.png)

**Splitscreen** — `cmus` music player open on the right. When two or more windows are open, they are separated by gaps and borders.

![floating](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/master/preview/floating.png)

**Floating** — Floating windows, just to show off the layout.

![lockscreen](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/master/preview/lockscreen.png)

**Lockscreen** — Locked using `i3lock`.

## Disclaimer

I'm not a pro—I only started learning Linux a couple of years ago, and I don't work in IT. Because of that, there may still be a few rough edges or mistakes in this guide. Feel free to open an issue or pull request if you spot anything!

## Why i3?

i3 is arguably the easiest tiling window manager to learn and configure. It has thorough, well-written documentation complete with example commands and troubleshooting tips, and its community is large enough that you can easily find inspiration and customization examples.

If you're looking to get into Linux desktop customization, I really recommend starting with i3. Once you feel comfortable with how tiling window managers work, you can always branch out to more complex ones later. i3 was my very first tiling window manager, by the way :relaxed:

## Requirements

- **A working Desktop Environment or Window Manager** (which you likely already have). This ensures essential components like Xorg, a display manager, an audio mixer, and NetworkManager are already set up.
  - *Tip:* Starting from **Xfce** works especially well. It is lightweight, and you can reuse helpful components like its file manager, text editor, power manager, clipboard manager (`clipman`), task manager, or settings daemon.
- **Willingness to learn and patience**, plus a bit of resourcefulness with search engines when troubleshooting.
- **Persistence**—don't give up too easily!
- **Some great music** to keep you company.
- **A cup of coffee** :coffee:

## Installation

1. **Install i3**

   ```bash
   sudo apt install i3
   ```

   This metapackage installs `i3-wm`, `dunst`, `i3lock`, `i3status`, and `suckless-tools`. If any of those aren't installed automatically, install them explicitly:

   ```bash
   sudo apt install i3-wm dunst i3lock i3status suckless-tools
   ```

2. **Install recommended utilities**

   ```bash
   sudo apt install hsetroot rxvt-unicode xsel lxappearance scrot
   ```

3. **Install optional terminal apps and shell**

   I use **cmus** (music player), **Ranger** (file manager), **Vim** (text editor), and **Fish** (interactive shell), and I've included my configurations for them in this repository. If you'd like to use them as well:

   ```bash
   sudo apt install cmus ranger vim fish
   ```

   To set Fish as your default login shell, run:

   ```bash
   chsh -s /usr/bin/fish
   ```

   *(Or run `sudo chsh -s /usr/bin/fish <username>` with your own username.)* The change takes effect on your next login. If you'd like to read more about Fish, I wrote a short guide [here](https://addy-dclxvi.github.io/post/fish-shell/).

## What the Additional Packages Do

- **hsetroot** — Sets your desktop wallpaper (i3 does not manage wallpapers on its own).
- **URxvt (`rxvt-unicode`)** — A lightweight terminal emulator automatically detected by `i3-sensible-terminal`.
- **xsel** — Provides access to the X clipboard so copy-paste works smoothly in URxvt (`Alt + C` to copy, `Alt + V` to paste).
- **LXAppearance** — Lets you change GTK themes, icons, fonts, and appearance settings (unnecessary if you're already using `xfce4-settings`).
- **scrot** — Takes screenshots. In my config, pressing `Print Screen` captures a screenshot with `scrot` and opens it in your default image viewer.

## Copying the Configuration Files

Clone this repository:

```bash
git clone [https://github.com/addy-dclxvi/i3-starterpack.git](https://github.com/addy-dclxvi/i3-starterpack.git)
```

If you don't have `git` installed and prefer not to install it, click **Code → Download ZIP** at the top of this repository page and extract the archive.

Open the `i3-starterpack` directory and copy the configuration files into your home directory (`~`), preserving their folder structure—for example, copy `i3-starterpack/.config/i3/config` to `~/.config/i3/config` (create any missing directories if needed). Because this repository includes custom fonts, refresh your font cache afterward:

```bash
fc-cache -fv
```

> **Note:** You can deploy everything at once with:
> ```bash
> git clone [https://github.com/addy-dclxvi/i3-starterpack.git](https://github.com/addy-dclxvi/i3-starterpack.git) && cp -a i3-starterpack/. ~
> ```
> However, I recommend copying the files one by one so you have full control and don't unintentionally overwrite your existing dotfiles.

## Inspecting and Editing the Configuration Files

- **`~/.config/i3/config`**
  The main configuration file for i3, containing keybindings, autostart commands, colors, and window rules. I suggest leaving it at its defaults for now—we'll walk through customizing it below.

- **`~/.config/i3status/config`**
  The statusline configuration for the right side of `i3bar`. By default, it loads several modules—which can make the bar look a bit like a Christmas tree—so feel free to remove or comment out any modules you don't need:

  ```text
  order += "load"
  order += "cpu_temperature 0"
  order += "wireless wlp2s0"
  order += "volume master"
  order += "battery 0"
  order += "time"
  ```

  Next, adjust the module variables to match your hardware. Make sure any module you add or remove is updated in both the `order` list and its corresponding configuration block.

### i3status Pango Markup Example (Update: July 31, 2018)

`i3status` supports Pango markup, which opens up some fun styling options for the bar. Here is my `i3status` configuration (with unused modules removed rather than commented out):

```text
general {
	output_format = "i3bar"
	colors = false
	markup = pango
	interval = 5
}

order += "load"
order += "cpu_temperature 0"
order += "wireless wlp2s0"
order += "volume master"
order += "battery 0"
order += "time"

load {
	format = "<span background='#b08500'>    </span><span background='#bfbaac'>  %5min Load  </span>"
}

cpu_temperature 0 {
	format = "<span background='#d12f2c'>    </span><span background='#bfbaac'>  %degrees °C  </span>"
	path = "/sys/class/thermal/thermal_zone0/temp"
}

wireless wlp2s0 {
	format_up = "<span background='#819400'>    </span><span background='#bfbaac'>  %essid  </span>"
	format_down = "<span background='#819400'>    </span><span background='#bfbaac'>  Disconnected  </span>"
}

volume master {
	format = "<span background='#696ebf'>    </span><span background='#bfbaac'>  %volume  </span>"
	format_muted = "<span background='#696ebf'>    </span><span background='#bfbaac'>  Muted  </span>"
	device = "default"
	mixer = "Master"
	mixer_idx = 0
}

battery 0 {
	last_full_capacity = true
	format = "<span background='#819400'>  %status  </span><span background='#bfbaac'>  %percentage  </span>"
	format_down = "No Battery"
	status_chr = ""
	status_bat = ""
	status_unk = ""
	status_full = ""
	path = "/sys/class/power_supply/BAT%d/uevent"
	low_threshold = 10
	integer_battery_capacity = true
}

time {
	format = "<span background='#2587cc'>    </span><span background='#bfbaac'>  %b %d at %H:%M  </span>"
}
```

### Checking Your `i3status` Hardware Variables

- **Wireless interface:** Mine is `wlp2s0`. Find yours with `ip a` or `iwconfig`.
- **Battery ID:** Mine is `BAT0`. Check yours with `ls /sys/class/power_supply/`.
- **Volume mixer:** Configured for ALSA (`default` / `Master`), which works out of the box on many setups. If you use PulseAudio or PipeWire, check the [i3status volume documentation](https://i3wm.org/docs/i3status.html#_volume).
- **CPU temperature path:** If `/sys/class/thermal/thermal_zone0/temp` doesn't work on your machine, try `/sys/devices/platform/coretemp.0/temp1_input` or `/sys/class/thermal/thermal_zone1/temp`.
- **More modules:** Check `man i3status` for additional built-in modules and options.

## Launching i3

Log out of your current desktop session, choose **i3** from your login screen (display manager), and log back in.

## Keybinding Cheatsheet

My keybindings might seem a little unconventional—I designed them to be easy to memorize and reachable with the left hand alone, so my right hand can stay on the mouse when using apps like image editors, office suites, and web browsers.

| Shortcut | Action |
| :--- | :--- |
| `Super + D` | Launch `dmenu` application launcher (Start menu replacement) |
| `Super + Enter` | Launch `i3-sensible-terminal` (URxvt in this setup) |
| `Super + Arrow` | Move focus between windows in the current workspace |
| `Super + Shift + Arrow` | Move the focused window to another edge of the screen |
| `Super + H` / `Super + V` | Set the next split direction to horizontal or vertical |
| `Super + S` | Toggle split direction on already-split windows |
| `Super + Space` | Toggle floating mode for the focused window |
| `Super + 1–6` | Switch to workspaces 1–6 |
| `Super + Shift + 1–6` | Move the focused window to workspaces 1–6 |
| `Super + Ctrl + Left/Right` | Switch to the previous or next workspace (when at least two workspaces are open) |
| `Super + R` | Enter resize mode (use `Arrow` keys to resize, then press `Enter` or `Esc` to exit) |
| `Super + C` or `Alt + F4` | Close the focused window |
| `Super + Q` | Exit i3 |
| `Super + L` | Lock the screen (type your password and press `Enter` to unlock) |
| `Super + Backspace` | Reload the i3 configuration file after making edits |

For the complete list of bindings, check `~/.config/i3/config`.

## Customizing Your Setup

Once you're up and running, tweak the configuration to fit your workflow! You can adjust keybindings, autostart programs, window rules, and more—check out the [official i3 documentation](https://i3wm.org/docs/userguide.html) for full details.

Take some time to get used to the keybindings; once they become muscle memory, navigating is much faster than reaching for the mouse. If you want to bind a key and aren't sure what its X11 key name is, you can inspect it using [xev](https://linux.die.net/man/1/xev).

### Volume and Brightness Keys

```text
# change volume and brightness
bindsym XF86AudioRaiseVolume exec amixer -q set Master 5%+
bindsym XF86AudioLowerVolume exec amixer -q set Master 5%-
bindsym XF86AudioMute exec amixer set Master toggle
bindsym XF86MonBrightnessUp exec brightnessctl set 5%+
bindsym XF86MonBrightnessDown exec brightnessctl set 5%-
```

I use `amixer` to control volume. If that doesn't work on your system, swap it out for `pactl`, `pamixer`, or whatever audio utility your setup uses.

### Application Shortcuts

```text
# common apps keybinds
bindsym Print exec scrot 'Cheese_%a-%d%b%y_%H.%M.png' -e 'xdg-open ~/$f'
bindsym $super+l exec i3lock -i ~/.lock.png
bindsym $super+w exec firefox
bindsym $super+e exec thunar
```

Feel free to remove the shortcuts you don't need and add ones for your own favorite apps. *(**Note:** `i3lock` requires a PNG image.)*

### Autostart Applications

```text
# autostart
exec --no-startup-id hsetroot -center ~/.wallpaper.png
```

You can also autostart helpful background utilities such as a network applet, clipboard manager, power manager, or `conky`:

- **NetworkManager applet:** Add `exec --no-startup-id nm-applet` (`--no-startup-id` prevents the mouse cursor from staying stuck in a spinning "loading" state). I leave it out of my autostart since I usually connect via terminal when switching networks.
- **Xfce settings daemon:** If you came from Xfce, adding `exec --no-startup-id xfsettingsd` brings over your Xfce mouse, font, and appearance settings (note that this overrides LXAppearance, at a slight memory/CPU cost).
- **Compositor:** If you experience screen tearing or want transparency and window animations, install [compton](https://manpages.debian.org/bookworm/compton/compton.1.en.html) or [picom](https://manpages.debian.org/unstable/picom/picom.1.en.html) and add it to your autostart.

```text
# autostart
exec --no-startup-id hsetroot -center ~/.wallpaper.png
exec --no-startup-id nm-applet
exec --no-startup-id xfsettingsd
exec --no-startup-id compton
```

### Window Rules

i3 lets you assign specific applications to workspaces, force windows to open in floating mode, or focus windows automatically when launched (you can find a window's `class` name by running `xprop`):

```text
# window rules, you can find the window class using xprop
for_window [class=".*"] border pixel 4
assign [class=URxvt] 1:I
assign [class=Firefox|Transmission-gtk] 2:II
assign [class=Thunar|File-roller] 3:III
assign [class=Geany|Evince|Gucharmap|Soffice|libreoffice*] 4:IV
assign [class=Audacity|Vlc|mpv|Ghb|Xfburn|Gimp*|Inkscape] 5:V
assign [class=Lxappearance|System-config-printer.py|Lxtask|GParted|Pavucontrol|Exo-helper*|Lxrandr|Arandr] 6:VI
for_window [class=Viewnior|feh|Audacious|File-roller|Lxappearance|Lxtask|Pavucontrol] floating enable
for_window [class=URxvt|Firefox|Geany|Evince|Soffice|libreoffice*|mpv|Ghb|Xfburn|Gimp*|Inkscape|Vlc|Lxappearance|Audacity] focus
for_window [class=Xfburn|GParted|System-config-printer.py|Lxtask|Pavucontrol|Exo-helper*|Lxrandr|Arandr] focus
```

In this original layout, my six workspaces are organized by task:
1. Terminal
2. Web
3. File Manager
4. Office
5. Multimedia
6. Settings

> **Update (August 2024):** I no longer assign applications to specific workspaces automatically. Instead, I only set floating and focus rules for lightweight viewers and archive tools:
> ```text
> for_window [class=Eog|Sxiv|feh|mpv|Vlc|File-roller|Xarchiver] floating enable
> for_window [class=Eog|Sxiv|feh|mpv|Vlc|File-roller|Xarchiver] focus
> ```

### Panel and Window Border Colors

```text
# panel
bar {
	status_command i3status
	position top
	workspace_min_width 24
	padding 2px 8px 2px 8px
	strip_workspace_numbers yes

	colors {
	background #141c21
	statusline #141c21
	separator #141c21

	# colour of border, background, and text
	focused_workspace #141c21 #d12f2c #93a1a1
	active_workspace #141c21 #141c21 #93a1a1
	inactive_workspace #141c21 #141c21 #93a1a1
	urgent_workspace #141c21 #b08500 #93a1a1
	}
}
```

This gives the panel a dark background with light workspace labels: the focused workspace is highlighted in red, and any workspace with an urgent notification turns yellow so you know it needs attention.

```text
# colour of border, background, text, indicator, and child_border
client.focused #d12f2c #263640 #93a1a1 #696ebf #2587cc1
client.focused_inactive #263640 #b08500 #93a1a1 #263640 #263640
client.unfocused #263640 #b08500 #93a1a1 #263640 #263640
client.urgent #263640 #b08500 #93a1a1 #263640 #263640
client.placeholder #263640 #b08500 #93a1a1 #263640 #263640
client.background #263640
```

For window borders, the focused window has a blue border and unfocused windows have dark borders. On the focused window, the purple edge indicator shows the current split direction: if the purple indicator is on the right edge, the next window you open will spawn to the right. Press `Super + V` to switch the split direction to the bottom, or `Super + H` to switch it back to the right. Feel free to customize any of these colors to your taste :wink:

## Wrapping Up

That should be plenty to get you started—have fun making it your own! Thanks for reading :blush:

---

## Changelog & Branch Updates

### Update — August 1, 2024

I made several updates to my i3 setup:
- Refreshed the colorscheme and statusbar
- Cleaned up the window rules
- Updated several keybindings and default applications
- Added new fonts (included in the repository)

Please read through the configuration files before applying them. I also created a light theme on the [`leaf`](https://github.com/addy-dclxvi/i3-starterpack/tree/leaf) branch.

#### Preview (`leaf` branch)

![clean](https://github.com/addy-dclxvi/i3-starterpack/blob/leaf/screenshots/clean.png)

**Clean** — No open windows.

![floating](https://github.com/addy-dclxvi/i3-starterpack/blob/leaf/screenshots/floating.png)

**Floating** — Vim, `cmus`, and Ranger in floating mode, with `i3-dmenu-desktop` along the bottom.

![tiling-two](https://github.com/addy-dclxvi/i3-starterpack/blob/leaf/screenshots/tiling-two.png)

**Tiling (Two Windows)**

![tiling-three](https://github.com/addy-dclxvi/i3-starterpack/blob/leaf/screenshots/tiling-three.png)

**Tiling (Three Windows)**

![gimp](https://github.com/addy-dclxvi/i3-starterpack/blob/leaf/screenshots/gimp.png)
![monocle](https://github.com/addy-dclxvi/i3-starterpack/blob/leaf/screenshots/monocle.png)

**Single Window** — When only one window is open, gaps and borders disappear automatically so no screen space is wasted.

![fullscreen](https://github.com/addy-dclxvi/i3-starterpack/blob/leaf/screenshots/fullscreen.png)

**Fullscreen (`Super + F`)** — Hides gaps, borders, and the statusbar for distraction-free viewing.

![dunst](https://github.com/addy-dclxvi/i3-starterpack/blob/leaf/screenshots/dunst.png)

**Dunst** — Notification daemon (slightly offset from the right edge, as coordinate positioning in `dunstrc` was deprecated).

![lockscreen](https://github.com/addy-dclxvi/i3-starterpack/blob/leaf/screenshots/lockscreen.png)

**Lockscreen** — Locked using `i3lock`.

> **Note:** I added subtle scanlines to my terminal background using [`.pixmap.png`](https://github.com/addy-dclxvi/i3-starterpack/blob/update-24.08/.pixmap.png) as a tiled background image, configured in [`.Xresources`](https://github.com/addy-dclxvi/i3-starterpack/blob/4463f9b38a965c6f240ad970fb464b5815e822f7/.Xresources#L4). If you want to use it, replace `addy` on line 4 with your own username.

### Update — August 22, 2024

When testing my configuration in an openSUSE VM, the statusline looked broken because Pango markup wasn't being parsed inside the `time` module. Switching from `time` to `tztime` resolves the issue:

<video src="https://github.com/user-attachments/assets/ee55d4ff-74ca-4f2e-9429-be7aee706562"></video>

*(In the video above, battery, temperature, and Wi-Fi modules are disabled since it's running inside a VM.)*

In the `order` section:

```text
order += "tztime local"
```

In the module definition:

```text
tztime local {
	format = "<span background='#289c93'>    </span><span background='#bfbaac'>  %time  </span>"
	format_time = "%b %d at %H:%M"
}
```

### Update — August 29, 2024

Minimal installs have gotten trickier for me—I ran into NetworkManager issues on Debian Bookworm where my Atheros Wi-Fi card wouldn't appear in `nmtui` even after installing the proprietary firmware, whereas the Debian Bookworm GNOME Live CD worked out of the box. Rather than debugging every missing desktop service manually, I decided to start from a full desktop environment ISO instead.

For a full desktop install, I prefer Fedora or openSUSE over Debian due to their cleaner default package selection. I'm currently running openSUSE (KDE) and installing my i3 packages on top:

```bash
sudo zypper install i3 rxvt-unicode xsel ranger cmus hsetroot caca-utils git highlight fish brightnessctl
sudo zypper install opi && sudo opi codecs
sudo chsh -s /usr/bin/fish addy
git clone [https://github.com/addy-dclxvi/i3-starterpack](https://github.com/addy-dclxvi/i3-starterpack)
cd i3-starterpack
git checkout aeroplane
cp -a . ~
```

#### Preview (`aeroplane` branch)

This openSUSE setup is available on the [`aeroplane`](https://github.com/addy-dclxvi/i3-starterpack/tree/aeroplane) branch. It works on other distributions too—the main differences are:
- Fish aliases updated to use `zypper` instead of `apt`
- Application shortcuts mapped to KDE apps (for example, `Super + E` now opens Dolphin)
- Autostart entries using KDE components like KDE Keyring and KDE Polkit (I left out the KDE power manager because it prevented my laptop from waking from sleep)

![ufetch](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/aeroplane/preview/ufetch.png)
![ranger](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/aeroplane/preview/ranger.png)
![gimp](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/aeroplane/preview/gimp.png)
![vim](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/aeroplane/preview/vim.png)
![cmus](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/aeroplane/preview/cmus.png)
![lock](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/aeroplane/preview/lock.png)

### Update — August 30, 2024

Added a few new theme branches:

#### [`canyon`](https://github.com/addy-dclxvi/i3-starterpack/tree/canyon) branch

![dmenu](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/canyon/preview/dmenu.png)
![cmus](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/canyon/preview/cmus.png)
![split](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/canyon/preview/split.png)
![lock](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/canyon/.lock.png)

#### [`wall`](https://github.com/addy-dclxvi/i3-starterpack/tree/wall) branch

![cmus](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/wall/preview/cmus.png)
![ranger](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/wall/preview/ranger.png)
![lock](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/wall/.lock.png)

#### [`pistachio`](https://github.com/addy-dclxvi/i3-starterpack/tree/pistachio) branch

![dmenu](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/pistachio/preview/dmenu.png)
![floating](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/pistachio/preview/floating.png)
![lock](https://raw.githubusercontent.com/addy-dclxvi/i3-starterpack/pistachio/.lock.png)

### Update — September 13, 2026

Added two more theme branches:

#### [`earlgrey`](https://github.com/addy-dclxvi/i3-starterpack/tree/earlgrey) branch

![floating](https://github.com/addy-dclxvi/i3-starterpack/blob/earlgrey/screenshots/floating.png)

**Floating**

![tiling](https://github.com/addy-dclxvi/i3-starterpack/blob/earlgrey/screenshots/tiling.png)

**Tiling**

In this setup, I installed `i3-wm` on top of MATE and reused MATE components such as MATE Terminal, MATE Settings Daemon, and MATE Polkit. MATE stores its application settings in `dconf`, which you can restore with:

```bash
dconf load / < dconf.ini
```

I also switched the GTK font from Poppins to **Space Grotesk** so it pairs nicely with **Space Mono** in the terminal. The colorscheme is **Earl Grey** by June Kelly.

#### [`latte`](https://github.com/addy-dclxvi/i3-starterpack/tree/latte) branch

![floating](https://github.com/addy-dclxvi/i3-starterpack/blob/latte/screenshots/floating.png)

**Floating**

![tiling](https://github.com/addy-dclxvi/i3-starterpack/blob/latte/screenshots/tiling.png)

**Tiling**

Uses the **Catppuccin Latte** colorscheme by the [Catppuccin Team](https://github.com/catppuccin).

### Update — September 19, 2026

#### [`vibrant`](https://github.com/addy-dclxvi/i3-starterpack/tree/vibrant) branch

![floating](https://github.com/addy-dclxvi/i3-starterpack/blob/vibrant/screenshots/floating.png)

**Floating** — Added titlebars for floating windows; they still hide automatically in tiling and fullscreen modes.

![gimp](https://github.com/addy-dclxvi/i3-starterpack/blob/vibrant/screenshots/gimp.png)

**Fullscreen** — Editing a photo in GIMP from my recent trip to Tretes Wonosalam Waterfall.

![tiling](https://github.com/addy-dclxvi/i3-starterpack/blob/vibrant/screenshots/tiling.png)

**Tiling**

![mpv](https://github.com/addy-dclxvi/i3-starterpack/blob/vibrant/screenshots/mpv.png)

**Fullscreen & Floating**

![dmenu](https://github.com/addy-dclxvi/i3-starterpack/blob/vibrant/screenshots/dmenu.png)

**dmenu** — Start Menu.

MATE application settings (including `mate-terminal`) can be restored using:

```bash
dconf load / < dconf.ini
```

Quite a lot changed in this update:
- Returned to my own custom colorscheme and improved its contrast and readability
- Added several helper scripts written in `fish` (including `screen_record`, `mkv_to_mp4`, a music downloader, a colorscheme tester, and a modified `ufetch`)
- Updated Ranger's `open-with` associations
- Cleaned up the color definitions in the i3 configuration file
- Hid terminal-only applications from the Start menu

*(The solid wallpaper looks noticeably brighter in the screenshot than it does on my ThinkPad X230—probably because my laptop display is fairly muted!)*

### Update — September 29, 2026

#### [`skyscraper`](https://github.com/addy-dclxvi/i3-starterpack/tree/skyscraper) branch

Back on Debian! I missed bitmap fonts, so I switched back to URxvt as my terminal emulator and loaded my old bitmap fonts. I'm now using `feh` for both setting wallpapers and viewing images, and updated the Fish aliases back to Debian commands while keeping the rest of the packages the same.

![floating](https://github.com/addy-dclxvi/i3-starterpack/blob/skyscraper/preview/floating.png)

**Floating** — Floating windows keep their titlebars, while tiling and fullscreen modes hide them automatically. The fetch script is a modified `ufetch` rewritten as a Fish function.

![gimp](https://github.com/addy-dclxvi/i3-starterpack/blob/skyscraper/preview/gimp.png)

**Fullscreen** — Editing a photo in GIMP from my trip to Tretes Wonosalam Waterfall.

![tiling](https://github.com/addy-dclxvi/i3-starterpack/blob/skyscraper/preview/tiling.png)

**Tiling**

![mpv](https://github.com/addy-dclxvi/i3-starterpack/blob/skyscraper/preview/mpv.png)

**Fullscreen & Floating**

![dmenu](https://github.com/addy-dclxvi/i3-starterpack/blob/skyscraper/preview/dmenu.png)

**dmenu** — Start Menu.

![lockscreen](https://github.com/addy-dclxvi/i3-starterpack/blob/skyscraper/preview/lockscreen.png)

**Lockscreen** — Locked using `i3lock`.

![startpage](https://github.com/addy-dclxvi/i3-starterpack/blob/skyscraper/preview/startpage.png)

**Fullscreen (`Super + F`)** — Firefox displaying my custom startpage (included in `~/.startpage`).

![libreoffice](https://github.com/addy-dclxvi/i3-starterpack/blob/skyscraper/preview/libreoffice.png)

**LibreOffice** — Just regular LibreOffice, nothing fancy.

MATE application settings can still be restored using:

```bash
dconf load / < dconf.ini
```
