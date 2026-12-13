# 02 - Network Isolation

**Date:** 13 December 2026

Goal: move the Wazuh server out of my home network and into a closed virtual network. Later, Atomic Red Team will run real attacker techniques (scanning, stealing passwords) in this lab. This traffic should not reach my home network.

## Before and after

| | Before | After |
|---|---|---|
| Network mode | Bridged | Host-only |
| Wazuh IP | 192.168.1.103 | 192.168.56.101 |
| Who can reach it | Every device on my home network | Only my host and the lab VMs |
| Internet access | Yes | No |

Companies do the same thing: test systems are kept separate from the main network. This is called network segmentation.

## Step 1 - Shut down Wazuh correctly

From SSH:

```bash
sudo poweroff
```

Wazuh writes to its database (the indexer) all the time. If I close the window like pulling the power cable, the database can be damaged. `poweroff` stops the services first.

## Step 2 - Check the Host-only network

VirtualBox → File → Tools → Network Manager → Host-only Networks.

| Setting | Value |
|---|---|
| Name | VirtualBox Host-Only Ethernet Adapter |
| IPv4 | 192.168.56.1/24 |
| DHCP server | Enabled |

This adapter is a virtual network card on my Windows host. The host joins the closed network as `192.168.56.1`. The DHCP server gives IP addresses to the VMs automatically, like a router does at home. Everything was already set correctly, so I didn't change anything.

## Step 3 - Change the Wazuh network adapter

Wazuh VM → Settings → Network → Adapter 1 → Attached to: **Host-only Adapter** → VirtualBox Host-Only Ethernet Adapter.

## Step 4 - Find the new IP

I didn't know the new IP, so I couldn't use SSH yet. I logged in from the VirtualBox console window and ran:

```bash
ip a
```

`eth0` → `inet 192.168.56.101/24`. The VirtualBox DHCP server gave Wazuh the first free address in the network.

## Step 5 - Test the isolation

```bash
ping -c 3 8.8.8.8
```

`-c 3` sends 3 packets and stops. This test should fail, and it did: Wazuh cannot reach the internet. Here, a failed test means the isolation works.

## Step 6 - Connect from the new address

```powershell
ssh wazuh-user@192.168.56.101
```

SSH asked to confirm the fingerprint again. The machine is the same, but SSH saves fingerprints by address, and this address was new.

Dashboard: `https://192.168.56.101`

## Step 7 - Change the dashboard password

Before adding a second VM to this network, the dashboard should not use the default password anymore.

### Note - The admin user is reserved

The dashboard has a "Reset password" screen, but it doesn't work for `admin`. The error is `Resource 'admin' is reserved`. The security plugin protects system users, so they can only be changed on the server. This makes sense: other Wazuh parts also use the `admin` user to talk to each other. If only the dashboard changed it, those parts would stop working.

The correct way is the Wazuh password tool, from SSH:

```bash
sudo bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh -u admin -p '<NEW_PASSWORD>'
```

- Password rules: 8-64 characters, uppercase, lowercase, a number and one of `.*+?-`
- Single quotes stop the shell from reading `*` or `?` as wildcards
- The tool updates the password everywhere it is used, and restarts the services

While the services restart, the dashboard shows `Wazuh dashboard server is not ready yet`. After that, my normal browser window showed `500 Internal Server Error`. The reason was the old session cookie: the browser was still sending a session made with the old password. A private window worked, and clearing the cookies for the site fixed the normal window.

## Result

- Wazuh is only reachable from my host and the lab network.
- My home network cannot see the lab.
- The lab cannot reach the internet.
- No default passwords are left on the server.

**Next:** Windows target VM → Sysmon → Wazuh agent.
