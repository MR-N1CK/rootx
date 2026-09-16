# 👻 RootX — Linux In-Memory Persistence & Anti-Forensics Lab

[![Language](https://img.shields.io/badge/Language-Bash%20%7C%20Linux%20Internals-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20x86__64-E95420?style=for-the-badge&logo=linux&logoColor=white)](https://kernel.org)
[![Techniques](https://img.shields.io/badge/Persistence-65%2B%20Techniques-red?style=for-the-badge)](https://attack.mitre.org)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-Defense%20Evasion-orange?style=for-the-badge)](https://attack.mitre.org)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

An advanced offensive and defensive research framework demonstrating **65+ specialized Linux persistence vectors**, **memory-only payload residency**, **process masquerading**, and **anti-forensic log hygiene**.

Built for cybersecurity researchers, malware analysts, and blue team detection engineers to simulate real-world advanced persistent threats (APTs) and design resilient `auditd`, `eBPF`, and filesystem integrity monitoring rules.

---

## ⚡ Core Research Modules

- 🧠 **Memory-Only Ingestion:** Executes payloads strictly within volatile Linux RAM (`/dev/shm`, `memfd_create`) leaving zero residual disk traces on the root filesystem.
- 🔄 **65+ Multi-Layered Persistence Vectors:**
  - **System Initialization:** Systemd services, user generator units, SysV init scripts, rc.local.
  - **Task Schedulers:** User & system crontabs, `/etc/cron.*` directories, systemd timers, at daemon.
  - **User Session & Shell Hooks:** `.bashrc`, `.bash_profile`, `/etc/profile.d/`, PAM authorization hooks, SSH authorized keys command wrappers.
  - **Kernel & Dynamic Linker:** `/etc/ld.so.preload` hooking, udev event rules, kernel module triggers.
- 🎭 **Process Camouflage:** Masquerades running processes as legitimate kernel worker threads (`[kworker/0:1-events]`) and sanitizes `/proc/[pid]/cmdline`.
- 🧹 **Anti-Forensic Sanitization:** Timestamp stomping (`touch -r`), terminal history blinding (`HISTFILE=/dev/null`), and selective log neutralization.

---

## 🏗️ Execution Workflow

```mermaid
flowchart TD
    START["Payload Initialization"] --> MEM["Memory-Only Allocation (/dev/shm)"]
    MEM --> MASK["Process Camouflage & PR_SET_NAME"]
    
    MASK --> PERSIST{"Persistence Selection Layer"}
    PERSIST -->|Vector A| CRON["User & System Crontabs"]
    PERSIST -->|Vector B| SYSTEMD["Systemd User Services & Timers"]
    PERSIST -->|Vector C| SHELL["Profile / Shell Hook Injection"]
    PERSIST -->|Vector D| UDEV["Dynamic Linker & Udev Rules"]
    
    CRON --> HYGIENE["Anti-Forensics & Log Sanitization"]
    SYSTEMD --> HYGIENE
    SHELL --> HYGIENE
    UDEV --> HYGIENE
    
    HYGIENE --> AUDIT["Blue Team Detection & Rule Verification"]
```

---

## 🎯 MITRE ATT&CK® Matrix

| Technique ID | Tactic | Description | Detection Challenge |
| :--- | :--- | :--- | :--- |
| **[T1543.002](https://attack.mitre.org/techniques/T1543/002/)** | Persistence | Systemd Service | Obfuscated unit files and dynamically generated timer triggers |
| **[T1053.003](https://attack.mitre.org/techniques/T1053/003/)** | Persistence | Cron Scheduled Task | Hidden entries across spool directories and `/etc/cron.d/` |
| **[T1546.004](https://attack.mitre.org/techniques/T1546/004/)** | Persistence | Unix Shell Configuration | Shell function wrappers and sourcing remote stealth scripts |
| **[T1036.004](https://attack.mitre.org/techniques/T1036/004/)** | Defense Evasion | Masquerade Task or Process | Forging process titles to resemble legitimate Linux kernel workers |
| **[T1070.003](https://attack.mitre.org/techniques/T1070/003/)** | Defense Evasion | Clear Command History | Unsetting shell memory buffers and redirecting history to `/dev/null` |

---

## 🔬 Lab Usage (Authorized Research Only)

```bash
# Clone the showcase repository
git clone https://github.com/Mr-N1ck/rootx.git
cd rootx

# Inspect available persistence modules
chmod +x worm-4.sh
./worm-4.sh --help
```

---

## 🎥 Proof of Concept & Artifact Verification

> **Note:** Screenshots, detection logs from Wazuh/auditd, and execution recordings are documented in [`docs/`](docs/) and [`poc/`](poc/).

<!-- User Demo Placement Zone -->
```
[ Drop your demo.gif or demo.mp4 recording here: docs/demo.gif ]
```

---

## ⚖️ Legal & Ethical Policy

**RootX is developed exclusively for authorized research, purple team exercises, and defensive validation.** It is intended solely for security professionals testing environments they own or have formal authorization to audit. Unauthorized access or execution on unapproved systems violates international computer crime legislation.

**Author:** Prince Gaur ([LinkedIn](https://www.linkedin.com/in/mr-n1ck/) · [GitHub](https://github.com/Mr-N1ck))
