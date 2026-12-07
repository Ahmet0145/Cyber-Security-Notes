# 🐧 Linux CLI Fundamentals III: Text Editors, File Transfers, Processes, Cron, Packages & Logs

## 🎯 Overview
Moving beyond basic navigation and file manipulation, day-to-day Linux administration and security operations rely on editing multi-line files, transferring data across hosts, inspecting and controlling running processes, scheduling automated tasks with `cron`, managing software repositories/packages, and analyzing rotated system logs.

---

## 🧠 Big-Picture Architecture
Every active Linux host coordinates files, processes, scheduled jobs, software packages, and logs under kernel supervision:

```text
+-----------------------------------------------------------------------------+
|                        LINUX SYSTEM OPERATIONS MAP                        |
+-----------------------------------------------------------------------------+
|  [Text Editing]     nano (beginner-friendly) | vim (modal, universal)     |
|  [File Transfer]    wget (HTTP download) | scp (SSH copy) | http.server   |
|  [Process Control]  PID, ps aux, top, kill, namespaces, systemd/systemctl  |
|  [Job Execution]    Foreground / Background (&, Ctrl+Z, fg) | cron (crontab)|
|  [Package Mgmt]     apt, /etc/apt/sources.list(.d), GPG keys, dpkg         |
|  [Log & Forensics]  /var/log, log rotation (.1, .gz), apache2/fail2ban/ufw |
+-----------------------------------------------------------------------------+
```

---

## ✍️ 1. Terminal Text Editors (`nano` vs. `vim`)
While `echo` with `>` or `>>` works for quick lines, editing multi-line configurations, notes, or scripts requires a terminal text editor.

```text
nano workflow:
  nano filename  --->  Type & edit lines directly  --->  Ctrl+X (exit) / Ctrl+O (save)

vim mental model:
  [Normal Mode] <---(Esc)--- [Insert / Command Mode (:q, :w)]
```

| Editor | Learning Curve | Key Strengths | Typical Use Case |
| :--- | :--- | :--- | :--- |
| `nano` | Easy | Clear on-screen `^` (`Ctrl`) shortcuts, intuitive line editing, quick to pick up | Fast edits to config/text files or editing `crontab` |
| `vim` | Steeper | Highly customizable shortcuts, syntax highlighting, installed across almost every Linux system | Coding, server administration, and environments where `nano` is absent |

* **Reading `nano` shortcuts:** The caret symbol `^` represents the **Ctrl** key (for example, `^X` means `Ctrl + X` to exit).
* **Vim basics:** Vim is an advanced modal editor with extensive cheatsheets and tutorials; typing `:q` and pressing `Enter` exits when no unsaved changes block it.

---

## 🌐 2. File Transfers (`wget`, `scp` & Python `http.server`)
Moving scripts, tools, or data between machines is a core task in both system administration and security testing.

```text
Download via HTTP:
  [Remote Web URL] -------------(wget <url>)-------------> [Local Machine]

Encrypted Copy via SSH:
  [Local File] -----(scp local.txt user@host:/path/)----> [Remote Host]
  [Remote File] <--(scp user@host:/path/remote.txt .)---- [Local Machine]

Quick Local File Serving:
  [./webserver dir] --(python3 -m http.server :8000)--> [Client: wget http://<IP>:8000/file]
```

| Tool / Command | Protocol / Mechanism | Direction & Syntax | Key Notes |
| :--- | :--- | :--- | :--- |
| `wget <url>` | HTTP / HTTPS | Downloads remote resource to current directory | Example: `wget https://example.com/myfile.txt` |
| `scp` | SSH (encrypted & authenticated) | **SOURCE -> DESTINATION** (`scp <src> <dest>`) | Copies files/directories to or from a remote host using `user@IP:/path` |
| `python3 -m http.server` | HTTP (port `8000` by default) | Serves files from the current directory (`0.0.0.0:8000`) | Keep the server terminal running; fetch from another shell via `wget http://<IP>:8000/<file>` |

---

## ⚙️ 3. Processes, Namespaces, Services & Job Control

### Process IDs (PIDs) & Monitoring
Every running program on the machine is a **process** tracked by the kernel with a unique **Process ID (PID)** that increments as new processes start.

