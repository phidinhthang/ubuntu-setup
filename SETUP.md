# New Instance Setup Guide

Reproducible setup for a Vast.ai Ubuntu 20.04 GPU instance.
Base image assumed: NGC/CUDA with CUDA 12.4 and GPU drivers pre-installed.

---

## 1. Create user

Vast.ai instances start as `root`. Create a regular user first:

```bash
useradd -m -s /bin/bash -u 1000 dinhthang
usermod -aG sudo dinhthang
echo "dinhthang ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers
```

Switch to the user for the rest of setup, or run as root and fix ownership at the end.

---

## 2. System packages

```bash
sudo apt-get update -qq
sudo apt-get install -y \
  build-essential cmake git curl wget \
  tmux vim fzf \
  dbus-x11
```

---

## 3. uv (Python package manager)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env  # or re-login
```

---

## 4. Claude Code

```bash
# Requires Node.js
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
npm install -g @anthropic-ai/claude-code
```

---

## 5. fzf shell integration

If fzf was installed via apt but shell integration is missing:

```bash
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install --all
```

---

## 6. tmux-resurrect

```bash
git clone https://github.com/tmux-plugins/tmux-resurrect ~/tmux-resurrect
```

---

## 7. Shell configuration

`~/.bashrc` additions (append to end):

```bash
export HOME=/home/dinhthang
export PS1='\[\e[1;32m\]\u@\h\[\e[0m\]:\[\e[1;34m\]\w\[\e[0m\]\$ '

[ -f ~/.fzf.bash ] && source ~/.fzf.bash
export PATH="$HOME/.local/bin:$PATH"

export CUDA_HOME=/usr/local/cuda-12.4
export PATH=$CUDA_HOME/bin:$PATH

# Add secrets below — do not commit
# export HF_TOKEN=...
```

`~/.tmux.conf`:

```
run-shell ~/tmux-resurrect/resurrect.tmux
```

---

## 8. SSH keys

Generate a new key pair:

```bash
ssh-keygen -t ed25519 -C "dinhthang" -f ~/.ssh/id_ed25519
```

Add the public key to any services that need it (GitHub, remote servers, etc.).

---

## 9. NoMachine (remote GUI access)

See [`../nomachine-setup/NOMACHINE_SETUP.md`](../nomachine-setup/NOMACHINE_SETUP.md)
for the full guide.

Quick summary:

```bash
# Install desktop + NoMachine
DEBIAN_FRONTEND=noninteractive sudo apt-get install -y xfce4 xfce4-goodies dbus-x11 xorg
wget -q "https://download.nomachine.com/download/9.5/Linux/nomachine_9.5.7_2_amd64.deb" -O /tmp/nomachine.deb
sudo dpkg -i /tmp/nomachine.deb

# Configure for headless container
sudo sed -i 's|DefaultDesktopCommand "dbus-launch --exit-with-session gnome-session --session=ubuntu"|DefaultDesktopCommand "dbus-launch --exit-with-session startxfce4"|' /usr/NX/etc/node.cfg
sudo sed -i 's|CommandStartGnome "dbus-launch --exit-with-session gnome-session --session=ubuntu"|CommandStartGnome "dbus-launch --exit-with-session startxfce4"|' /usr/NX/etc/node.cfg
sudo sed -i 's|#DisplayServerPriority realtime|DisplayServerPriority normal|' /usr/NX/etc/node.cfg
sudo sed -i 's|#DisplayAgentPriority realtime|DisplayAgentPriority normal|' /usr/NX/etc/node.cfg

# Start DBus and NoMachine
sudo mkdir -p /var/run/dbus && sudo dbus-daemon --system --fork
sudo /usr/NX/bin/nxserver --restart
```

> ⚠️ **Never** add `/usr/NX/lib` to system ldconfig — it breaks PAM, sudo, and SSH.
> See the full guide for details.

---

## 10. Verify

```bash
nvcc --version          # CUDA compiler
nvidia-smi              # GPU visible
python3 --version       # Python
uv --version            # uv
claude --version        # Claude Code
tmux -V                 # tmux
sudo /usr/NX/bin/nxserver --status  # NoMachine
```
