# 🛡️ Windows Fundamentals III: Windows Update, Windows Security & Data Protection

## 🎯 Overview
Securing and maintaining a Windows endpoint relies on timely patching through **Windows Update**, layered host defenses inside **Windows Security** (antivirus, firewall, application/exploit controls, and hardware-backed isolation), full-disk encryption with **BitLocker**, and point-in-time recovery via **Volume Shadow Copy Service (VSS)**.

---

## 🧠 Big-Picture Defense-in-Depth Architecture
Windows layers software patching, active threat detection, network filtering, memory protections, hardware encryption, and backup snapshots across the operating system:

```text
+-----------------------------------------------------------------------------+
|                    WINDOWS ENDPOINT DEFENSE LAYERS                          |
+-----------------------------------------------------------------------------+
|  [1. Patching]      Windows Update (Patch Tuesday, Active Hours, Pausing)   |
|  [2. Malware & AV]  Microsoft Defender (Scans, Exclusions, Folder Access)   |
|  [3. Network]       Windows Defender Firewall (Domain, Private, Public)     |
|  [4. App & Memory]  SmartScreen (Block/Warn/Off) & Exploit Protection (CFG, |
|                     DEP, ASLR)                                              |
|  [5. Hardware Root] Device Security: Core Isolation (Memory Integrity) & TPM|
|  [6. Data & Backup] BitLocker Drive Encryption & Volume Shadow Copies (VSS) |
+-----------------------------------------------------------------------------+
```

---

## 🔄 1. Windows Update & Patch Management
**Windows Update** delivers security patches, feature updates, and updates for Microsoft products such as Microsoft Defender.

* **Release Cadence (Patch Tuesday):** Regular updates are typically released on the **second Tuesday of each month** (*Patch Tuesday*), though critical out-of-band patches can be pushed immediately when urgent vulnerabilities arise.
* **Access & Management:** Located under **Settings > Update & Security > Windows Update**, or launched directly from Run/CMD via:
  ```bat
  control /name Microsoft.WindowsUpdate
  ```
* **Reboot & Deferral Behavior:** Windows 10/11 updates cannot be indefinitely ignored; users can configure **Active hours**, schedule a restart, or **Pause updates for 7 days** (or longer via Advanced options), after which the update will install and reboot automatically. In enterprise or lab environments, Group Policy / MDM settings may display *"Some settings are managed by your organization."*

---

## 🛡️ 2. Windows Security Dashboard & Status Indicators
**Windows Security** centralizes endpoint health and protection settings (note that Windows Server editions display a subset of the protection areas seen on Windows 10/11 client editions).

```text
Windows Security Status Icons:
  [Green Check]   Sufficiently protected; no recommended actions needed
  [Yellow Alert]  Safety recommendation available for review
  [Red Cross]     Warning requiring immediate user or admin attention
```

---

## 🦠 3. Virus & Threat Protection (Microsoft Defender Antivirus)
Divided into **Current threats** and **Virus & threat protection settings**:

### Scanning & Threat History
* **Quick scan:** Checks common system locations where malware typically resides.
* **Full scan:** Scans all files and running programs across the entire hard disk (can take over an hour).
* **Custom scan:** Targets specific user-selected files or folders (also accessible via right-clicking any item in Explorer and choosing *Scan with Microsoft Defender*).
* **Threat history:** Displays **Last scan** summaries, **Quarantined threats** (isolated and blocked from running until periodic removal), and **Allowed threats** (items explicitly permitted by the user—use extreme caution).

### Key Protection Settings & Ransomware Defense
| Setting / Feature | Purpose & Behavior |
| :--- | :--- |
| **Real-time protection** | Continuously locates and blocks malware from installing or executing |
| **Cloud-delivered protection** | Connects to Microsoft's cloud intelligence for faster detection of emerging threats |
| **Automatic sample submission** | Sends suspicious files to Microsoft to improve threat definitions |
| **Controlled folder access** | Core **Ransomware protection** feature (requires Real-time protection); restricts protected folders so only trusted, approved applications can modify files |
| **Exclusions** | Skips scanning for specified files/folders to prevent false positives (adds security risk if misconfigured) |
| **Protection updates** | Manually checks for updated Microsoft Defender Antivirus signature definitions |

---

