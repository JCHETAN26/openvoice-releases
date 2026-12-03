# OpenVoice

**Talk to your computer. It types, and it does what you say. Nothing leaves your machine.**

OpenVoice is a voice app for macOS, Windows and Linux. Hold a key and speak: your words
appear as clean, punctuated text in whatever app you're using. Say a command instead,
like "open Gmail, click compose, fill the subject with lunch", and it does it.

Speech recognition and the AI that tidies your text both run **on your computer**.
No account, no cloud, no subscription: your voice and your text never leave your machine.

**[⬇ Download the latest version](../../releases/latest)**

---

## What it does

**Dictation that reads like you typed it**
- Removes "um", "uh" and "you know".
- Understands corrections: "let's meet at 3, no, 4 pm" becomes *"Let's meet at 4 pm."*
- Adds punctuation and capitals, and handles "new line", lists, numbers and email addresses.
- Works in any app: email, Slack, documents, browsers, code editors.
- Talk for as long as you like: text appears about as fast for a paragraph as for a sentence.

**Voice commands, as many steps as you want**
- "open YouTube and search for lo-fi"
- "click Sign in", "fill email with lena@example.com", "scroll down", "new tab"
- "open Gmail, click compose, fill the subject with lunch, then send it"
- It reads what's on screen, so it can click buttons and fill fields by name.
- It asks for a spoken "yes" before anything you can't undo: Send, Delete, Pay, Log out.

**Hands-free**
- Say **"Nova, …"** and it listens. No key needed.
- In AI chat apps like Cursor: "Nova, type explain this error", then "Nova, send it".
  It only sends if your text is still in the chat box.

**Private by design**
- Runs entirely on your computer. Audio is never saved or sent anywhere.
- Never types into password fields.
- The only internet use: a one-time model download, and a check for new versions.

---

## Download and install

Get the file for your computer from the **[latest release](../../releases/latest)**.

| Your computer | Download |
|---|---|
| Mac with Apple Silicon (M1 or later), macOS 13+ | `OpenVoice-<version>.dmg` |
| Windows 10 or 11 (64-bit) | `OpenVoice-Setup-<version>.exe` |
| Ubuntu, Debian, Linux Mint, Pop!_OS | `openvoice_<version>_amd64.deb` |
| Any other Linux (64-bit) | `OpenVoice-x86_64.AppImage` |

You'll need about **2 GB of free disk space** and **8 GB of RAM**.

### macOS
1. Open the `.dmg` and drag **OpenVoice** into **Applications**.
2. Open OpenVoice from Applications. macOS will say it can't check it for malware,
   because this test build isn't signed by Apple yet. Click **Done**, then go to
   **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
3. Allow **Accessibility** (so it can hear the keys and type) and the **microphone** when asked.
4. It downloads its speech and AI models once (about 1 GB). The menu-bar icon shows progress.

> Until the app is signed, macOS asks for Accessibility again after each update.

### Windows
1. Run `OpenVoice-Setup-<version>.exe`. It doesn't need administrator rights.
2. If Windows shows "Windows protected your PC", click **More info → Run anyway**
   (this test build isn't code-signed yet).
3. When OpenVoice starts, click **Set Up**. It downloads its models once (about 1 GB).
4. It lives in the system tray. Look under the **^** arrow by the clock, and drag it onto
   the taskbar to keep it visible.

### Linux
- **Ubuntu / Debian / Mint / Pop!_OS:** double-click the `.deb` and choose **Install**
  (or `sudo apt install ./openvoice_<version>_amd64.deb`). Then open **OpenVoice** from your apps.
- **Other distributions:** right-click the AppImage → **Properties → Allow executing as
  program**, then double-click it (or `chmod +x OpenVoice-x86_64.AppImage && ./OpenVoice-x86_64.AppImage`).

Works best in an **X11** session. On Wayland, global keys and typing into other apps
may be restricted. Commands that read the screen need **at-spi2-core**, which GNOME and
KDE already include. If Chrome, Slack or Cursor were open before OpenVoice started,
restart them once so OpenVoice can see their pages.

---

## How to use it

|  | Mac | Windows / Linux |
|---|---|---|
| **Dictate:** hold, speak, let go | **fn** (🌐) | **Right Alt** |
| Long dictation: tap once, talk, tap again | **fn** | **Right Alt** |
| **Command:** hold and say what to do | **Right Option** | **Right Ctrl** |
| **Hands-free** | Say "Nova, …" | Say "Nova, …" |

From the menu-bar or tray icon you can pause listening, turn the wake word or AI
cleanup off, copy your last dictation, and start OpenVoice at login.

**Tips**
- Self-corrections just work: "send it to John, actually Sarah".
- Say "new line" or "new paragraph" where you want a break.
- Fix a misheard name once, right after dictating it, and OpenVoice learns it.

---

## Troubleshooting

| Problem | Try |
|---|---|
| Nothing is typed | Check the microphone permission (Mac: System Settings → Privacy & Security → Microphone; Windows: Settings → Privacy → Microphone → allow desktop apps). |
| Mac: the key does nothing | System Settings → Privacy & Security → Accessibility: turn OpenVoice off and on again. |
| "Click …" can't find a button | Make sure that window is in front. On Linux, restart the browser once after starting OpenVoice. |
| Linux: no tray icon on GNOME | Install the "AppIndicator and KStatusNotifierItem Support" extension. |
| It reacts to other people talking | Turn off **Wake Word** in the menu and use the keys. |

## Uninstall

- **Mac:** quit it from the menu-bar icon, then drag OpenVoice from Applications to the Trash.
- **Windows:** Settings → Apps → OpenVoice → Uninstall.
- **Linux:** `sudo apt remove openvoice`, or delete the AppImage.

The downloaded models stay in `~/Library/Application Support/openvoice-control` (Mac),
`%APPDATA%\openvoice-control` (Windows) or `~/.local/share/openvoice-control` (Linux).
Delete that folder to remove them too.

---

## Feedback

This is an early test version. Found a bug, or something that should work and doesn't?
[Open an issue](../../issues/new) and say which computer you're on, what you said, and what happened.

## Credits

- Speech recognition: [NVIDIA Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) (CC-BY-4.0), run with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).
- Text cleanup and commands: our model, fine-tuned from [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B) (Apache 2.0), run with [llama.cpp](https://github.com/ggml-org/llama.cpp).
