<div align="center">

<img src="assets/logo.svg" width="96" alt="OpenVoice">

# OpenVoice

**Talk to your computer. It types, and it does what you say.<br>Everything runs on your machine.**

[![Latest release](https://img.shields.io/github/v/release/JCHETAN26/openvoice-releases?label=latest&color=111827)](https://github.com/JCHETAN26/openvoice-releases/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-111827)](#download)
[![Private](https://img.shields.io/badge/runs-100%25%20on--device-111827)](docs/privacy.md)

</div>

---

## Download

| | Download | Requirements | Setup guide |
|:-:|---|---|---|
|  **macOS** | [**OpenVoice-macOS.dmg**](https://github.com/JCHETAN26/openvoice-releases/releases/latest/download/OpenVoice-macOS.dmg) | Apple Silicon (M1 or later), macOS 13+ | [macOS guide →](docs/macos.md) |
| **Windows** | [**OpenVoice-Windows-Setup.exe**](https://github.com/JCHETAN26/openvoice-releases/releases/latest/download/OpenVoice-Windows-Setup.exe) | Windows 10 or 11, 64-bit | [Windows guide →](docs/windows.md) |
| **Linux** | [**.deb**](https://github.com/JCHETAN26/openvoice-releases/releases/latest/download/OpenVoice-Linux-amd64.deb) (Ubuntu, Debian, Mint, Pop!_OS)<br>[**AppImage**](https://github.com/JCHETAN26/openvoice-releases/releases/latest/download/OpenVoice-Linux-x86_64.AppImage) (any distro) | 64-bit, X11 session recommended | [Linux guide →](docs/linux.md) |

All platforms: about 8 GB of RAM and 2 GB of free disk space. The first launch downloads
the speech and AI models once (about 1 GB). Older versions and checksums are on the
[releases page](https://github.com/JCHETAN26/openvoice-releases/releases).

> **Test build.** The apps aren't code-signed yet, so macOS and Windows show a warning the
> first time you open them. Each guide shows the one extra click.

---

## What it does

### 🎙️ Dictation that reads like you typed it
Hold a key, speak, let go. Clean, punctuated text appears in whatever app you're using:
email, chat, documents, browsers, code editors.

- Filler words disappear: *"um, so, can we meet"* → *"So, can we meet"*
- Corrections are understood: *"at 3, no, 4 pm"* → *"at 4 pm"*
- Punctuation, capitals, new lines, lists, numbers and email addresses are handled for you
- Long dictation is as quick as a short sentence: text is processed while you talk

### ⚡ Voice commands, as many steps as you like
> "open Gmail, click compose, fill the subject with lunch"

OpenVoice reads what's on screen, so it can click buttons and fill fields by their names.
It asks for a spoken **"yes"** before anything you can't undo: Send, Delete, Pay, Log out.
[See all commands →](docs/commands.md)

### 🗣️ Hands-free
Say **"Nova, …"** and it listens, with no key needed: *"Nova, open YouTube"*, *"Nova, scroll down"*.

### 🔒 Private by design
Speech recognition and the AI that cleans up your text run **entirely on your computer**.
No account, no cloud, no recordings sent anywhere. [How OpenVoice handles your data →](docs/privacy.md)

---

## Keys at a glance

| | macOS | Windows & Linux |
|---|:-:|:-:|
| **Dictate**: hold, speak, let go | `fn` 🌐 | `Right Alt` |
| **Long dictation**: tap, talk, tap again | `fn` 🌐 | `Right Alt` |
| **Command**: hold and say what to do | `Right Option` | `Right Ctrl` |
| **Hands-free** | "Nova, …" | "Nova, …" |

---

## Help

- **Setup and troubleshooting:** [macOS](docs/macos.md) · [Windows](docs/windows.md) · [Linux](docs/linux.md)
- **Every command:** [docs/commands.md](docs/commands.md)
- **What's new:** [CHANGELOG.md](CHANGELOG.md)
- **Found a bug or have an idea?** [Open an issue](https://github.com/JCHETAN26/openvoice-releases/issues/new/choose)

## Credits

Speech recognition: [NVIDIA Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) (CC-BY-4.0), run with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).
Text cleanup and commands: our model, fine-tuned from [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B) (Apache 2.0), run with [llama.cpp](https://github.com/ggml-org/llama.cpp).

<sub>This repository hosts OpenVoice's downloads and documentation.</sub>
