# server-kit

A small-business server on one Ubuntu 24.04 machine: private network over Tailscale, public endpoints through a Cloudflare Tunnel, Docker for apps, and a locked-down firewall and SSH.

**Status: early.** This repo holds the config files taken from a server I run every day. The one-command installer that sets all of this up is still being built and is not published yet. Until then, the steps below are manual.

## What's inside

| Path | Goes to | What it does |
|---|---|---|
| `config/ssh/00-hardening.conf` | `/etc/ssh/sshd_config.d/` | Key-only SSH, no password logins |
| `config/apt/docker.sources` | `/etc/apt/sources.list.d/` | Docker package source |
| `config/apt/tailscale.list` | `/etc/apt/sources.list.d/` | Tailscale package source |
| `config/apt/cloudflared.list` | `/etc/apt/sources.list.d/` | cloudflared package source |
| `config/apt/20auto-upgrades` | `/etc/apt/apt.conf.d/` | Daily security updates |
| `config/sysctl/99-swap.conf` | `/etc/sysctl.d/` | Use swap only under memory pressure |
| `config/docker/daemon.json` | `/etc/docker/` | Log rotation and Docker network ranges |
| `config/cloudflared/*` | `/etc/systemd/system/` | Cloudflare Tunnel service and daily update timer |
| `config/cron/*` | `/etc/cron.d/` | Weekly and daily cleanup of old Docker images and build cache |
| `config/firewall/ufw-rules.txt` | run as commands | Firewall open only to Tailscale |
| `config/mail/msmtprc.example` | `/etc/msmtprc` | Outgoing mail for server reports |

## Manual setup

Run as root on a fresh Ubuntu 24.04 server.

1. Add your SSH public key to `~/.ssh/authorized_keys` and check you can log in with it. Then copy `config/ssh/00-hardening.conf`, run `sshd -t`, and `systemctl reload ssh`.
2. Add the signing keys for Docker, Tailscale and cloudflared as their docs describe ([Docker](https://docs.docker.com/engine/install/ubuntu/), [Tailscale](https://tailscale.com/kb/1187/install-ubuntu-2404), [cloudflared](https://pkg.cloudflare.com/)). Copy the files from `config/apt/`, then `apt update && apt install docker-ce tailscale cloudflared unattended-upgrades`.
3. Run `tailscale up` and log in to your Tailscale network.
4. Copy `config/docker/daemon.json` and restart Docker. The `sysbox-runc` entry assumes [Sysbox](https://github.com/nestybox/sysbox) is installed; delete that block if you don't use it.
5. Create your tunnel in Cloudflare, put its `config.yml` in `/etc/cloudflared/`, copy the unit files from `config/cloudflared/`, then `systemctl daemon-reload && systemctl enable --now cloudflared cloudflared-update.timer`.
6. Copy `config/sysctl/99-swap.conf` and run `sysctl --system`. Copy `config/cron/*` to `/etc/cron.d/`.
7. Firewall: `ufw default deny incoming`, `ufw default allow outgoing`, `ufw allow OpenSSH`, then the commands in `config/firewall/ufw-rules.txt`, then `ufw enable`. Once you can SSH in over the Tailscale address, you can remove the OpenSSH rule.

## What's next

- One installer script that does the steps above and makes no changes when run a second time.
- Nightly encrypted backups with restic.
- Apps that run on top: an open-source CRM, an AI receptionist and an assistant for small business owners.

## License

MIT
