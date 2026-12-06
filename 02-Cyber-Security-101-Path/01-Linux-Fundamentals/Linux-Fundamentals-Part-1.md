# 🐧 Linux CLI Fundamentals: Navigation, Search & Redirection

## 🎯 Overview
The **Command Line Interface (CLI)** is a text-based environment used to control Linux systems directly through typed instructions. In cybersecurity, servers, cloud environments, and offensive/defensive tools operate primarily through the terminal because it offers speed, precision, and full control without relying on a graphical interface.

---

## 🧠 Mental Model: How You Interact with the Shell
Every terminal session follows a continuous **Input -> Execution -> Output** loop where you query the system, navigate paths, filter data, and route results:

```text
+-------------------------------------------------------------------------+
|                        LINUX TERMINAL WORKFLOW                          |
+-------------------------------------------------------------------------+
|  1. CONTEXT      --->  whoami / pwd         (Who am I? Where am I?)     |
|  2. NAVIGATION   --->  ls / cd / cat        (Explore & read files)      |
|  3. SEARCHING    --->  find / grep          (Locate files & text)       |
|  4. FLOW & I/O   --->  & / && / > / >>      (Chain & save outputs)      |
+-------------------------------------------------------------------------+
```

---

## ⚙️ Core Command Groups

### 1. Identity & Terminal Output
Before interacting with files or running tools, verify which user account you are operating under, as permissions depend directly on your active user context.

```text
User Input:   whoami
System Reply: analyst            <-- Standard Output (stdout)

User Input:   echo "Hello World"
System Reply: Hello World        <-- Printed Text
```

* **`whoami`**: Displays the active username on the machine.
* **`echo <text>`**: Prints text directly to the terminal. Wrap multi-word strings in quotes (e.g., `echo "hello world"`).
* **History Shortcut**: Use the **Up (`↑`)** and **Down (`↓`)** arrow keys to recall previously executed commands.

---

### 2. Filesystem Navigation & File Reading
On Linux terminals, directories are typically color-coded (commonly **blue**) to distinguish them from standard files.

```text
/home/analyst                        <-- pwd reveals current path
 ├── folder1/
 │    └── secret.txt                 <-- cat folder1/secret.txt
 ├── folder2/
 ├── folder3/
 └── folder4/
```

| Command | Function | Quick Memory Hook | Usage Example |
| :--- | :--- | :--- | :--- |
| `ls` | Lists files and folders in the current directory | **L**i**s**t contents | `ls` |
| `cd` | Moves into another directory | **C**hange **D**irectory | `cd folder1` / `cd /home/analyst` |
| `cat` | Prints the contents of a file to the screen | Con**cat**enate / read | `cat notes.txt` |
| `pwd` | Displays the full path of your current location | **P**rint **W**orking **D**irectory | `pwd` |

---

### 3. Searching Files vs. Searching Content
When working with large directory trees or log files spanning hundreds of lines, use dedicated search utilities instead of manual inspection:

```text
Looking for a FILE NAME?      --->  find -name passwords.txt
Looking for TEXT INSIDE file? --->  grep "ERROR" access.log
```

* **`find`**: Locates files and directories across the filesystem based on attributes like filename (`find -name passwords.txt`).
* **`grep`**: Scans **inside** files line-by-line to extract lines matching a specific pattern or keyword (`grep "password123" passwords.txt`).

---

### 4. Execution Operators & Output Redirection
Shell operators control **when** commands run and **where** their output is sent.

```text
Execution Flow:
  cmd1 &  cmd2   --> [cmd1 runs in background] ---(immediately)---> [cmd2]
  cmd1 && cmd2   --> [cmd1 finishes] ------------(if successful)---> [cmd2]

Output Redirection:
  echo "SystemLog" >  notes.txt   --> [ Overwrites entire file ]
  echo "Update"    >> notes.txt   --> [ Appends to end of file ]
```

| Operator | Category | Behavior | Example |
| :--- | :--- | :--- | :--- |
| `&` | Execution | Sends a process to run in the **background**, immediately returning terminal control | `long_script.sh &` |
| `&&` | Execution | Runs the second command **only after** the first command succeeds (sequential chain) | `cd /var/log && ls` |
| `>` | Redirection | Writes command output to a file, **overwriting** existing content | `echo hey > welcome` |
| `>>` | Redirection | Writes command output to a file, **appending** to the bottom without data loss | `echo "entry" >> notes.txt` |

---

## 🧪 Practical Lab Walkthrough

```bash
# 1. Check user identity and current directory
whoami
pwd

# 2. Move into the target directory and list contents
cd /home/analyst/lab
ls

# 3. Filter web server logs for specific indicators or requested paths
grep "404" access.log
grep "keybase.txt" access.log

# 4. Create and append data using output redirection
echo "Initial Entry" > audit.log
echo "Second Entry" >> audit.log
cat audit.log
```

---

## 🛡️ Security & Defensive Perspective

* **Privilege & Identity Verification (`whoami`):** During post-exploitation or incident response, confirming user context immediately determines whether actions execute as a low-privilege user or `root`, guiding both privilege escalation and forensic auditing.
* **Log Hunting & Anomaly Detection (`grep` on `access.log`):** Web access logs record client requests and targeted resources. Filtering logs for specific strings or sensitive filenames (such as `keybase.txt`, `.env`, or backup archives) helps analysts quickly identify directory enumeration, reconnaissance, or unauthorized access attempts.
* **Overwrite Risks (`>` vs. `>>`):** Because `>` truncates and replaces existing file contents instantly, misdirected output can wipe critical logs, scripts, or configuration files. Always verify target paths and default to `>>` when accumulating logs or notes.
* **Background Execution Monitoring (`&`):** Running tasks in the background allows long-running scripts or network tools to operate without blocking the shell, while defenders monitor unexpected background processes for unauthorized persistence or resource abuse.