| Command / Concept | What It Shows or Does | Key Details |
| :--- | :--- | :--- |
| `ps` | Lists processes in your current shell session | Shows `PID`, `TTY`, `TIME`, and `CMD` |
| `ps aux` | Shows processes across **all** users and non-session system processes | Useful for spotting daemons and background tasks (`USER`, `PID`, `%CPU`, `%MEM`, `STAT`, `COMMAND`) |
| `top` | Real-time interactive process & resource monitor | Refreshes roughly every 10 seconds; navigate rows with arrow keys |
| `PID 0` & `systemd` | Boot initialization & process management | An init process (such as `systemd`, often `PID 1`) starts at boot and spawns child processes |
| Namespaces | Kernel isolation mechanism | Partitions system resources (CPU, RAM, priority) and isolates processes so only processes in the same namespace see each other |

### Terminating Processes (`kill` & Signals)
Send termination or control signals to a process using `kill <SIGNAL_OR_DEFAULT> <PID>` (for example, `kill 1337`):

* **`SIGTERM`:** Asks the process to terminate cleanly so it can perform cleanup tasks first.
* **`SIGKILL`:** Forces immediate termination without cleanup after the fact.
* **`SIGSTOP`:** Suspends/stops a process.

### Managing Boot Services with `systemctl`
Services like web servers, databases, and file transfer servers often need to start manually or automatically at boot via `systemd` using `systemctl <option> <service>` (for example, `systemctl start apache2`):

```text
systemctl <option> <service>
 ├── start    --> Start the service now
 ├── stop     --> Stop the running service
 ├── enable   --> Enable automatic start on system boot
 ├── disable  --> Disable automatic start on system boot
 └── status   --> Check current state and health of the service
```

### Foreground vs. Background Execution
Commands can run in the **foreground** (occupying the active shell and printing output directly) or in the **background** (letting you keep using the terminal):

```text
  [Foreground] ---(append '&' OR press Ctrl+Z)--> [Background / Stopped]
        ▲                                                   │
        └───────────────────(run 'fg')──────────────────────┘
```

* **`command &`**: Launches the command in the background immediately and returns a job/process reference instead of waiting for completion.
* **`Ctrl + Z` (`T^Z`)**: Pauses/suspends the active foreground process and moves it to the background (`Stopped`).
* **`fg`**: Brings a backgrounded/suspended job back into the foreground so you can interact with it or view its output.

---

## ⏰ 4. Scheduled Tasks with `cron` & `crontab`
To run recurring commands—such as backups or maintenance tasks—on a schedule, Linux uses the `cron` daemon configured through **crontab** entries.

```text
Crontab Line Format (6 Fields):
  ┌───────────── MIN  (Minute: 0-59)
  │ ┌─────────── HOUR (Hour: 0-23)
  │ │ ┌───────── DOM  (Day of Month: 1-31)
  │ │ │ ┌─────── MON  (Month: 1-12)
  │ │ │ │ ┌───── DOW  (Day of Week: 0-7)
  │ │ │ │ │ ┌─── CMD  (Command to execute)
  ▼ ▼ ▼ ▼ ▼ ▼
  0 */12 * * * cp -R /home/user/Documents /var/backups/
```

* **Wildcard (`*`)**: Matches **any** value for that time field (for example, `0 */12 * * *` runs every 12 hours regardless of day or month).
* **Editing crontabs (`crontab -e`)**: Opens your crontab in a terminal text editor (such as `nano`). Tools like **Crontab Generator** and **Cron Guru** help verify schedules.
* **Job output**: By default, cron job output (including errors) is mailed to the owning user unless redirected (for example, `>/dev/null 2>&1`).

---

## 📦 5. Software Repositories & Package Management (`apt`)
On Debian/Ubuntu systems, **APT** (`apt`) manages software installation, removal, updates, and trusted repositories.

```text
Package & Repository Flow:
  [GPG Key]  --->  Trusted developer signature check
  [Repo List]--->  /etc/apt/sources.list & /etc/apt/sources.list.d/*.list
  [Refresh]  --->  apt update
  [Install]  --->  apt install <package>   |   [Remove] ---> apt remove <package>
```

