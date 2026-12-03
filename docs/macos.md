# OpenVoice for macOS

[← Back to downloads](../README.md)

**Requirements:** a Mac with Apple Silicon (M1 or later), macOS 13 Ventura or newer,
about 8 GB of RAM and 2 GB of free disk space.

**[⬇ Download OpenVoice-macOS.dmg](https://github.com/JCHETAN26/openvoice-releases/releases/latest/download/OpenVoice-macOS.dmg)**

## Install

1. Open **OpenVoice-macOS.dmg** and drag **OpenVoice** onto the **Applications** folder.
2. Open **OpenVoice** from Applications or Launchpad.
3. macOS says it can't verify the app, because this test build isn't signed by Apple yet.
   Click **Done**, then:
   - open **System Settings → Privacy & Security**,
   - scroll down to *"OpenVoice" was blocked…* and click **Open Anyway**,
   - confirm with your password or Touch ID.
4. OpenVoice walks you through two permissions:
   - **Accessibility**, so it can hear the keys and type for you. System Settings opens
     for you: turn on **OpenVoice**.
   - **Microphone**: click **Allow**.
5. It downloads its speech and AI models once (about 1 GB). The menu-bar icon shows the progress.

You'll find OpenVoice in the **menu bar** at the top of the screen.

> Until the app is signed, macOS asks for Accessibility again after each update. Turn
> OpenVoice off and on again under Accessibility if the keys stop working after an update.

## Use

| | Key |
|---|---|
| **Dictate**: hold, speak, let go | `fn` (the 🌐 key) |
| **Long dictation**: tap once, talk, tap again | `fn` |
| **Command**: hold and say what to do | `Right Option` |
| **Hands-free** | Say "Nova, …" |

If pressing `fn` opens the emoji picker or starts Apple Dictation, set
**System Settings → Keyboard → "Press 🌐 key to"** to **Do Nothing**.

The menu-bar icon lets you pause listening, turn the wake word or AI cleanup off, copy
your last dictation and start OpenVoice at login. [Things to say →](commands.md)

## Troubleshooting

| Problem | Fix |
|---|---|
| "OpenVoice can't be opened" | System Settings → Privacy & Security → **Open Anyway** (step 3 above). |
| The keys do nothing | System Settings → Privacy & Security → **Accessibility**: turn OpenVoice off and on again, then restart OpenVoice. |
| Nothing is typed, or no sound is heard | System Settings → Privacy & Security → **Microphone**: make sure OpenVoice is on. |
| `fn` opens the emoji picker | Keyboard settings → "Press 🌐 key to" → **Do Nothing**. |
| "click …" can't find a button | Bring that window to the front and try again; use the name shown on the button. |
| It reacts to other people talking | Turn off **Wake Word** in the menu and use the keys. |

## Uninstall

Quit OpenVoice from the menu-bar icon, then drag **OpenVoice** from Applications to the
Trash. To also remove the downloaded models, delete
`~/Library/Application Support/openvoice-control`.
