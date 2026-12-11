# 💻 Windows Command Line (CMD) Fundamentals: System, Network, Files & Processes

## 🎯 Overview
The **Windows Command Prompt (`cmd.exe`)** provides direct text-based control over system diagnostics, network troubleshooting, filesystem navigation, and active process management—essential skills when working over remote shells or troubleshooting endpoints without a graphical interface.

---

## 🧠 Big-Picture Command Architecture
Commands executed in `cmd.exe` resolve through the system **`Path`** environment variable and organize cleanly into five operational domains:

```text
+-----------------------------------------------------------------------------+
|                       WINDOWS CMD OPERATIONAL DOMAINS                       |
+-----------------------------------------------------------------------------+
|  [System Info]      set (Path), ver, systeminfo, driverquery, chkdsk, sfc   |
|  [Networking]       ipconfig (/all), ping, tracert, nslookup, netstat -abon |
|  [Directories]      cd, dir (/a, /s), tree, mkdir, rmdir                    |
|  [File Operations]  type, more, echo >, copy, move, del / erase, * wildcard |
|  [Process & Power]  tasklist (/FI), taskkill /PID, shutdown (/r, /s, /a)    |
+-----------------------------------------------------------------------------+
```

---

## 🖥️ 1. System Information, Environment & Help Mechanics
Windows only executes commands directly by name if their executable resides in the current directory or a folder listed in the **`Path`** environment variable.

| Command | Purpose | Key Notes / Usage |
| :--- | :--- | :--- |
| `set` | Displays environment variables (including `Path=`) | Shows active search paths, `OS`, `LOGNAME`, and `NUMBER_OF_PROCESSORS` |
| `ver` | Prints the Windows OS version and build number | Quick OS version check |
| `systeminfo` | Displays detailed OS, hardware, CPU, RAM, and hotfix info | Useful for system profiling and patch-level auditing |
| `<cmd> /?` or `help` | Displays command syntax and available flags | Example: `ipconfig /?` or `help` |
| `<cmd> \| more` | Paginates long command output one screen at a time | Advance page with `Spacebar`, line with `Enter`, exit with `Ctrl + C` |
| `cls` | Clears the Command Prompt screen | Resets terminal clutter |

### Additional Maintenance & Integrity Commands
* **`driverquery`:** Lists all installed device drivers (combine with `driverquery | more` for readable paging).
* **`chkdsk`:** Scans the filesystem and disk volumes for errors and bad sectors.
* **`sfc /scannow`:** System File Checker—scans protected OS files for corruption and attempts automatic repair.

---

## 🌐 2. Network Configuration & Diagnostics

```text
Network Troubleshooting Flow:
  [Local Config]  ipconfig /all  ---> Check IP, Gateway, DHCP, DNS Servers
         │
         ▼
  [Reachability]  ping <host>    ---> Test ICMP connectivity & round-trip latency
         │
         ▼
  [Route Path]    tracert <host> ---> Trace router hops & TTL timeouts along path
         │
         ▼
  [DNS Lookup]    nslookup <host>---> Resolve domain to IP (default or custom DNS)
         │
         ▼
  [Active Ports]  netstat -abon  ---> Map listening/established ports to PIDs & EXEs
```

| Command | Purpose | Key Options & Output Details |
| :--- | :--- | :--- |
| `ipconfig` | Shows IPv4/IPv6 address, subnet mask, and default gateway | Use `ipconfig /all` to view MAC (Physical) address, DHCP lease status, and DNS servers |
| `ping <target>` | Sends ICMP echo packets to verify host reachability | Reports packet loss (%) and min/max/average round-trip time (ms) |
| `tracert <target>` | Traces the network path (up to 30 hops) to a destination | Uses incrementing TTL values; `*` indicates a hop timed out or dropped ICMP |
| `nslookup <domain>` | Queries DNS servers to resolve domain names to IP addresses | Append a custom DNS server IP (e.g., `nslookup example.com 1.1.1.1`) to compare resolution |
| `netstat` | Displays active TCP/IP connections and listening ports | Combine flags with `netstat -abon` (`-a` all/listening, `-b` binary/executable, `-o` PID, `-n` numeric IP/port) |

