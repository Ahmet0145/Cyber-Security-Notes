# 🪟 Windows Fundamentals II: System Configuration, Management Consoles, CLI & Registry

## 🎯 Overview
Beyond basic desktop navigation and file permissions, administering and securing Windows systems requires diagnosing startup behavior, managing background services and scheduled tasks, inspecting audit logs and hardware/resource telemetry, using command-line diagnostics, and understanding the Windows Registry.

---

## 🧠 Big-Picture Administration Map
Administrative tools on Windows connect boot-time configuration, background services, active resource monitoring, command-line utilities, and system-wide databases:

```text
+-----------------------------------------------------------------------------+
|                    WINDOWS ADMINISTRATION & DIAGNOSTICS MAP                 |
+-----------------------------------------------------------------------------+
|  [Startup & Boot]   msconfig (General, Boot, Services, Startup, Tools)      |
|                     Startup Folder (shell:startup) | Task Manager           |
|  [System Tuning]    System Properties (Hardware, Advanced: Page File, Crash) |
|                     UAC Slider (4 levels) | Environment Variables           |
|  [Management MMC]   compmgmt (Task Scheduler, Event Viewer, Shared Folders,  |
|                     Users/Groups, Perfmon, Device Manager, Disk Mgmt, Svcs) |
|  [Resource Views]   resmon (Overview, CPU, Memory, Disk, Network)         |
|  [CLI Diagnostics]  cmd: hostname, whoami, ipconfig, netstat, net, /?, cls |
|  [Core Database]    Windows Registry (regedit) & Start Menu Tool Folders   |
+-----------------------------------------------------------------------------+
```

---

## 🛠️ 1. System Configuration (`msconfig`) & Startup Behavior
**System Configuration (`msconfig`)** is an administrative troubleshooting utility used primarily to diagnose startup and boot issues across five tabs:

```text
msconfig
 ├── 1. General   --> Normal, Diagnostic, or Selective startup selection
 ├── 2. Boot      --> Boot entries, Safe boot options, timeout, recovery settings
 ├── 3. Services  --> All system/background services (running or stopped)
 ├── 4. Startup   --> Points to Task Manager on client OS; differs on Server
 └── 5. Tools     --> Shortcuts/commands to launch built-in system utilities
```

* **Startup items nuance:** Microsoft recommends **Task Manager (`taskmgr`)** rather than `msconfig` for managing startup items on client Windows systems. On Windows Server systems, startup tabs may appear empty or absent; user-level startup entries can be inspected via the Startup folder (`Win + R` -> `shell:startup`).
* **Tools tab:** Lists built-in utilities (such as *About Windows*, *Change UAC Settings*, *Event Viewer*, *System Information*, and *System Properties*) along with their launch commands.

---

## ⚙️ 2. Advanced System Settings, UAC Levels & Environment Variables

### System Properties (`Advanced` Tab)
Opened via **View advanced system settings** (`System Properties`), the **Advanced** tab provides access to key performance and recovery controls:

* **Performance Options (`Settings`):** Configures processor scheduling and **Virtual Memory (Paging File)**—disk space used to extend physical RAM when memory pressure rises—including drive placement, initial/maximum size (in MB), and automatic sizing.
* **Startup and Recovery (`Settings`):** Controls boot OS selection, recovery timing, and **crash dump** generation (`%SystemRoot%\MEMORY.DMP`), supporting types such as *Automatic memory dump*, *Kernel memory dump*, *Small memory dump (256 KB)*, *Complete memory dump*, and *None*.

### User Account Control (UAC) Slider Levels
UAC settings control how Windows prompts before allowing system-level changes:

```text
  [Always notify]          Highest security; dims desktop (Secure Desktop) on all changes
         │
         ▼
  [Notify for apps]        Default; prompts for app changes, not Windows settings changes
         │
         ▼
  [Notify without dimming] Prompts for app changes without dimming the screen
         │
         ▼
  [Never notify]           Turns off UAC prompts (not recommended)
```

### Environment Variables
Environment variables store runtime system values—such as `%windir%` (Windows directory path), `Path` (executable search paths), `TEMP`/`TMP`, and processor details—and can be viewed in **System Information** or edited via **Environment Variables** (split into **User variables** and **System variables**).

---

## 🧩 3. Computer Management (`compmgmt`) & Built-in Consoles
**Computer Management (`compmgmt`)** groups core administrative consoles under **System Tools**, **Storage**, and **Services and Applications**:

```text
Computer Management (compmgmt)
 ├── System Tools
 │    ├── Task Scheduler           --> Time/event/logon-triggered tasks & actions
 │    ├── Event Viewer             --> 3-pane audit trail (Tree, Summary, Actions)
 │    ├── Shared Folders           --> Shares (e.g., ADMIN$, C$, IPC$), Sessions, Open Files
 │    ├── Local Users & Groups     --> Local accounts and group memberships (lusrmgr.msc)
 │    ├── Performance              --> Real-time/log telemetry via Performance Monitor (perfmon)
 │    └── Device Manager           --> Hardware device list and driver/device configuration
 ├── Storage
 │    └── Disk Management          --> Create/extend/shrink partitions, assign drive letters
 └── Services and Applications
      ├── Services                 --> Service Name, Display Name, Executable Path, Startup Type
      └── WMI Control              --> Windows Management Instrumentation (PowerShell supersedes legacy WMIC)
```

