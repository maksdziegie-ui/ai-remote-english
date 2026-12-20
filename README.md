# ai-remote-english
# an polish 
https://github.com/maksdziegie-ui/ai-remote
# AI Remote

A local assistant for Raspberry Pi OS / Debian running Wayland. The model analyzes a screenshot, formulates a brief plan, and waits for your approval before performing any clicks or keystrokes. Images and commands are sent to a local Ollama service.

## Requirements

- Python 3 with Tkinter
- Ollama
- A multimodal model, e.g., `qwen2.5vl:3b` (the initial download is several GB in size)
- `grim` and `ydotool`; the `ydotoold` service must be running

## Installation on Debian

Install the available system package:

```bash
sudo apt update
sudo apt install python3-tk grim
curl -fsSL https://ollama.com/install.sh | sh
```

On the Raspberry Pi, the `ydotool` package is not available in the Debian repositories; therefore, I compiled the official version 1.0.4 and installed it to `/usr/local/bin`. To enable control after a reboot, load the `uinput` module and activate the user service:

```bash
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/uinput.conf
ls -l /dev/uinput
systemctl --user enable --now ydotoold.service
ydotool debug
```

The rule file `/etc/udev/rules.d/99-uinput.rules` grants access to the `input` group. Verify that `ls -l /dev/uinput` shows the `input` group and permissions set to `crw-rw----`. Source code and instructions can be found in the [official project repository](https://github.com/ReimuNotMoe/ydotool). Install Ollama by following the Linux instructions at [ollama.com](https://ollama.com/download/linux), then download the model:

```bash
ollama pull qwen2.5vl:3b
```

The Ollama service should be listening locally at `127.0.0.1:11434`.

You can check the daemon's status with the following command:

```bash
systemctl --user status ydotoold
```

## Running the application

In the `ai-remote` directory, run:

```bash
python3 main.py
```

Enter a command in Polish, select **Prepare plan**, review the proposed actions, and confirm them by clicking the button. After each set of actions, check the screen and generate a new plan so the assistant can evaluate the current view.

The **Clear plan / abort** button removes pending actions or stops the sequence after the current action is completed.

## Limitations

- The model runs on the Raspberry Pi's CPU, so responses may be slow.
- The interface is in an early stage of development. The application supports mouse clicks, text input, and specific key presses.
- You must provide confirmation before each set of actions. Always review the plan and the resulting changes on the screen.
- Do not enter passwords or sensitive data. Screenshots are sent to the local Ollama instance.
- 