---

## 📁 3. Directory Navigation & Management

```text
Directory Tree Navigation:
  C:\Users\analyst
   ├── Desktop\
   ├── Documents\
   └── example\           <-- mkdir example  |  rmdir example
        └── notes.txt
```

| Command | Purpose | Equivalent / Notes |
| :--- | :--- | :--- |
| `cd` | Prints the current drive and working directory | Running `cd` without arguments acts like `pwd` |
| `cd <dir>` / `cd ..` | Enters `<dir>` or moves up one parent level (`..`) | Use `cd \` to jump directly to the root of the current drive |
| `dir` | Lists files and subdirectories in the current folder | `dir /a` reveals hidden/system files; `dir /s` searches recursively across subdirectories |
| `tree` | Renders a visual ASCII hierarchy of child directories | Great for quickly mapping folder structures |
| `mkdir <dir>` | Creates a new directory | Short for *make directory* |
| `rmdir <dir>` | Deletes a directory | Short for *remove directory* |

---

## 📄 4. File Operations & Wildcards
* **Quick file creation:** `echo Hello > hello.txt` writes text directly into a new or overwritten file.
* **Wildcard matching (`*`):** Matches multiple files sharing a pattern—for example, `copy *.md C:\Markdown` copies all `.md` files into `C:\Markdown`.

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `type <file>` | Prints the full contents of a text file to the screen | `type hello.txt` |
| `more <file>` | Displays long text files one terminal page at a time | `more large_log.txt` |
| `copy <src> <dest>` | Duplicates a file to a new name or directory | `copy test.txt test2.txt` |
| `move <src> <dest>` | Moves (or renames) a file to another path | `move test2.txt ..` |
| `del <file>` / `erase <file>` | Permanently deletes a file from the command line | `erase test2.txt` |

---

## ⚙️ 5. Process & Power Management

```text
Process Triage Workflow:
  tasklist  --->  tasklist /FI "imagename eq sshd.exe"  --->  taskkill /PID <PID>
```

| Command | Purpose | Key Options & Examples |
| :--- | :--- | :--- |
| `tasklist` | Lists running processes with `Image Name`, `PID`, `Session Name`, and `Mem Usage` | Filter long outputs using `/FI` (e.g., `tasklist /FI "imagename eq sshd.exe"`) |
| `taskkill /PID <id>` | Terminates a running process by its Process ID | Example: `taskkill /PID 4567` |
| `shutdown` | Restarts, powers off, or aborts a scheduled system shutdown | `/r` restarts, `/s` shuts down, `/a` aborts an active shutdown timer |

---

## 🧪 Practical Command Walkthrough (In-Action Scenarios)

Instead of memorizing isolated flags, see how these commands behave in a real administrative and troubleshooting session—showing both the **input command** and the **expected terminal response**.

### 1. System & Environment Discovery
Verify where Windows looks for executables, check the exact OS build, and inspect system specifications without overwhelming your terminal screen.

```bat
:: View active environment variables (check executable search paths in Path=)
C:\>set
OS=Windows_NT
NUMBER_OF_PROCESSORS=2
Path=C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;...

:: Quickly check the OS kernel version and build number
C:\>ver
Microsoft Windows [Version 10.0.17763.1821]

:: Gather full hardware, OS, and hotfix details (filtered/paginated with 'more')
C:\>systeminfo
Host Name:                 WIN-SRV-2019
OS Name:                   Microsoft Windows Server 2019 Datacenter
OS Version:                10.0.17763 N/A Build 17763
System Manufacturer:       Microsoft Corporation

:: List installed device drivers one screen at a time (Space = next page, Ctrl+C = exit)
C:\>driverquery | more
```

---

### 2. Network Configuration & Connection Auditing
Diagnose adapter settings, trace packet paths across routers, test custom DNS servers, and map open ports directly to running programs.

```bat
:: Inspect full adapter details: MAC address, DHCP lease, Gateway, and DNS servers
C:\>ipconfig /all
Ethernet adapter Ethernet:
   Physical Address. . . . . . . . . : 02-B7-DF-1D-0D-99
   DHCP Enabled. . . . . . . . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 10.10.230.237(Preferred)
   Default Gateway . . . . . . . . . : 10.10.0.1
   DNS Servers . . . . . . . . . . . : 10.0.0.2

