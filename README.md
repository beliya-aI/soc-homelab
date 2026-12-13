# SOC Homelab

A SOC lab at home. I attack my own Windows VM and check if my SIEM can detect it.

I want to learn SOC analysis by doing it: build the defense, run real attacker techniques, find them in the logs, and write detection rules for what was missed. I write down every step, including my mistakes.

## Architecture

```
Host (Windows, 16 GB RAM)
└── VirtualBox
    ├── VM 1: Wazuh server     → SIEM: collects logs, creates alerts
    └── VM 2: Windows target   → the machine that gets attacked
          ├── Sysmon            → detailed process and network logs
          ├── Wazuh agent       → sends logs to the server
          └── Atomic Red Team   → runs MITRE ATT&CK techniques
```

## Progress

| # | Part | Status |
|---|---|---|
| 01 | [Wazuh server setup](01-setup/wazuh-server.md) | Done |
| 02 | [Network isolation (Host-only)](01-setup/network-isolation.md) | Done |
| 03 | Windows VM + Sysmon + agent | Planned |
| 04 | First Atomic Red Team test → alert → analysis | Planned |
| 05 | My own Sigma rules | Planned |

## Tools

Wazuh 4.14 · VirtualBox · Windows 11 Enterprise (evaluation) · Sysmon · Atomic Red Team · Sigma

## Lab rules

- Attack tests only run inside the Windows VM, never on the host.
- The lab network is separate from my home network.
- No real passwords in this repository or in screenshots.
