# DaaS Device Agent

Windows endpoint agent for the DaaS platform. It runs as a background Windows service
(`DaaSDeviceAgent`, LocalSystem, auto-start) and reports device telemetry, hardware
inventory, heartbeats, and location to the DaaS backend.

This repository is **distribution only** — it hosts the released binary and the installer
so managed devices can pull them without authentication. The source lives in a private
repository.

## Install

`<org-api-key>` below is the organization API key from the DaaS dashboard
(**Organizations** → key icon). It is the only required input — the backend derives the
organization from the key, and the server URL is built into the agent.

### Recommended: download, then run

Download `install.ps1` and `agent.exe` from the
[latest release](https://github.com/managedDaaS/daas-agent/releases/latest) into the same
folder, then run:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -ApiKey <org-api-key>
```

The installer self-elevates (UAC prompt) and installs the service.

### One-liner (convenient, but often blocked)

```powershell
powershell -c "$env:DAAS_API_KEY='<org-api-key>'; irm https://github.com/managedDaaS/daas-agent/releases/latest/download/install.ps1 | iex"
```

This pipes a downloaded script straight into `iex`, which many antivirus products treat as
a script-dropper signature and block before it runs. If it fails with *"the file contains a
virus or potentially unwanted software"*, that is what happened — use the download-then-run
method above instead.

## Update

Re-run the exact same command. The installer stops the service, replaces the binary, and
restarts it. Existing configuration and the device identity are preserved, so the device
keeps its history in the dashboard.

## Verify

```powershell
Get-Service DaaSDeviceAgent
```

The device also appears in the DaaS dashboard under **Devices** within one heartbeat
interval and switches to `online`.

## What it collects

Hardware identity (hostname, OS version, CPU, RAM, disk, MAC, serial), resource telemetry
(CPU/RAM/disk/battery/network/uptime), installed software inventory, and approximate
location. It does **not** capture screenshots, keystrokes, webcam, microphone, private
documents, browser cookies, or browsing history.

## Uninstall

```powershell
& "C:\Program Files\DaaS Agent\agent.exe" uninstall
```

## Notes

- 64-bit Windows only.
- The binary is not code-signed yet, so SmartScreen may warn on first run and some
  endpoint-protection products may quarantine it. If the install fails or the service will
  not start, add an exclusion for `C:\Program Files\DaaS Agent\` and retry.
- Files: config at `C:\Program Files\DaaS Agent\agent_config.json`, logs and queue at
  `C:\ProgramData\DaaSDeviceAgent\`.
