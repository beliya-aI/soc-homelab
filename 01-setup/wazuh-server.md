# 01 - Wazuh Server Setup

**Date:** 13 December 2026

Goal: build a SIEM at home, attack my own Windows VM later, and see what gets detected. This part is about getting the Wazuh server running. I also wrote down the mistakes I made.

## Setup

| | |
|---|---|
| Host | Windows, 8 cores, 16 GB RAM |
| Hypervisor | VirtualBox (first time using it) |
| Wazuh | 4.14.11, official OVA |
| Wazuh VM | 4 cores, 6 GB RAM, Bridged network |

The default is 8 GB RAM. I gave it 6 GB because the Windows VM will also need memory, and both need to run at the same time.

## Step 1 - Check virtualization

Task Manager → Performance → CPU → `Virtualization: Enabled`

VMs need the CPU's virtualization feature (VT-x / AMD-V). If it is turned off in the BIOS, VMs don't start or they are very slow. Mine was already on.

## Step 2 - Download and check the OVA

I downloaded `wazuh-4.14.11.ova` from packages.wazuh.com and checked its SHA512 hash against the one on the Wazuh website:

```powershell
certutil -hashfile "C:\Users\<me>\Downloads\wazuh-4.14.11.ova" SHA512
```

Why: if even one bit of the file changes, the hash is completely different. If the hashes match, the file was not damaged during the download and nobody changed it. Attackers sometimes share fake versions of real software, so this check is important.

### Mistake 1 - I hashed the wrong file

The browser downloaded the checksum file instead of showing it. So I had `wazuh-4.14.11.ova.sha512` in my Downloads folder, and I ran `certutil` on that file, not on the OVA.

How I noticed: the command finished at once. Hashing a file of a few GB takes minutes. Hashing a small text file takes no time.

Fix: I opened the `.sha512` file in Notepad to see the correct value. Then I ran `certutil` on the real `.ova` file. The hashes matched.

Note: the line in the file ends with `/tmp/wazuh-4.14.11-1.ova`. This is only the file name on Wazuh's server. Only the long hex string is important.

## Step 3 - Import into VirtualBox

File → Import Appliance → choose the OVA. Before starting the VM, I changed:

- **RAM → 6144 MB**
- **Display → Graphics Controller → VMSVGA** (other options can freeze the VM window)
- **System → Motherboard → Hardware Clock in UTC Time**

The UTC setting keeps the clock correct. In a SOC, time is very important. If the clock is wrong, the order of events in an attack is wrong too, and the investigation is not reliable.

## Step 4 - First login

The console user is `wazuh-user`.

### Mistake 2 - Wrong username

The first time, I typed `wazuh` as the username and got `Login incorrect`.

This failed login is now in the server's logs, and Wazuh watches its own logs too. So the first security event in this lab came from me, during the setup.

## Step 5 - Find the IP address

```bash
ip a
```

`lo` is the loopback interface, so I ignored it. On `eth0`, the `inet` line showed `192.168.1.103`. In Bridged mode, the router gives the VM an IP address like any other device at home. (Later I moved the lab to a Host-only network, see [02 - Network Isolation](network-isolation.md).)

### Mistake 3 - Keyboard layout

The VM console uses a **US keyboard layout**, but my keyboard is **Turkish Q**. Most letters are in the same place, but not all. To type `i` I had to press `ı`, and `-` is on the `*` key.

I tried to change the layout:

```bash
sudo loadkeys trq
```

Result: `loadkeys: Unable to open file: trq: No such file or directory`. This small Linux system doesn't have keyboard layout files.

**Solution:** I stopped using the VM console and connected with SSH from Windows Terminal. There, my keyboard and copy-paste work normally:

```powershell
ssh wazuh-user@192.168.1.103
```

The first time, SSH asks you to confirm the server's fingerprint. When you accept it, SSH saves it. If another machine pretends to be this server later (man-in-the-middle), the fingerprint will not match and SSH will warn you. This is also how people manage real servers.

## Step 6 - Change the default system password

Every copy of this OVA has the same default password, and every device on my home network can reach the VM. So I changed it:

```bash
passwd
```

I only used letters and numbers, because special characters are on different keys in the US layout.

## Step 7 - Open the dashboard

In the host browser: `https://192.168.1.103` → certificate warning → continue. Wazuh signs its own certificate, so the browser doesn't trust it. This is fine in a lab, but you should never ignore this warning on a real website.

### Mistake 4 - System user is not the dashboard user

I tried to log in to the dashboard with `wazuh-user` and my new password and got `Invalid username or password`.

These are two different login systems:

| Where | User | Managed by |
|---|---|---|
| VM console / SSH | `wazuh-user` | Linux (`passwd`) |
| Web dashboard | `admin` | Wazuh indexer security plugin |

`passwd` only changes the Linux user. The dashboard has its own list of users.

## Security notes and next steps

- The VM can only be reached from my home network (the router uses NAT and there is no port forwarding). SSH traffic is encrypted.
- But every device on my home network can still reach the VM.
- **Before I add the Windows VM**, I will move the lab to a separate **Host-only network**. Atomic Red Team copies real attacker actions (scanning, stealing passwords), and this traffic should not reach my home network.
- Later: SSH keys instead of passwords.
- I turn off the VMs when I don't use them. A machine that is off cannot be attacked.

## What I learned

- Check your downloads. It only takes two minutes.
- If something finishes too fast, check if it really did what you wanted.
- Different systems have different users. A login error can mean the wrong system, not the wrong password.
- If a tool causes problems, try another way. SSH fixed the keyboard problem, and it is how servers are managed in real work.

**Next:** network isolation → Windows VM → Sysmon → Wazuh agent → first Atomic Red Team test.
