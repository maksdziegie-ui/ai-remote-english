# AI Remote

> **English version:** [ai-remote-english](https://github.com/maksdziegie-ui/ai-remote/edit/main/README.md)

A local desktop-controlling agent for Raspberry Pi OS (Debian with Wayland). The program takes a screenshot, sends it to a local language model to generate a short action plan, and then waits for manual user confirmation before performing clicks or entering text.

---

## Quick Start (Automatic)

To grant permissions and run the startup script:

```bash
chmod +x start.sh
./start.sh
```

---

## Requirements

* **Python 3** with the `tkinter` graphics library.
* **Ollama** running locally, along with a vision-capable model (e.g., `qwen2.5vl:3b` — the initial download is several GB in size).
* The tools **`grim`** (for taking screenshots on Wayland) and **`ydotool`** (for mouse and keyboard emulation; requires the `ydotoold` service to be running).

---

## Installation on Debian / Raspberry Pi OS

### 1. System Packages and Ollama
Install the required dependencies and the Ollama environment via the terminal:

```bash
sudo apt update
sudo apt install -y python3-tk grim curl
curl -fsSL https://ollama.com/install.sh | sh
``` sh
```

### 2. Configuring `ydotool` and the `uinput` module
Since the Debian repositories for Raspberry Pi lack an up-to-date `ydotool` package, you must compile the official version `1.0.4` (or newer) from source and install it to `/usr/local/bin`.

To ensure control remains active after a reboot, load the `uinput` module and verify permissions:

```bash
sudo modprobe uinput
echo "uinput" | sudo tee /etc/modules-load.d/uinput.conf
ls -l /dev/uinput
```

Ensure that the rule in `/etc/udev/rules.d/99-uinput.rules` grants access to the `input` group (the `ls -l /dev/uinput` command should show the `input` group and `crw-rw----` permissions). Then, enable the user service and check its status:

```bash
systemctl --user enable --now ydotoold.service
systemctl --user status ydotoold
```

### 3. Downloading the AI ​​model
Ensure that the Ollama service is listening locally at `127.0.0.1:11434`, then download the multimodal model:

```bash
ollama pull qwen2.5vl:3b
```

---

## Manual Execution

1. In the `ai-remote` directory, launch the application:
```bash
python3 main.py
```
2. Enter a command in Polish and select **Prepare plan**.
3. Review the proposed actions and confirm them by clicking the button. After each set of actions, check the screen and regenerate the plan so that the assistant can evaluate the current view.
4. The **Clear plan / abort** button removes pending actions or stops the sequence after the current action is completed.

---

## Limitations and Safety

* **Performance:** The model runs on the Raspberry Pi’s CPU, so response times may be slow.
* **Initial Version:** The application supports basic clicks, text input, and select keystrokes.
* **Step Confirmation:** Confirmation is required before each set of actions—always verify the plan and the resulting changes on the screen.
* **Privacy:** Do not enter passwords or sensitive information. Screenshots are sent to the local Ollama server.
