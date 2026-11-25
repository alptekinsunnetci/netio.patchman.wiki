# Agent Installation

🇬🇧 **English** · 🇹🇷 [[Türkçe|Ajan-Kurulumu]]

The agent is a small program running on the managed server. It opens no port; it connects to the central server over
HTTPS, sends its inventory and picks up pending jobs.

## Linux

1. On the **Agents** page of the dashboard, create an **enrollment token**. The token is shown only once; you can give
   it an expiry and a use limit.
2. On the same page, choose the server's distribution. The command is built for it (`wget` on Debian and Alpine, `curl`
   elsewhere; **Run with sudo** if you are not root).
3. Run the command on the server to be managed:

```sh
curl -fsSL https://patchman.your-domain/downloads/install-agent.sh | \
  sudo sh -s -- --server-url https://patchman.your-domain --token <ENROLLMENT-TOKEN>
```

The server appears on the **Server Inventory** page within seconds and the first scan starts.

| Item | Details |
|---|---|
| Program | `/usr/local/bin/netio-patchman-agent` |
| Configuration | `/etc/netio-patchman/agent.env` |
| Service | systemd: `netio-patchman-agent.service`; OpenRC (Alpine): `/etc/init.d/netio-patchman-agent` |
| Logs | `journalctl -u netio-patchman-agent -f` |

![Agents](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/agents.png)

## Windows

On the Agents page, choose **Windows / Windows Server (PowerShell)** and run the generated command in a PowerShell
opened as administrator:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; & ([scriptblock]::Create((irm 'https://patchman.your-domain/downloads/install-agent.ps1').TrimStart([char]65279))) -ServerUrl 'https://patchman.your-domain' -Token '<ENROLLMENT-TOKEN>'"
```

| Item | Details |
|---|---|
| Program | `C:\Program Files\netio-patchman\netio-patchman-agent.exe` |
| Configuration | `C:\ProgramData\netio-patchman\agent.env` (SYSTEM and Administrators only) |
| Service | `netio-patchman-agent` (automatic start, restart on failure) |
| Logs | `C:\ProgramData\netio-patchman\agent.log` |

## Agent options

In `agent.env` (restart the service after a change):

| Variable | Description |
|---|---|
| `PATCHMAN_SERVER_URL` | Central server address |
| `PATCHMAN_CA_FILE` | PEM file of an internal certificate authority |
| `PATCHMAN_REMOTE_UPDATES` | With `false`, no update job from the dashboard runs (inventory only) |
| `PATCHMAN_AUTO_UPDATE` | The agent updates itself (on by default) |
| `PATCHMAN_LOCALE` | Language of the agent's job messages |
| `PATCHMAN_WINGET` | List and update winget programs on Windows (on by default) |
| `PATCHMAN_UPDATE_KEYS` | Public keys agent updates must be signed with (see below) |

## Automatic agent updates

With **Settings → Agents → Update agents automatically** on (the default), agents whose version differs from the one
the server distributes download the new version on their next connection, check its SHA-256 hash and restart. At most
25 agents update at the same time.

## Signed agent updates

With a SHA-256 check alone, whoever takes over the central server could hand every agent a binary of their own. Signed
updates close that path: you create an Ed25519 key pair away from the server (`netio-patchman-server agent-key`), sign
each agent release with it (`PATCHMAN_SIGNING_KEY=… scripts/build-agent.sh`), put the signed files into the server's
`/data/agent` folder and give the agents the public key, either in **Settings → Agents → Update signing keys** (agents
save it once at their next connection) or as `PATCHMAN_UPDATE_KEYS` in `agent.env`. Such agents then install only
newer versions signed with that key; the server cannot change the key. Until a key is set nothing changes, and agents
older than 1.1.2 keep working. The **Signed agent updates** notice on the Agents page lists the agents that still need a
key and disappears once all of them trust a matching one. Step by step:
[installation guide, Signed agent updates](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md#signed-agent-updates).

## Mass rollout, offline installation, removal

Ansible rollout, servers without internet access (`--binary`, `-Binary`) and removal:
[section 4 of the installation guide](https://github.com/alptekinsunnetci/netio.patchman/blob/main/docs/installation.md#4-installing-agents).
