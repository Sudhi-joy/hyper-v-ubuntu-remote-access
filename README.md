
# Hyper-V Ubuntu Remote Access Lab

## Overview

A hands-on IT support project focused on configuring
and troubleshooting remote access to an Ubuntu virtual
machine hosted on Windows Hyper-V.

## Objectives

- Configure a Linux virtual machine using Hyper-V.
- Establish remote access using SSH and RDP.
- Configure firewall rules using UFW.
- Diagnose network, authentication and permission issues.

## Environment

| Component | Technology |
|---|---|
| Host OS | Windows 11 |
| Guest OS | Ubuntu 22.04 LTS |
| Hypervisor | Microsoft Hyper-V |
| Remote CLI | OpenSSH / PowerShell |
| Remote Desktop | XRDP / Xfce |
| Firewall | UFW |

## 1. Virtual Machine Setup

Configured an Ubuntu virtual machine in Hyper-V and
verified its IP address and user information.

```bash
hostname -I
whoami
```

![Hyper-V Ubuntu](screenshots/hyper-v-ubuntu.png)

## 2. SSH Remote Access

Established an SSH connection from Windows PowerShell
to the Ubuntu virtual machine.

```powershell
ssh sudhi@192.168.211.238
```

Verified the remote system using:

```bash
whoami
hostname
hostname -I
uptime
lsb_release -a
```

![SSH Connection](screenshots/ssh-connection.png)

## 3. Firewall Configuration

Configured UFW to allow SSH and RDP connections.

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH |
| 3389 | TCP | RDP |

Verified the firewall configuration:

```bash
sudo ufw status verbose
```

![Firewall Rules](screenshots/firewall-rules.png)

## 4. Remote Desktop Access

Connected to Ubuntu using Windows Remote Desktop
Connection and XRDP.

```powershell
mstsc /v:192.168.211.238
```

![XRDP Login](screenshots/rdp-login.png)

## 5. Troubleshooting

### Issue 1: SSH Connection Timeout

**Problem:**

SSH connections to the previously used IP address
timed out.

**Investigation:**

Checked the current IP address of the virtual machine.

```bash
hostname -I
```

**Resolution:**

Used the updated IP address to establish an SSH
connection from Windows PowerShell.

### Issue 2: SSH Private Key Passphrase

**Problem:**

The existing SSH private key passphrase was unavailable.

**Resolution:**

Used password authentication as an alternative
connection method.

```powershell
ssh -o PubkeyAuthentication=no sudhi@192.168.211.238
```

**Result:**

Successfully accessed the Ubuntu terminal remotely.

### Issue 3: Hyper-V Permission Error

**Problem:**

Running Get-VM returned the following error:

```text
You do not have the required permission
to complete this task.
```

**Investigation:**

Identified insufficient Hyper-V management permissions
in the current PowerShell session.

**Resolution:**

Opened PowerShell as administrator and executed
the command again.

```powershell
Get-VM
```

**Result:**

Successfully accessed the virtual machine status.

### Issue 4: RDP Session Conflict

**Problem:**

Remote desktop access previously encountered
a session conflict.

**Investigation:**

Checked active user sessions.

```bash
loginctl list-sessions
```

**Resolution:**

Resolved the conflicting local session and
restarted the XRDP service.

```bash
sudo systemctl restart xrdp
```

### Issue 5: RDP Authentication Failure

**Problem:**

XRDP returned a login failure.

![RDP Login Error](screenshots/rdp-login-error.png)

**Investigation:**

Examined the XRDP session manager logs.

```bash
sudo tail -n 30 /var/log/xrdp-sesman.log
```

The logs revealed:

```text
pam_authenticate failed: Authentication failure
Username or password error for user: sudhipt
```

**Root Cause:**

An incorrect username was entered.

**Resolution:**

Corrected the username from sudhipt to sudhi.

**Result:**

Successfully established a remote desktop session.

![RDP Connection Success](screenshots/rdp-connection-success.png)

## Results

- Successfully accessed Ubuntu remotely using SSH.
- Successfully established an RDP desktop session.
- Verified active firewall rules.
- Diagnosed network connectivity issues.
- Resolved Hyper-V permission issues.
- Identified authentication failures through log analysis.

## Skills Demonstrated

- Windows and Linux administration
- Hyper-V virtualisation
- PowerShell
- SSH and RDP
- TCP/IP networking
- Firewall configuration
- Log analysis
- Authentication troubleshooting
- Access control
- Technical documentation

## Project Information

- Project type: Personal hands-on IT lab
- Initial implementation: August 2026
- Tested and documented: December 2026
