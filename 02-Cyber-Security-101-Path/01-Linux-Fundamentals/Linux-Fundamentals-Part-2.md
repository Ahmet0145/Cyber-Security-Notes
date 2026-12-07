# 🐧 Linux CLI Fundamentals II: Flags, File Management, Hierarchy & Permissions

## 🎯 Overview
Beyond basic navigation, effective Linux administration and security work require modifying command behavior with **flags**, managing files and directories, understanding the **root filesystem hierarchy**, and controlling access across **users, groups, and permissions**.

---

## 🛠️ 1. Command Arguments (Flags) & Built-in Documentation
By default, Linux commands perform their standard baseline action. **Arguments** (also called **flags** or **switches**, prefixed with `-` or `--`) alter or expand what a command outputs.

```text
Command Structure:
  ls          -l          -a          /var/log
  ^           ^           ^           ^
  Command     Short Flag  Short Flag  Target Path
```

| Flag / Tool | Usage Example | Purpose |
| :--- | :--- | :--- |
| `-a` / `--all` | `ls -a` | Reveals hidden files and folders starting with a dot (e.g., `.hiddenfolder`) |
| `-lh` | `ls -lh` | Lists files in long format (`-l`) with human-readable file sizes (`-h`) |
| `--help` | `ls --help` | Displays a quick summary of supported flags and syntax directly in the terminal |
| `man` | `man ls` | Opens the full **Man**ual page for a command (scroll with arrows, exit with `Ctrl + C` or `q`) |

---

## 📁 2. File & Directory Manipulation
Linux allows creating, copying, moving, and deleting files and directories using full paths (e.g., `dir1/dir2/note`) without manually navigating into each folder.

```text
Lifecycle Operations:
  [Create]  --->  touch file.txt   (empty file)   |  mkdir folder   (directory)
  [Clone]   --->  cp src dest      (keeps source) |  cp -r dir1 dir2
  [Move]    --->  mv old new       (moves/renames)|  mv file.txt /tmp/
  [Delete]  --->  rm file.txt      (permanent)    |  rm -R folder   (recursive)
```

| Command | Meaning | Purpose | Key Notes |
| :--- | :--- | :--- | :--- |
| `touch` | Touch | Creates an empty file | Use `echo` or a text editor to populate content |
| `mkdir` | **M**a**k**e **Dir**ectory | Creates a new directory | Supports nested paths (e.g., `mkdir -p a/b/c`) |
| `cp` | **C**o**p**y | Duplicates a file or directory | Takes two arguments: `<source>` and `<destination>` |
| `mv` | **M**o**v**e | Moves or renames a file/directory | Removes the original from its previous name/location |
| `rm` | **R**e**m**ove | Deletes files or directories | Requires `-R` (recursive) to delete non-empty folders |

---

## 🌳 3. Common Root Filesystem Directories (`/`)
The Linux filesystem is structured like an inverted tree starting at `/` (**root**). Every directory under `/` serves a dedicated system role:

```text
                              / (Filesystem Root)
        ┌─────────────────────┼──────────┬─────────────────────┐
        ▼                     ▼          ▼                     ▼
      /etc                  /var       /root                 /tmp
  (System Configs)     (Variable Data) (Root Home)     (Temporary Files)
  - passwd             - /var/log      - Admin files   - World-writable
  - shadow             - backups       - Not under     - Cleared on
  - sudoers            - databases       /home/root      system reboot
```

* **`/etc` (Etcetera):** Stores core system and service configuration files, including user account definitions (`passwd`), password hashes (`shadow`), and privilege rules (`sudoers`).
* **`/var` (Variable Data):** Holds dynamic data continuously written by services and applications, most notably system and web logs inside `/var/log`.
* **`/root`:** The dedicated home directory for the `root` superuser (stored directly under `/`, not inside `/home/root`).
* **`/tmp` (Temporary):** Volatile, world-writable scratch space accessible by all users; contents are automatically wiped when the machine restarts.

---

## 🔐 4. Permissions, Users & Context Switching
Running `ls -l` exposes ten columns of metadata, starting with **file type and permissions**, **owner**, and **assigned group**:

```text
-rw-r--r--  1  analyst  security  1024  Feb 19 10:37  report.txt
│└┬┘└┬┘└┬┘     └───┬──┘ └───┬───┘
│ │  │  │          │        └── Group (assigned group permissions)
│ │  │  │          └─────────── Owner (user who owns the file)
│ │  │  └────────────────────── Others (everyone else: r--)
│ │  └───────────────────────── Group permissions (r--)
│ └──────────────────────────── Owner permissions (rw-)
└────────────────────────────── File type ('-' = file, 'd' = directory)
```

### Permission Types
* **`r` (Read):** View file contents or list directory contents.
* **`w` (Write):** Modify/delete file contents or add/remove files in a directory.
* **`x` (Execute):** Run a file as a program/script or enter a directory.

### Privilege Hierarchy & `su` (Switch User)
Linux separates administrative power from daily user accounts so standard users cannot modify system configurations or access other users' private files:

```text
  [ IT Staff / Root ]  ---(su teacher / no password needed)--->  [ Teacher ]
         ▲                                                            │
         │ (denied)                                                   ▼ (su student)
  [   Teacher       ]  <---------------(denied)---------------  [  Student  ]
```

* **`su <username>`**: Switches the active terminal session to another user account (prompts for the target user's password unless executed by `root`).
* **`su -l <username>`** (or `su - <username>`): Starts a **full login shell** for the target user, loading their environment variables, home directory, and profile settings.

---

## 🧪 Practical Lab Walkthrough

```bash
# 1. Inspect hidden files, detailed permissions, and command flags
ls -a
ls -lh
man ls

# 2. Create, copy, rename, and remove files/directories
touch draft.txt
mkdir workspace
cp draft.txt workspace/draft_backup.txt
mv draft.txt final_note.txt
rm -R workspace

# 3. Explore key system directories
ls /etc
ls /var/log
ls /tmp

# 4. Switch user context with a full login environment
su -l user2
whoami
cat important
```

---

## 🛡️ Security & Defensive Perspective

* **Hidden Artifacts (`ls -a`):** Attackers frequently prefix malicious scripts, persistence files, or staging directories with a dot (`.`) so standard `ls` listings overlook them during basic triage. Always inspect directories with `ls -la`.
* **Staging in `/tmp`:** Because `/tmp` is world-writable across nearly all Linux distributions, adversaries commonly drop enumeration scripts, payloads, or compiled exploits there. Defenders monitor `/tmp` for unexpected executables and mount it with `noexec` where possible.
* **Sensitive Targets in `/etc` & `/var/log`:** Misconfigured permissions on `/etc/shadow` or `/etc/sudoers` can lead directly to privilege escalation, while `/var/log` is the primary target for attackers attempting log tampering and the primary evidence source for SOC analysts.
* **Least Privilege & `su -l`:** Enforcing strict user/group separation prevents lateral movement between accounts. Using `su -l` ensures a clean environment transition so leftover environment variables from a previous session do not inadvertently leak paths or privileges.
