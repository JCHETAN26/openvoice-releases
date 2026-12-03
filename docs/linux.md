# OpenVoice for Linux

[← Back to downloads](../README.md)

**Requirements:** a 64-bit desktop (GNOME, KDE, Cinnamon, XFCE…), about 8 GB of RAM and
2 GB of free disk space. An **X11** session is recommended (see [Wayland](#wayland)).

| Your distribution | Download |
|---|---|
| Ubuntu, Debian, Linux Mint, Pop!_OS, elementary | **[⬇ OpenVoice-Linux-amd64.deb](https://github.com/JCHETAN26/openvoice-releases/releases/latest/download/OpenVoice-Linux-amd64.deb)** |
| Fedora, Arch, openSUSE and others | **[⬇ OpenVoice-Linux-x86_64.AppImage](https://github.com/JCHETAN26/openvoice-releases/releases/latest/download/OpenVoice-Linux-x86_64.AppImage)** |
| Manual install | [OpenVoice-Linux-x64.tar.gz](https://github.com/JCHETAN26/openvoice-releases/releases/latest/download/OpenVoice-Linux-x64.tar.gz) |

## Install

**.deb (Ubuntu and friends):** double-click the file and choose **Install**, or run

```sh
sudo apt install ./OpenVoice-Linux-amd64.deb
```

Then open **OpenVoice** from your applications. The .deb installs everything it needs.

**AppImage (any distribution):** right-click the file → **Properties → Permissions →
Allow executing as program**, then double-click it. Or:

```sh
chmod +x OpenVoice-Linux-x86_64.AppImage
./OpenVoice-Linux-x86_64.AppImage
```

**Manual (.tar.gz):** unpack it, then run `./install.sh` inside the `OpenVoice` folder.

On first launch, click **Set Up**. OpenVoice downloads its speech and AI models once
(about 1 GB). The tray icon's menu shows the progress.

### Before you start

- **Tray icon on GNOME:** install the *AppIndicator and KStatusNotifierItem Support*
  extension if no icon appears.
- **Browsers and Electron apps:** if Chrome, Firefox, Slack or VS Code were already open,
  restart them once after starting OpenVoice. Until then OpenVoice can't see inside
  them, which "click …" and "fill …" need.

## Use

| | Key |
|---|---|
| **Dictate**: hold, speak, let go | `Right Alt` |
| **Long dictation**: tap once, talk, tap again | `Right Alt` |
| **Command**: hold and say what to do | `Right Ctrl` |
| **Hands-free** | Say "Nova, …" |

OpenVoice pastes with `Ctrl+V`, which most terminals don't use (they paste with
`Ctrl+Shift+V`), so dictate into a terminal by pasting it yourself.
[Things to say →](commands.md)

## Wayland

Check your session with `echo $XDG_SESSION_TYPE`. On **x11** everything works. On
**wayland**, desktops can block global keys and typing into other apps. If the keys do
nothing, log out and choose the X11 session on the login screen ("Ubuntu on Xorg",
"Plasma (X11)", …).

## Troubleshooting

| Problem | Fix |
|---|---|
| No tray icon (GNOME) | Install the *AppIndicator and KStatusNotifierItem Support* extension. |
| The keys do nothing | You're probably on Wayland: see [above](#wayland). |
| "click …" can't find a button | Restart the browser once after starting OpenVoice; make sure the window is in front. |
| Volume commands don't work | Install `wireplumber` (PipeWire) or `pulseaudio-utils`. |
| AppImage won't start | Make sure it's executable (see Install). AppImages need FUSE: install your distribution's `fuse3` (or `fuse`) package. |

## Uninstall

- **.deb:** `sudo apt remove openvoice`
- **AppImage:** delete the file.
- **Manual:** delete `~/.local/bin/openvoice` and `~/.local/share/applications/openvoice.desktop`.

To also remove the downloaded models, delete `~/.local/share/openvoice-control`.