:: Test basic reachability and latency using 4 ICMP echo requests
C:\>ping example.com
Reply from 93.184.215.14: bytes=32 time=78ms TTL=52
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

:: Trace every router hop between your host and the target ('*' = hop timed out)
C:\>tracert example.com
  1    59 ms    32 ms    42 ms  ec2-3-248-240-3.eu-west-1.compute.amazonaws.com [3.248.240.3]
  2     *        *        *     Request timed out.

:: Resolve a domain name using a specific external DNS server (Cloudflare 1.1.1.1)
C:\>nslookup example.com 1.1.1.1
Server:  one.one.one.one
Address:  1.1.1.1
Name:    example.com
Address: 93.184.215.14

:: Map all active/listening ports (-a) to executables (-b) and PIDs (-o) in numeric form (-n)
C:\>netstat -abon
  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:22             0.0.0.0:0              LISTENING       2116
  [sshd.exe]
  TCP    10.10.230.237:22       10.11.81.126:53486     ESTABLISHED     2116
  [sshd.exe]
```

---

### 3. Directory Navigation & File Lifecycle
Navigate the drive tree, reveal hidden files, create a workspace, manipulate text files using wildcards, and clean up afterward.

```bat
:: Jump to the root of C: and display a visual folder hierarchy
C:\Users\analyst>cd \
C:\>tree
Folder PATH listing
C:.
├──Users
└──Windows

:: List all files including hidden/system attributes (/a)
C:\>dir /a

:: Create a working folder, write a text file, and read its contents
C:\>mkdir C:\workspace
C:\>echo Audit Log Initialized > C:\workspace\note.txt
C:\>type C:\workspace\note.txt
Audit Log Initialized

:: Duplicate the file, batch-copy all .txt files with '*', then clean up
C:\>copy C:\workspace\note.txt C:\workspace\note_backup.txt
        1 file(s) copied.
C:\>copy C:\workspace\*.txt C:\backup\
        2 file(s) copied.
C:\>del C:\workspace\note.txt
C:\>del C:\workspace\note_backup.txt
C:\>rmdir C:\workspace
```

---

### 4. Process Filtering & Termination
Filter a noisy process list down to a specific executable name, grab its Process ID (PID), and terminate it cleanly from the command line.

```bat
:: Filter running processes (/FI) where the image name equals 'sshd.exe'
C:\>tasklist /FI "imagename eq sshd.exe"

Image Name                     PID Session Name        Session#    Mem Usage
========================= ======== ================ =========== ============
sshd.exe                      2116 Services                   0      6,992 K
sshd.exe                      2712 Services                   0      7,668 K

:: Terminate a specific target process using its PID
C:\>taskkill /PID 2712
SUCCESS: Sent termination signal to the process with PID 2712.
```


---

## 🛡️ Security & Defensive Perspective

* **Live Network & Binary Correlation (`netstat -abon`):** Running `netstat -abon` maps every listening port and active connection directly to its owning PID and executable name (such as `sshd.exe` or `lsass.exe`), enabling rapid detection of unauthorized backdoors, rogue listeners, or Command-and-Control (C2) beacons.
* **Hidden Artifact Discovery (`dir /a` & `dir /s`):** Malware and staging scripts frequently rely on hidden or system file attributes to blend into user or system directories. Combining `dir /a` and `dir /s` uncovers concealed files across directory trees during triage.
* **DNS Hijacking & Resolution Verification (`nslookup`):** Comparing default DNS responses (`nslookup domain.com`) against a known trusted resolver (`nslookup domain.com 1.1.1.1`) helps defenders verify whether local DNS settings or hosts configurations have been tampered with.
* **Process Triage & Incident Containment (`tasklist` & `taskkill`):** When investigating suspicious activity or halting an active malicious payload, filtering processes with `tasklist /FI` and terminating rogue PIDs via `taskkill /PID` provides fast containment without requiring GUI access.
