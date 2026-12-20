## AI Remote

> **Polska wersja:** [ai-remote](https://github.com/maksdziegie-ui/ai-remote/)

A local desktop control assistant for Raspberry Pi OS (Debian running Wayland). The app captures a screenshot, sends it to a local vision-language model to generate a short action plan, and waits for your manual approval before executing any clicks or keystrokes.

---

## Prerequisites

* **Python 3** with `tkinter`
* **Ollama** running locally with a vision-capable model (e.g., `qwen2.5vl:3b`)
* **`grim`** (Wayland screenshot utility) and **`ydotool`** (kernel-level input automation with `ydotoold` daemon running)

---

## Installation

### 1. System packages and Ollama
Install the required system dependencies and Ollama:

```bash
sudo apt update
sudo apt install -y python3-tk grim curl
curl -fsSL https://ollama.com/install.sh | sh
```

### 2. Configure `ydotool` and `uinput`
Because `ydotool` is missing from standard Debian repositories on Raspberry Pi OS, compile version `1.0.4` (or newer) from source and install it to `/usr/local/bin`.

Load the `uinput` kernel module and enable it on boot:

```bash
sudo modprobe uinput
echo "uinput" | sudo tee /etc/modules-load.d/uinput.conf
```

Make sure `/etc/udev/rules.d/99-uinput.rules` grants read/write access (`crw-rw----`) to the `input` group for `/dev/uinput`. Then enable and start the user daemon:

```bash
systemctl --user enable --now ydotoold.service
systemctl --user status ydotoold
```

### 3. Pull the AI model
Ensure the Ollama service is listening on `127.0.0.1:11434`, then download the multimodal model (several GB):

```bash
ollama pull qwen2.5vl:3b
```

---

## Usage

1. Navigate to the project directory and start the app:
   ```bash
   python3 main.py
   ```
2. Type your instruction in the prompt box.
3. Click **Prepare plan** to let the model inspect the screen and suggest actions.
4. Review the proposed steps and click to approve them. After each batch finishes, review the screen and prepare a new plan so the assistant can evaluate the updated state.
5. Use **Clear plan / abort** to discard pending actions or stop execution after the current step.

---

## Limitations & Safety

* **Performance:** Running inference on a Raspberry Pi CPU takes time, so responses may be slow.
* **Early stage:** Currently supports basic mouse clicks, text typing, and selected keys.
* **Human-in-the-loop:** Approval is required before every batch—always double-check the plan and on-screen result.
* **Privacy:** Do not enter passwords or sensitive data while using the app. Screenshots are sent to your local Ollama instance.