## 🔥 4. Firewall & Network Protection (`wf.msc`)
A **firewall** acts as a traffic checkpoint controlling which inbound and outbound network connections are permitted across system ports.

### Windows Firewall Network Profiles
```text
Windows Defender Firewall Profiles:
 ├── Domain   --> Applied when host authenticates to a Domain Controller
 ├── Private  --> User-assigned profile for trusted home or private networks
 └── Public   --> Default profile for untrusted networks (cafes, airports, public Wi-Fi)
```

* **Per-Profile Controls:** Each profile allows toggling **Windows Defender Firewall** on/off and enabling **Block all incoming connections** (which blocks even apps on the allowed list).
* **Allowed Apps & Advanced Security:** Users can permit specific applications per profile (*Allow an app through firewall*) or open **Windows Defender Firewall with Advanced Security** (`wf.msc`) to manage granular **Inbound Rules**, **Outbound Rules**, and **Connection Security Rules** (IPsec).

---

## 🌐 5. App & Browser Control (SmartScreen & Exploit Protection)

### Microsoft Defender SmartScreen
Protects against phishing sites, malicious web downloads, and unrecognized executables by checking file and URL reputation:
* **Block:** Prevents unrecognized apps/files from running without a bypass prompt.
* **Warn (Default):** Displays the *"Windows protected your PC"* warning screen before allowing execution.
* **Off:** Disables SmartScreen checks.

### Exploit Protection
Built-in memory and binary mitigations configurable globally (**System settings**) or per-executable (**Program settings**):
* **Control Flow Guard (CFG):** Verifies control flow integrity for indirect function calls to stop control-flow hijacking.
* **Data Execution Prevention (DEP):** Prevents code execution from non-executable, data-only memory pages.
* **Mandatory ASLR (*Force randomization for images*):** Forces address space layout randomization even on binaries not compiled with `/DYNAMICBASE`.
* **Bottom-up ASLR (*Randomize memory allocations*):** Randomizes virtual memory allocation locations.

---

## 🔐 6. Device Security, TPM & BitLocker Drive Encryption

### Device Security Hardware Features
* **Core Isolation (Memory Integrity):** Uses virtualization-based security (VBS) to isolate core OS processes and prevent malicious code injection into high-security processes.
* **Security Processor (TPM):** The **Trusted Platform Module (TPM)** is a dedicated, tamper-resistant crypto-processor chip that performs hardware-based cryptographic operations and stores keys securely.

### BitLocker Drive Encryption
* **Purpose:** Protects data at rest against theft or exposure on lost, stolen, or improperly decommissioned devices.
* **TPM Integration:** Works alongside **TPM 1.2 or later** to safeguard encryption keys and verify that the system has not been tampered with offline.

---

## 💾 7. Volume Shadow Copy Service (VSS)
**Volume Shadow Copy Service (VSS)** coordinates point-in-time snapshots (*shadow copies*) of files and volumes, storing them inside the protected `System Volume Information` folder on enabled drives.

* **Capabilities (via System Protection / Shadow Copies):** Create restore points, perform system restores, revert shared folder contents to earlier timestamps, and configure/delete restore points.
* **Configuration Path:** Right-click a drive (e.g., `C:`) > **Configure Shadow Copies...** (or via *System Properties > System Protection*) to enable, schedule, or manually create snapshots.

---

## 🛡️ Security & Defensive Perspective

* **Ransomware vs. Shadow Copies (VSS):** Malware and ransomware operators routinely execute commands (such as `vssadmin delete shadows`) to wipe Volume Shadow Copies prior to encryption, preventing local recovery. Maintaining **offline/off-site backups** alongside **Controlled folder access** is essential for ransomware resilience.
* **Patching & Surface Reduction:** Enforcing regular **Patch Tuesday** updates eliminates known privilege-escalation and remote-code-execution flaws, while keeping **Real-time protection**, **SmartScreen**, **DEP/CFG/ASLR**, and **Memory Integrity** active blocks common initial-access and memory-corruption vectors.
* **Network Segmentation & Firewall Hardening:** Keeping untrusted connections assigned to the **Public** firewall profile and auditing custom **Inbound Rules** in `wf.msc` prevents unauthorized lateral movement and exposed services.
* **Physical & Offline Data Protection:** Pairing **BitLocker** with a hardware **TPM** ensures attackers with physical access to a stolen laptop drive cannot extract sensitive data or modify boot components offline.