| Command / Path | Purpose | Key Details |
| :--- | :--- | :--- |
| `/etc/apt/sources.list` & `sources.list.d/` | Repository definitions | Lists official vendor and third-party/community APT repositories (best practice: one `.list` file per extra repo) |
| `add-apt-repository` | Adds or removes PPAs/repositories | Supports removing a repo via `add-apt-repository --remove ppa:PPA_Name/ppa` |
| GPG keys & `apt-key` | Verifies package authenticity & integrity | Ensures downloaded packages match trusted developer keys (e.g., `wget -qO ... | sudo apt-key add -`) |
| `apt update` | Refreshes package index lists | Run after adding/editing a repository so `apt` knows about available packages |
| `apt install <pkg>` / `apt remove <pkg>` | Installs or removes software packages | Works alongside lower-level tools like `dpkg` while keeping tracked repos in update checks |

---

## 📜 6. System & Service Logs (`/var/log`) and Log Rotation
Logs inside `/var/log` record application, service, and operating system activity—essential for troubleshooting, performance diagnosis, and security investigations.

```text
/var/log
 ├── apache2/          --> Web server logs: access.log, error.log
 ├── fail2ban.log      --> Brute-force attempt monitoring & bans
 ├── ufw.log           --> Uncomplicated Firewall (UFW) activity
 └── rotated archives  --> file.log -> file.log.1 -> file.log.2.gz ...
```

* **Log Rotation**: The OS automatically cycles older logs into numbered or compressed archives (such as `.1`, `.2.gz`, up to `.14.gz` in high-traffic web logs) so active log files do not grow unbounded.
* **Key Security & Service Logs**:
  * **Web servers (`apache2`):** `access.log` tracks incoming client requests, while `error.log` records server errors and diagnostics.
  * **Authentication & defense (`fail2ban.log`, `ufw.log`, OS logs):** Help track brute-force activity, firewall events, and system/user actions.

---

## 🧪 Practical Command Reference

```bash
# 1. Edit files and inspect help/manuals
nano notes.txt

# 2. Download files, serve a directory over HTTP, and copy via SSH
wget [https://example.com/tool.sh](https://example.com/tool.sh)
python3 -m http.server
scp notes.txt user@192.168.1.30:/home/user/transferred.txt
scp user@192.168.1.30:/home/user/remote.txt local_copy.txt

# 3. Inspect processes, control services, and manage jobs
ps
ps aux
top
systemctl status apache2
./script.sh &
fg
kill 1337

# 4. Schedule recurring jobs with crontab
crontab -e
# Example entry (every 12 hours):
# 0 */12 * * * cp -R /home/user/Documents /var/backups/

# 5. Manage repositories/packages and inspect rotated logs
ls /etc/apt/sources.list.d
apt update
apt install package-name
apt remove package-name
ls /var/log
ls /var/log/apache2
```

---

## 🛡️ Security & Defensive Perspective

* **Plaintext Transfers vs. Encrypted Transfers (`http.server` / `wget` vs. `scp`):** Spinning up `python3 -m http.server` is fast for lab file transfers, but plain HTTP lacks encryption and authentication—making `scp` (over SSH) or integrity checks much safer across untrusted or shared networks.
* **Rogue Processes, Cron Persistence & `ps aux`:** Attackers frequently establish persistence or run unauthorized scripts via background processes, rogue services, or malicious `cron` jobs. Defenders audit `ps aux`, `systemctl` service states, and user/root `crontab` entries for unexpected commands or binaries.
* **Repository Trust & Supply Chain Integrity (GPG & `sources.list`):** Adding untrusted third-party repositories or bypassing signature verification exposes the system to supply-chain compromise. Verifying GPG keys and keeping repository definitions clean in `/etc/apt/sources.list.d/` protects package integrity.
* **Log Analysis & Anti-Tampering (`access.log`, `fail2ban.log`, `ufw.log`):** Web access logs reveal scanning, probing, and exploitation patterns, while `fail2ban` and `ufw` logs highlight brute-force pressure and blocked traffic. Because attackers may try to cover tracks or fill disk space, log rotation and centralized/protected log retention are critical for incident response.
