# Hands-On Lab: Windows Remote Access Technologies (RDP, Local Security Policy & Remote Assistance)

## 📌 Executive Summary
This repository documents a practical systems administration lab conducted in **Practice Labs**, focusing on configuring, securing, and utilizing Windows remote access solutions. 

Administrative and support personnel require secure, reliable methods to manage remote endpoints. This lab demonstrates how to establish **Remote Desktop Protocol (RDP)** connections, harden access control using **Local Security Policy**, and deliver interactive remote support using **Windows Remote Assistance**.

---

## ⚙️ Environment Topology
* **Domain Controller (`PLABDC01`):** Windows Server 2019
* **Workstation 1 (`PLABWIN10`):** Windows 10 (Domain Member Workstation)
* **Workstation 2 (`PLABWIN11`):** Windows 11 (Domain Member Workstation)

---

## 🛠️ Key Lab Exercises & Tasks

### Task 1: Establish Remote Desktop Connections (`PLABWIN10` ➔ `PLABWIN11`)
* **Objective:** Establish full administrative RDP sessions using hostname and static IP targeting, and configure local resource redirection.
* **Process:**
  1. Initiated `mstsc` (Remote Desktop Connection) from `PLABWIN10` targeting host `PLABWIN11` and IP `192.168.0.3`.
  2. Configured **Local Resources** settings:
     * Enabled local disk drive redirection (`Drives` checkbox enabled).
     * Configured remote audio redirection to play on the local client device.
  3. Verified session behavior: Connected via administrative credentials and verified single-session constraints (logging into `PLABWIN11` locally disconnected the active RDP session).

### Task 2: Secure RDP via Local Security Policy (`PLABWIN10`)
* **Objective:** Restrict remote interactive logon rights to harden endpoints against unauthorized network logons.
* **Process:**
  1. Opened `secpol.msc` (**Local Security Policy**).
  2. Navigated to `Local Policies` > `User Rights Assignment` > `Allow log on through Remote Desktop Services`.
  3. Removed default groups (`Administrators` and `Remote Desktop Users`) to enforce explicit access control.
  4. Restricted policy permissions exclusively to explicit administrative accounts (`PRACTICELABS\Administrator`).

### Task 3: Interactive Support via Windows Remote Assistance
* **Objective:** Generate and exchange session invitation tickets for attended remote troubleshooting.
* **Process:**
  1. Generated a Remote Assistance invitation file (`Invitation.msrcIncident`) on `PLABWIN10` and noted the auto-generated session password.
  2. Transferred the ticket file and encrypted password to `PLABWIN11`.
  3. Initiated the session from `PLABWIN11`, entered the session password, and accepted the inbound connection on `PLABWIN10`.
  4. Verified interactive dual-view screen sharing functionality across workstations.

---

## 🧠 Technology Comparison Matrix

| Technology | Default Port | Session Model | User Visibility | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **RDP (Remote Desktop)** | `TCP 3389` | Exclusive (Locks target screen / single session) | Hidden (Target user is logged off) | Remote Server & Workstation Administration |
| **Remote Assistance / Quick Assist** | Dynamic / `TCP 443` | Shared / Collaborative | Visible (Target user watches screen in real time) | Helpdesk & End-User Support |
| **VNC (Virtual Network Computing)** | `TCP 5900` | Shared / Pixel-based stream | Visible (Cross-platform screen mirror) | Multi-OS Support & Presentations |

> 💡 **Security Insight:** By default, RDP allows members of the local `Administrators` and `Remote Desktop Users` groups to log in. In zero-trust or tightly regulated environments, access must be narrowed down using GPO or Local Security Policy (`secpol.msc`) to enforce least-privilege administrative access.

---

## 🚀 How to Replicate
1. Launch two networked Windows 10/11 VMs on the same subnet.
2. Run `mstsc` to initiate remote desktop connections with resource sharing enabled.
3. Open `secpol.msc` to customize the `Allow log on through Remote Desktop Services` user right assignment.
4. Execute `msra.exe` to test ticket-based Remote Assistance sessions.
