# Windows 11 Imaging & Deployment Guide

## Scenario

A user's laptop has been infected with malware; the system must be securely wiped and reimaged to restore functionality and maintain network security. This guide documents the complete process from initial quarantine to final handoff to the user.

---

## Phase 1: Quarantine & Initial Response

### 1.1 Disconnect from the Network
- Unplug the Ethernet cable.
- Turn off Wi-Fi (via hardware switch or system settings).
- **Purpose:** Prevents the malware from spreading to other network devices or communicating with external command-and-control servers.

### 1.2 Document the Incident
- Record the laptop's **serial number** and **model** for inventory tracking.
- Identify the **user** who owns the laptop.
- Note the **date and time** of the incident.
- Create a ticket in the ITSM system (e.g., ServiceNow) to track the issue.

### 1.3 Boot into Safe Mode or Use a USB-Based Scanner
- Attempt to boot into Safe Mode with Networking.
- If the system is heavily compromised, boot from a trusted USB drive with an offline antivirus scanner (e.g., Windows Defender Offline, Kaspersky Rescue Disk).
- Run a full scan to identify the malware and document its name and behavior.

### 1.4 Backup Decisions
- **Do NOT automatically back up files.** The malware may have infected them.
- If critical files must be saved, scan them on a clean, isolated system before transferring.
- Use a write-blocker and image the drive for forensic analysis if required by organizational policy.

---

## Phase 2: The Wipe & Reinstall

### 2.1 Check BitLocker Status
- If the drive is encrypted with BitLocker, ensure you have the recovery key.
- If the key is lost, the data is permanently unrecoverable: proceed only with authorization.

### 2.2 Boot from the Windows 11 Installer USB
- Insert the Windows 11 installation USB.
- Boot from the USB (access boot menu via F12, ESC, or BIOS settings).
- Select **Custom: Install Windows only** (clean install option).

### 2.3 Wipe the Drive Completely
On the "Where do you want to install Windows?" screen:
1. Select each partition and click **Delete** until only "Unallocated Space" remains.
2. (Optional) Use `diskpart` with the `clean all` command to securely overwrite the drive. This is recommended for highly sensitive environments.
3. Select the unallocated space and click **Next**.
4. Windows will automatically create the necessary partitions and begin installation.

### 2.4 Post-Installation Setup
- Walk through the initial Windows setup (Region, Keyboard, Network).
- Do NOT connect to the corporate network yet. Use a wired connection if available.

---

## Phase 3: Driver Installation & Updates

### 3.1 Install Manufacturer Drivers
- Download the correct drivers from the manufacturer's website using another PC.
- Copy them to a USB drive and install them on the laptop.
- **Critical drivers:** Network, Audio, Graphics, Touchpad, Chipset.

### 3.2 Run Windows Updates
- Go to **Settings → Windows Update** and check for updates.
- Install all available updates, including security patches.
- This may require multiple reboots.

---

## Phase 4: Domain Join & Policy Application

### 4.1 Join the Domain
- Go to **Settings → Accounts → Access Work or School → Connect**.
- Select "Join this device to a local Active Directory domain."
- Enter the domain name (e.g., `company.local`) and your admin credentials.
- Wait for the join to complete and reboot.

### 4.2 Verify Group Policy Application
- Log in with a domain admin account.
- Open Command Prompt and run `gpupdate /force` to apply Group Policies.
- Check that security baselines, firewall rules, and drive mappings are correctly applied.

---

## Phase 5: Validation & Handoff

### 5.1 Test Network Connectivity
- Ping the domain controller and a few internal servers.
- Verify internet access.

### 5.2 Test User Access
- Have the user log in with their domain credentials.
- Verify that their network drives are mapped correctly.
- Check email and VPN connectivity (if applicable).

### 5.3 Re-Enable Security Features
- Re-enable BitLocker (if required by policy).
- Verify that Windows Defender and firewall are active.

### 5.4 Close the Ticket
- Update the ServiceNow ticket with the resolution.
- Document any issues encountered and how they were resolved.
- Mark the ticket as "Resolved" and notify the user.

---

## Troubleshooting Common Issues

| Issue | Likely Cause | Resolution |
| :--- | :--- | :--- |
| "No bootable device found" | Boot order is incorrect | Enter BIOS → Set USB as first boot device |
| "Missing media driver" during install | USB created for wrong partition type | Recreate USB with Rufus using GPT for UEFI or MBR for legacy |
| Machine won't join domain | DNS is not pointing to the domain controller | Set static DNS to the domain controller's IP |
| Wi-Fi driver missing after install | Windows did not include the driver | Download the driver on another PC and install via USB |
