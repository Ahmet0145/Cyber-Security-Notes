# 🪟 Windows Fundamentals I: OS Architecture, NTFS, Permissions & System Tools

## 🎯 Overview
Because Windows dominates corporate endpoints and enterprise networks, understanding its core architecture, filesystem permissions, privilege boundaries, and built-in administrative utilities is essential for both system defense and security assessments.

---

## 🧠 Big-Picture Architecture
Every modern Windows endpoint organizes user interaction, storage security, privilege elevation, and runtime monitoring into distinct administrative layers:

```text
+-----------------------------------------------------------------------------+
|                        WINDOWS SYSTEM ARCHITECTURE                          |
+-----------------------------------------------------------------------------+
|  [User Interface]   Desktop, Start Menu (Tiles), Taskbar, Notification Area |
|  [File System]      NTFS (Journaling, ACLs, Compression, EFS, ADS)          |
|  [Core Directories] C:\Windows (%windir%), System32, C:\Users\<Username>    |
|  [Identity & UAC]   Administrator vs. Standard User, lusrmgr.msc, UAC Shield|
|  [Configuration]    Settings (Modern UI) vs. Control Panel (Legacy/Deep)    |
|  [Monitoring]       Task Manager (Processes, Performance, Users, Services)  |
+-----------------------------------------------------------------------------+
```

---

## 📜 1. Windows Evolution & Editions
Dating back to 1985, Windows has evolved through several major desktop and server milestones:

```text
1985       XP          Vista          Win 7         Win 8.x      Win 10       Win 11 / Server 2025
─┼──────────┼───────────┼──────────────┼──────────────┼────────────┼───────────┼──────────────────►
 Early OS  Long-lived  Overhaul;     Enterprise    Short-lived  EOL: Oct    Current Desktop (Home/Pro)
           classic     phased out    workhorse     touch-first  14, 2025    & Server OS
```

* **Desktop Editions:** Windows 11 ships primarily in **Home** and **Pro** editions (Pro adds enterprise management, BitLocker, and domain/Hyper-V capabilities).
* **Server Editions:** Enterprise infrastructure commonly runs **Windows Server** releases (such as Windows Server 2019 through Windows Server 2025).

---

## 🖥️ 2. Desktop Environment & Navigation
The Windows Graphical User Interface (GUI) consists of seven primary workspace components:

```text
+-----------------------------------------------------------------------+
|  [1. Desktop]                                                         |
|     - Shortcuts, folders, context menu (Sort, New, Display/Personalize)|
|                                                                       |
|  +-------------------+                                                |
|  | [2. Start Menu]   |  Left: Power/Settings/Profile                  |
|  |  - Pinned/Recent  |  Center: Alphabetical App List (A-Z jump grid) |
|  |  - App List       |  Right: Customizable Live/App Tiles            |
|  |  - Tiles          |                                                |
|  +-------------------+                                                |
|  [Start] [3. Search] [4. Task View] [5. Taskbar] [6. Toolbars] [7.Tray]|
+-----------------------------------------------------------------------+
```

* **Display & Personalization:** Right-clicking the desktop opens display resolution/multi-monitor settings and wallpaper/theme options (note that display scaling/resolution options are locked during Remote Desktop sessions).
* **Start Menu Layout:** Divided into quick-access profile/power controls, an alphabetical application list (with an A–Z jump grid), and customizable **Tiles** on the right.
* **Taskbar & Notification Area (System Tray):** Displays active windows with hover thumbnail previews alongside system status icons (clock, network, audio).

---

## 💾 3. The NTFS File System & Permissions
Modern Windows installations use **NTFS (New Technology File System)** rather than legacy **FAT16/FAT32** (still common on USB drives and SD cards) or **HPFS**.

### Key NTFS Advantages
* **Journaling:** Tracks filesystem changes in a log so volumes can recover cleanly after unexpected crashes or power loss.
* **Large File Support:** Supports files larger than the 4 GB FAT32 limit.
* **Granular Security:** Enforces per-file and per-folder Access Control Lists (ACLs).
* **Built-in Compression & Encryption:** Supports native folder/file compression and **Encrypting File System (EFS)**.

### Standard NTFS Permissions (`Properties > Security`)
| Permission | Folder Behavior | File Behavior |
| :--- | :--- | :--- |
| **Read** | View and list files and subfolders | View and open file contents |
| **Write** | Create new files and subfolders | Modify/write data to the file |
| **Read & Execute** | View/list contents and traverse folders (inherited) | View file contents and run executables/scripts |
| **List Folder Contents** | View/list files and subfolders (inherited by folders only) | *N/A* |
| **Modify** | Read, write, and delete the folder and its contents | Read, write, and delete the file |
| **Full Control** | Read, write, modify, delete, and change permissions | Read, write, modify, delete, and change permissions |

