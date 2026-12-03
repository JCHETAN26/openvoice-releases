# OpenVoice for Windows

[← Back to downloads](../README.md)

**Requirements:** Windows 10 or 11 (64-bit), about 8 GB of RAM and 2 GB of free disk space.

**[⬇ Download OpenVoice-Windows-Setup.exe](https://github.com/JCHETAN26/openvoice-releases/releases/latest/download/OpenVoice-Windows-Setup.exe)**

## Install

1. Run **OpenVoice-Windows-Setup.exe**. It installs just for you, with no administrator prompt.
2. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**.
   This test build isn't code-signed yet.
3. Leave **Start OpenVoice** ticked and click **Finish**.
4. Click **Set Up**. OpenVoice downloads its speech and AI models once (about 1 GB).
   The tray icon's menu shows the progress.

OpenVoice lives in the **system tray**. Windows often hides new icons under the **^**
arrow next to the clock: drag it onto the taskbar to keep it visible.

## Use

| | Key |
|---|---|
| **Dictate**: hold, speak, let go | `Right Alt` |
| **Long dictation**: tap once, talk, tap again | `Right Alt` |
| **Command**: hold and say what to do | `Right Ctrl` |
| **Hands-free** | Say "Nova, …" |

The tray icon lets you pause listening, turn the wake word or AI cleanup off, copy your
last dictation and start OpenVoice with Windows. [Things to say →](commands.md)

## Troubleshooting

| Problem | Fix |
|---|---|
| "Windows protected your PC" | Click **More info → Run anyway**. |
| Nothing is typed | **Settings → Privacy & security → Microphone**: turn on **Microphone access** and **Let desktop apps access your microphone**. |
| I can't find the icon | Click the **^** arrow next to the clock. |
| Right Alt types special characters | Some keyboard layouts use Right Alt as AltGr. Use the tray menu to pause OpenVoice while typing those characters. |
| "click …" can't find a button | Bring that window to the front and try again; use the name shown on the button. |
| It reacts to other people talking | Turn off **Wake Word** in the tray menu and use the keys. |

## Uninstall

**Settings → Apps → Installed apps → OpenVoice → Uninstall.** To also remove the
downloaded models, delete `%APPDATA%\openvoice-control`.
