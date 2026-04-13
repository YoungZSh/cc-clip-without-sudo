<p align="center">
  <img src="docs/logo.png" alt="cc-clip logo" width="200">
</p>
<h1 align="center">cc-clip-without-sudo</h1>
<p align="center">
  <b>Paste images across SSH in remote Claude Code — no sudo, no xclip, no root access needed.</b>
</p>
<p align="center">
  <a href="https://github.com/youngzsh/cc-clip-without-sudo/releases"><img src="https://img.shields.io/github/v/release/youngzsh/cc-clip-without-sudo?color=D97706" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT"></a>
  <a href="https://go.dev"><img src="https://img.shields.io/badge/Go-1.25+-00ADD8.svg" alt="Go"></a>
  <a href="https://github.com/youngzsh/cc-clip-without-sudo/stargazers"><img src="https://img.shields.io/github/stars/youngzsh/cc-clip-without-sudo?style=social" alt="Stars"></a>
</p>

---

> **Fork of [ShunmeiCho/cc-clip](https://github.com/ShunmeiCho/cc-clip)** — adapted for environments where you have no sudo/root access (e.g., school/lab servers, shared HPC clusters). Currently only supports **Claude Code** image paste.

---

## The Problem

You're using Claude Code on a remote Linux server via SSH. You want to paste a screenshot, but:

- The server has **no xclip** installed, and you have **no sudo** to install it
- The remote clipboard is empty — no screenshots, no diagrams
- X11 forwarding is slow or unavailable

## The Solution

```text
Mac clipboard → pngpaste → cc-clip daemon (127.0.0.1:18339) → SSH tunnel → xclip shim → Claude Code
```

The "xclip shim" is a **bash script** (not real xclip) that cc-clip installs to `~/.local/bin/xclip`. It intercepts Claude Code's clipboard calls and fetches images from your Mac through the SSH tunnel. **No real xclip, no sudo, no root — everything runs in user space.**

## Prerequisites

- **Local machine:** macOS 13+
- **Remote server:** Linux (amd64 or arm64) with `curl`, `bash`, and SSH access
- **SSH config:** A Host entry in `~/.ssh/config` for your remote server

**Not required on remote:** xclip, wl-paste, X11, sudo, root access.

If you don't have an SSH config entry yet, add one:

```
# ~/.ssh/config
Host myserver
    HostName 10.0.0.1       # your server's IP or domain
    User your-username
    IdentityFile ~/.ssh/id_rsa  # optional, if using key auth
```

## Quick Start

### Step 1: Install cc-clip (on your Mac)

```bash
curl -fsSL https://raw.githubusercontent.com/youngzsh/cc-clip-without-sudo/main/scripts/install.sh | sh
```

Add `~/.local/bin` to your PATH if prompted:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

> **macOS "killed" error?** Fix: `xattr -d com.apple.quarantine ~/.local/bin/cc-clip`

### Step 2: Setup (one command)

```bash
cc-clip setup myserver
```

This single command handles everything:
1. Installs local dependencies (`pngpaste`)
2. Configures SSH (`RemoteForward`, `ControlMaster no`)
3. Starts the local daemon (via macOS launchd)
4. Deploys the xclip shim to the remote server (no sudo needed)

### Step 3: Connect and use

Open a **new** SSH session to your server:

```bash
ssh myserver
```

Then use Claude Code as normal — `Ctrl+V` now pastes images from your Mac clipboard.

> **Important:** You must connect via `ssh myserver` (the host you set up). The tunnel is established on each SSH connection.

### Verify it works

```bash
# Copy an image to your Mac clipboard first (Cmd+Shift+Ctrl+4), then:
cc-clip doctor --host myserver
```

## How It Works

```mermaid
graph LR
    subgraph local ["Local Mac"]
        A["Clipboard"] --> B["pngpaste"]
        B --> C["cc-clip daemon<br/>127.0.0.1:18339"]
    end

    subgraph remote ["Remote Linux"]
        F["Claude Code"] -- "Ctrl+V" --> E["xclip shim<br/>(bash script)"]
        E -- "curl" --> D["127.0.0.1:18339"]
    end

    C == "SSH RemoteForward" ==> D

    style local fill:#1a1a2e,stroke:#e94560,color:#eee
    style remote fill:#1a1a2e,stroke:#0f3460,color:#eee
    style A fill:#e94560,stroke:#e94560,color:#fff
    style F fill:#0f3460,stroke:#0f3460,color:#fff
```

1. Your Mac's cc-clip daemon reads the clipboard via `pngpaste` and serves images over HTTP on loopback
2. `cc-clip setup` adds `RemoteForward 18339 127.0.0.1:18339` to your SSH config
3. On the remote, a bash script named `xclip` is installed to `~/.local/bin/` — this is the shim
4. When Claude Code calls `xclip -selection clipboard -t TARGETS -o`, the shim intercepts it and fetches the image from your Mac through the SSH tunnel
5. If real xclip exists, non-image calls pass through to it; if not, the shim gracefully handles everything

## What Changed from Upstream

This fork modifies the xclip/wl-paste shim to work **without** the real binary installed:

| Behavior | Upstream (cc-clip) | This fork |
|----------|-------------------|-----------|
| Remote xclip not installed | Shim crashes: `No such file or directory` | Shim gracefully exits, Claude Code works normally |
| No sudo on remote | Cannot install xclip, image paste broken | Works out of the box |
| Doctor `path-order` check | `bash -i` noise over SSH | Uses `bash -l` to avoid terminal errors |

## Security

| Layer | Protection |
|-------|-----------|
| Network | Loopback only (`127.0.0.1`) — never exposed |
| Auth | Bearer token with 30-day sliding expiration |
| Token delivery | Via stdin, never in command-line args |
| Transparency | Non-image calls pass through to real `xclip` if installed |

## Commands

| Command | Description |
|---------|-------------|
| `cc-clip setup <host>` | **Full setup**: deps, SSH config, daemon, deploy |
| `cc-clip connect <host>` | Deploy to remote (incremental) |
| `cc-clip connect <host> --token-only` | Sync token only (fast) |
| `cc-clip connect <host> --force` | Full redeploy ignoring cache |
| `cc-clip doctor --host <host>` | End-to-end health check |
| `cc-clip service install` | Install macOS launchd service |
| `cc-clip service uninstall` | Remove launchd service |

## Configuration

| Setting | Default | Env Var |
|---------|---------|---------|
| Port | 18339 | `CC_CLIP_PORT` |
| Token TTL | 30d | `CC_CLIP_TOKEN_TTL` |
| Debug logs | off | `CC_CLIP_DEBUG=1` |

## Troubleshooting

```bash
# One command to check everything
cc-clip doctor --host myserver
```

<details>
<summary><b>Ctrl+V doesn't paste images</b></summary>

**Step-by-step verification:**

```bash
# 1. Local: Is the daemon running?
curl -s http://127.0.0.1:18339/health
# Expected: {"status":"ok"}

# 2. Remote: Is the tunnel forwarding?
ssh myserver "curl -s http://127.0.0.1:18339/health"
# Expected: {"status":"ok"}

# 3. Remote: Is the shim installed?
ssh myserver "which xclip"
# Expected: ~/.local/bin/xclip

# 4. Remote: Does the shim intercept correctly?
# (copy an image to Mac clipboard first)
ssh myserver 'CC_CLIP_DEBUG=1 xclip -selection clipboard -t TARGETS -o'
# Expected: image/png
```

If step 2 fails, open a **new** SSH connection (the tunnel is established on connect).

If step 3 fails, log out and back in, or run: `source ~/.bashrc`

</details>

<details>
<summary><b>New SSH tab says "remote port forwarding failed for listen port 18339"</b></summary>

Another SSH session is already using the tunnel. Use that session, or close it first.

If the port is stuck after a disconnect:

```bash
# Find and kill the stale process on remote
ssh -o ClearAllForwardings=yes myserver "ss -tln | grep 18339"
```

</details>

<details>
<summary><b>"zsh: killed" after installation</b></summary>

macOS Gatekeeper is blocking the binary. Fix:

```bash
xattr -d com.apple.quarantine ~/.local/bin/cc-clip
```

</details>

<details>
<summary><b>SSH ControlMaster breaks RemoteForward</b></summary>

`cc-clip setup` auto-configures this. If you set up SSH manually, add to `~/.ssh/config`:

```
Host myserver
    ControlMaster no
    ControlPath none
```

</details>

<details>
<summary><b>More issues</b></summary>

See [Troubleshooting Guide](docs/troubleshooting.md) for detailed diagnostics.

</details>

## Scope & Limitations

This fork is focused on **Claude Code image paste without sudo**. The following features from upstream are included in the codebase but **not the primary focus**:

- **Codex CLI support** (`--codex`): requires Xvfb which typically needs sudo to install
- **Windows support**: uses a different workflow (SCP upload)
- **SSH notifications**: hook-based notification bridge

For these features, see the upstream project: [ShunmeiCho/cc-clip](https://github.com/ShunmeiCho/cc-clip)

## Credits

This project is a fork of [ShunmeiCho/cc-clip](https://github.com/ShunmeiCho/cc-clip), licensed under MIT. Full credit to the original authors for the architecture and implementation.

## License

[MIT](LICENSE)