### Alternate Data Streams (ADS)
**Alternate Data Streams (ADS)** are an NTFS-specific file attribute allowing a single file to contain multiple data streams beyond its primary `$DATA` stream:
* **Legitimate Use:** Windows writes Zone.Identifier ADS metadata to downloaded files to mark that they originated from the Internet.
* **Visibility:** Standard File Explorer does not display ADS; analysts inspect them using **PowerShell** or specialized utilities.

---

## 📂 4. Core System Directories & Environment Variables
Windows organizes core OS binaries and user profiles under predictable paths:

```text
C:\
 ├── Windows\  (%windir%)        <-- Core operating system files
 │    └── System32\              <-- Critical OS binaries, DLLs, & admin tools
 └── Users\
      ├── Administrator\
      └── <Username>\            <-- Desktop, Documents, Downloads, Music, Pictures
```

* **`C:\Windows` (`%windir%`):** Stores the core operating system. The system environment variable `%windir%` dynamically resolves to this folder regardless of drive letter.
* **`C:\Windows\System32`:** Houses critical system libraries and administrative executables; deleting or altering files here can render Windows unbootable.
* **`C:\Users\<Username>`:** Created automatically during a user's first interactive login via the **User Profile Service**, containing personal subdirectories (`Desktop`, `Documents`, `Downloads`, etc.).

---

## 🔐 5. User Accounts, Groups & User Account Control (UAC)

### Account Types & Local Management (`lusrmgr.msc`)
* **Administrator:** Full system control—can install software, modify system-wide settings, and manage users/groups.
* **Standard User:** Restricted to personal files and non-system tasks; cannot modify global system configurations.
* **Local Users and Groups (`lusrmgr.msc`):** Launched via `Win + R` (`Run`), providing full visibility into local accounts (`Users`) and permission-granting security groups (`Groups`). Users inherit all permissions assigned to any group they belong to.

### How User Account Control (UAC) Works
Even when logged in as an Administrator, Windows runs daily tasks (browsing, editing documents) with **standard-level tokens** to limit malware impact:

```text
  [Standard User / Non-Elevated Admin Session]
                       │
        Launches Installer / Admin Action (Shield Icon)
                       │
                       ▼
           [ UAC Elevation Prompt ]
       ├── Valid Admin Credentials / Approval ──► Runs with Elevated Privileges
       └── Denied / Timeout                   ──► Execution Blocked
```

* **Shield Icon:** Indicates that an executable requires elevated privileges.
* **Prompt Behavior:** Standard users must enter an Administrator username and password; administrators receive a consent prompt (by default, the built-in local `Administrator` account bypasses UAC prompts).

---

## ⚙️ 6. System Configuration & Runtime Monitoring

### Settings vs. Control Panel
| Interface | Era & Design | Primary Role | Examples |
| :--- | :--- | :--- | :--- |
| **Settings** | Introduced in Windows 8; primary UI in Windows 10/11 | Modern day-to-day system configuration | Display, Personalization, Accounts, Windows Update, Privacy |
| **Control Panel** | Legacy administrative interface | Deep/advanced system management | `Programs and Features` (installed software audit), `Network Connections` (`Change adapter options`) |

### Task Manager
Opened by right-clicking the Taskbar (or `Ctrl + Shift + Esc`), **Task Manager** defaults to **Simple View**; clicking **More details** unlocks full administrative tabs:
* **Processes:** Active foreground apps and background processes with real-time CPU, Memory, Disk, and Network usage.
* **Performance:** Live utilization graphs for CPU, RAM, storage, and network interfaces.
* **Users:** Active logged-in user sessions and per-user resource consumption.
* **Details & Services:** Low-level process IDs (PIDs), executable names, and Windows background services.

---

## 🛡️ Security & Defensive Perspective

* **Principle of Least Privilege & UAC:** Running daily operations under a Standard User account—or keeping UAC enabled for Administrator accounts—prevents drive-by downloads and user-level malware from silently modifying `C:\Windows\System32` or installing persistence mechanisms.
* **ADS Malware Concealment:** Adversaries have historically abused NTFS **Alternate Data Streams (ADS)** to hide payloads or scripts inside benign-looking files without altering their visible file size in File Explorer. Incident responders audit suspicious files with PowerShell (`Get-Item -Path <file> -Stream *`).
* **Auditing Installed Software & Local Groups:** Reviewing `Control Panel > Programs and Features` and `lusrmgr.msc` helps defenders spot unauthorized remote access tools, unapproved software, or rogue accounts added to the local `Administrators` group.
* **Process Triage in Task Manager:** Inspecting the **Details** and **Processes** tabs reveals anomalous background processes, high resource spikes (such as cryptominers), or masquerading binaries running outside expected paths.