| Console / Utility | Core Purpose | Key Details |
| :--- | :--- | :--- |
| **Task Scheduler** | Automates recurring or one-time tasks | Tasks define triggers (schedule, logon, event) and actions (programs/scripts like `powershell.exe`) |
| **Event Viewer** | Reviews system activity and audit trails | Event types: *Error*, *Warning*, *Information*, *Success Audit*, *Failure Audit*; standard logs: *Application*, *Security*, *System*, plus *CustomLog* |
| **Shared Folders** | Audits network shares and active access | Displays administrative/default shares (`ADMIN$`, `C$`, `IPC$`), active `Sessions`, and `Open Files` |
| **Performance Monitor (`perfmon`)** | Tracks live or logged performance counters | Summarizes memory, network interface bytes, physical disk queue/idle metrics, and processor usage |
| **Device Manager** | Inspects and manages attached hardware | Lists disks, display/network adapters, input devices, ports, and system devices |
| **Disk Management** | Manages disks, volumes, and drive letters | Supports initializing drives, extending/shrinking partitions, and changing drive letters (e.g., `E:`) |
| **Services & WMI Control** | Controls background services and WMI | Service **Startup types** are *Automatic*, *Manual*, or *Disabled*; WMIC is deprecated in favor of PowerShell |
| **System Information (`msinfo32`)** | Displays hardware, component & OS inventory | Organized under *System Summary*, *Hardware Resources*, *Components* (including network adapter details & search bar), and *Software Environment* |

---

## 📊 4. Resource Monitor (`resmon`)
**Resource Monitor (`resmon`)** provides granular, real-time telemetry across four core subsystems—both in the **Overview** dashboard and in dedicated **CPU**, **Memory**, **Disk**, and **Network** tabs:

```text
Resource Monitor (resmon)
 ├── Overview  --> Combined snapshot of CPU, Disk, Network, and Memory
 ├── CPU       --> Processes, Services, Associated Handles, Associated Modules
 ├── Memory    --> Process working/commit sets & physical RAM bar (In Use, Modified, Standby, Free)
 ├── Disk      --> Processes with Disk Activity, active File I/O, and Storage volumes
 └── Network   --> Network process activity, connections, and TCP/IP statistics
```

* **Troubleshooting & Process Analysis:** Helps isolate per-process resource usage, inspect loaded modules and open handles, and identify unresponsive processes or file-locking conflicts.

---

## 💻 5. Command Prompt (`cmd`) Essentials
Even with graphical consoles available, **Command Prompt (`cmd`)** provides fast text-based system inspection and network troubleshooting:

| Command | Purpose | Example / Notes |
| :--- | :--- | :--- |
| `hostname` | Prints the computer's host name | `hostname` |
| `whoami` | Displays the current user (and domain/host prefix) | `whoami` |
| `ipconfig` | Shows IPv4/IPv6 address, subnet mask, and gateway info | `ipconfig` |
| `<cmd> /?` | Displays command syntax and available switches | `ipconfig /?`, `netstat /?` |
| `cls` | Clears the Command Prompt screen | `cls` |
| `netstat` | Displays active TCP/IP connections and protocol stats | Supports parameters such as `-a`, `-b`, `-e`; check syntax with `netstat /?` |
| `net` & `net help` | Manages network resources/accounts/shares/groups | `net` lists subcommands; use `net help <subcommand>` (e.g., `net help user`) rather than `/?` |

---

## 🗄️ 6. Windows Registry (`regedit`) & Start Menu Tool Folders
The **Windows Registry**—viewed or edited via **Registry Editor (`regedit`)**—is a central hierarchical database that Windows continuously references for user profiles, installed applications and file associations, UI/property settings, hardware state, and active ports.

```text
Computer (Registry Root Hives)
 ├── HKEY_CLASSES_ROOT
 ├── HKEY_CURRENT_USER
 ├── HKEY_LOCAL_MACHINE
 ├── HKEY_USERS
 └── HKEY_CURRENT_CONFIG
```

* **Accessing tools outside `msconfig`:** Many administrative utilities can be launched directly via `Run` (`Win + R`), search, or Start Menu folders such as **Windows Administrative Tools** and **Windows System**.

---

## 🛡️ Security & Defensive Perspective

* **Persistence Hunting via Startup, Services & Scheduled Tasks:** Attackers commonly establish persistence through startup folders (`shell:startup`), scheduled tasks running scripts/PowerShell commands, or services set to *Automatic*. Defenders audit scheduled tasks, service binary paths and startup types, and startup entries for unauthorized programs.
* **Event Logs, Shared Shares & Network Connections:** Reviewing *Success Audit* and *Failure Audit* entries in **Event Viewer** (especially the *Security* log), checking **Shared Folders** for unintended shares or active sessions, and running `netstat` in `cmd` help detect unauthorized remote access, lateral movement, or anomalous outbound connections.
* **Registry & UAC Tampering Risks:** Because the **Registry** governs system behavior and **UAC** controls elevation prompts, lowering UAC to *Never notify* or modifying sensitive Registry keys can weaken host defenses—requiring careful change control, backups, and monitoring.
* **Safe Administration in `regedit` and `cmd`:** Editing the Registry directly carries high operational risk if keys or values are altered incorrectly, and using PowerShell over deprecated `wmic` aligns with modern Windows administration and auditing practices.
