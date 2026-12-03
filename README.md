# OpenVoice downloads

Dictation and voice commands that run entirely on your computer. Hold a key and
speak: OpenVoice types what you said into any app, cleaned up by a small
on-device AI model. Voice commands open apps, click buttons and fill fields.
Your voice never leaves your computer.

**[Download the latest version →](../../releases/latest)**

| You have | Download | Then |
|---|---|---|
| Windows 10 / 11 | `OpenVoice-Setup-<version>.exe` | Run it. If SmartScreen warns: More info → Run anyway (the build isn't signed yet). |
| Ubuntu, Debian, Mint, Pop!_OS | `openvoice_<version>_amd64.deb` | Double-click → Install. |
| Other Linux | `OpenVoice-x86_64.AppImage` | Right-click → Properties → Allow executing as program, then double-click. |
| Linux (manual) | `OpenVoice-linux-x64.tar.gz` | Unpack, then run `./install.sh`. |

First launch downloads the speech and AI models once (about 1 GB).

**Use:** hold **Right Alt** to dictate, hold **Right Ctrl** for commands
("open YouTube and search for lo-fi", "click Sign in"), or say **"Nova, …"**
hands-free.

## Credits

- Speech recognition: [NVIDIA Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) (CC-BY-4.0), run with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).
- Cleanup and commands: a fine-tuned version of [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B) (Apache 2.0), run with [llama.cpp](https://github.com/ggml-org/llama.cpp).

This repository only hosts the downloads.
