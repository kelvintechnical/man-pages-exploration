# Lab: Exploring Manual Pages — `man`

**Series:** linux-ops-mastery — RHCSA Documentation Tools
**Subjects covered:** `man` as the primary documentation interface, section numbers (1–9 and `n`, `l`, `p`), `man -k` (same as `apropos`), `man -f` (same as `whatis`), `man -a` (all matching pages), `man -w` / `man -aw` (path to man page source), `MANSECT` / `MANPATH` environment variables, searching inside a man page (`/`, `?`, `n`, `N` — because `man` uses `less`), `man man` for the meta-manual, `mandb` for rebuilding the `whatis` database, compressed man pages under `/usr/share/man`, and the relationship between `man`, `mandoc`, `groff`, and `systemd` unit docs (`man systemd.unit`)
**Career arcs covered:** RHCSA (find correct flags under pressure), RHCE (read `ansible-doc` and module man pages), SRE (read `man systemd.*`, `man nsswitch.conf`, `man resolv.conf`), DevOps (read `man docker-run`, `man podman-run`), AI/MLOps (read `man nvidia-smi`, `man numactl`)
**Prerequisite:** Lab 20 (`less` — same keystrokes inside `man`)
**Time Estimate:** 25 to 35 minutes
**Difficulty arc:** Task 1 foundation (open + scroll) · 2 sections and disambiguation · 3 path discovery (`-w`) · 4 keyword search (`-k`) · 5 `MANSECT` + `mandb` · 6 RHCSA exam-realistic capstone

---

## Objective

Open any manual page, navigate it as fast as you navigate code, and know which **section** to read when multiple pages share the same name (`passwd` is both a command and a file format). By the end of this lab `man` is your first stop — not Google — for authoritative syntax.

The capstone is an exam-realistic prompt: *"Display the man page for `passwd` from section 5 (file format) and section 1 (user command) in sequence. Show where each page lives on disk. Rebuild the `whatis` database with `mandb` and confirm `man -f passwd` lists both."*

> **Lab safety note:** Read-only. `mandb` updates the index cache (requires `sudo`).

---

## Concept: Man Pages Are Organized by *Section*, Not Alphabet

The same name can appear in different sections with completely different meanings:

```
   Section 1  — User commands          (ls, grep, passwd)
   Section 2  — System calls            (open, fork)
   Section 3  — Library calls          (printf, pthread_create)
   Section 4  — Special files          (/dev/tty)
   Section 5  — File formats           (/etc/passwd, sshd_config)
   Section 6  — Games                  (rare today)
   Section 7  — Miscellaneous        (regex, groff, man)
   Section 8  — System administration  (mount, fdisk, ip)
   Section 9  — Kernel routines        (driver internals)
```

Invoke explicitly: `man 5 passwd` vs `man 1 passwd`. Without a section, `man` picks the **first** match in your configured section order (`MANSECT`).

> **Why this matters:** The classic exam trap is `man passwd` when the question is about `/etc/passwd` fields — that's **section 5**, not section 1.

---

## 📜 Why `man` Exists — The Story

Unix manuals began as printed *Programmer's Manual* volumes in the early 1970s. `man` (1971) brought those pages onto the terminal via `nroff`/`troff` formatting. Today the **man-pages** project (Linux Documentation Project lineage) ships thousands of pages; RHEL adds vendor-specific pages for Red Hat tools.

`man-db` (Debian lineage, now universal on Linux) provides the `man`, `whatis`, `apropos`, and `mandb` commands and maintains the `/var/cache/man/index.db` (or `/var/lib/man-db`) fast index.

> **The point of the story:** `man` is the *contract* between the OS vendor and you. If `man` says a flag exists, the binary must honor it on that OS release.

---

## 👪 The Man Family — Who Lives There

| Tool | Notes |
|---|---|
| `man TOPIC` | Open first matching page |
| `man N TOPIC` | Open section N explicitly |
| `man -a TOPIC` | Walk through every matching section interactively |
| `man -k KEYWORD` | Keyword search (same as `apropos`) |
| `man -f NAME` | One-line summary (same as `whatis`) |
| `man -w TOPIC` | Print filesystem path to the man page source |
| `man -aw TOPIC` | Print *all* paths for all sections |
| `man man` | The manual about manuals |
| `mandb` | Rebuild `whatis` / `apropos` index |
| `manpath` | Show effective `MANPATH` |
| `help COMMAND` | Bash builtin help (not man) |
| `info TOPIC` | Texinfo docs — Lab 30 |
| `ansible-doc` | Ansible's man-like reader |
| `systemctl help UNIT` | Short unit help |

### Inside `man` (it's `less`)

| Key | Action |
|---|---|
| `/PAT` | Search forward |
| `?PAT` | Search backward |
| `n` / `N` | Next / previous match |
| `g` / `G` | Top / bottom |
| `h` | `less` help |
| `q` | Quit |

> **The point of the family tree:** If you know `less`, you already know 80% of `man`.

---

## 🔬 The Anatomy of `man -f passwd` — In One Diagram

```
$ man -f passwd
passwd (1)           - update user's authentication tokens
passwd (5)           - the password file
passwd.sss (5)       - the SSSD 'passwd' file format
```

Each line is: **`name (section) - one-line NAME section description`**

> **Reading rule:** Always check **both** `man 1` and `man 5` when a name is overloaded.

---

## 📚 man Reference Table

| Task | Command | Notes |
|---|---|---|
| Open default | `man ls` | |
| Force section | `man 5 passwd` | File format |
| All sections | `man -a passwd` | Press `q` between pages |
| Keyword search | `man -k copy` | Many hits |
| One-line summary | `man -f ls` | |
| Path to source | `man -w chmod` | `.gz` under `/usr/share/man` |
| All paths | `man -aw passwd` | |
| Search inside page | `/OPTIONS` | `less` binding |
| Rebuild index | `sudo mandb` | After installing new packages |
| Show manpath | `manpath` | |
| Prefer section 5 first | `MANSECT=5:1:8:3:2:3pm:4:9:6:7 man passwd` | Example |

> **Rule one of man:** If the page is wrong for your question, you picked the wrong **section**.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | Exam tasks reference exact flags — `man` is allowed during the exam. |
| **RHCE candidate** | `ansible-doc` uses the same navigation keys as `man`. |
| **SRE / Platform** | `man systemd.unit`, `man systemd.service`, `man journalctl` are daily reading. |
| **DevOps** | Container CLIs (`man podman-run`) are dense; search with `/`. |
| **AI / MLOps** | GPU driver tools document every flag in `man nvidia-smi`. |

---

## 🔧 The 6 Tasks

> Six exam-realistic phases that build **open → section → path → keyword → index → capstone** muscle memory.

---

### Task 1 — Open, scroll, quit

```bash
man ls
# Inside man: space / b, /PAT, n, q
```

---

### Task 2 — Sections and `-a`

```bash
man 1 passwd
man 5 passwd
man -a passwd
# Press q after each page until done
```

---

### Task 3 — Where the page lives (`-w`, `-aw`)

```bash
man -w chmod
man -aw passwd
zcat "$(man -w passwd)" | head -n 20   # peek raw nroff/groff source (optional)
```

---

### Task 4 — Keyword search (`-k`) and summaries (`-f`)

```bash
man -k 'copy files'
man -f systemctl
man -f crontab
```

---

### Task 5 — `MANSECT` and `mandb`

```bash
# Prefer file-format docs when names collide
MANSECT=5:1 man passwd | head -n 5

# Rebuild the fast index (safe, routine after package installs)
sudo mandb -q
man -f passwd | head
```

---

### Task 6 — Capstone: prove both `passwd` pages + index freshness

```bash
sudo -i

echo "=== man -aw passwd ==="
man -aw passwd

echo "=== open section 5 first line ==="
man 5 passwd | head -n 15

echo "=== open section 1 first line ==="
man 1 passwd | head -n 15

mandb -q
man -f passwd

exit
```

**Expected verification output (excerpt):**

```text
=== man -aw passwd ===
/usr/share/man/man1/passwd.1.gz
/usr/share/man/man5/passwd.5.gz
...
passwd (1)           - update user's authentication tokens
passwd (5)           - the password file
```

**Cleanup:** None required (read-only + index rebuild).

---

## 🔍 man Decision Guide

```
What do you need?
  ├── "Syntax for a command"                    → man 1 CMD   (or just man CMD)
  ├── "Format of /etc/FILE or config grammar"   → man 5 FILE
  ├── "System call from C"                      → man 2 SYSCALL
  ├── "C library function"                      → man 3 FUNC
  ├── "Sysadmin daemon/tool"                    → man 8 TOOL
  ├── "I don't know the section"                → man -a NAME   or   man -k KEYWORD
  ├── "One-line reminder"                       → man -f NAME
  ├── "Where is the page on disk?"              → man -w NAME / man -aw NAME
  └── "apropos returns nothing after install"    → sudo mandb
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Open a page, search with `/`, quit with `q`
- [ ] 02 Compare `man 1 passwd` vs `man 5 passwd`; try `man -a passwd`
- [ ] 03 Use `man -w` and `man -aw` to show source paths
- [ ] 04 Use `man -k` and `man -f`
- [ ] 05 Set `MANSECT` and run `sudo mandb`
- [ ] 06 Capstone — document both `passwd` pages + refresh index

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Read `man passwd` for `/etc/passwd` fields | Wrong page (section 1) | `man 5 passwd` |
| `man -k` returns nothing | Stale `whatis` DB | `sudo mandb` |
| `No manual entry for X` | Package not installed or section missing | `dnf provides */man*/X.*` |
| Search inside man finds nothing | Wrong case | `/` then toggle case in less, or `man -i` if supported |
| Colored escape codes in `less` | Pipe stripped color | `man ls \| LESS='-R' less` |
| `MANPATH` wrong in sudo | Different env | `sudo MANPATH="$MANPATH" man ...` |
| Expected `man 9` on laptop | Section 9 often empty | Normal — driver docs vary |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize the section table through section 8. Drill `man 5 fstab`, `man 5 sshd_config`, `man 8 ip`, `man 1 useradd`.

**RHCE candidate**
- `man ansible-playbook` + `ansible-doc -l` are complementary; navigation is identical.

**SRE / Platform interview**
- "Where would you confirm the exact unit file grammar?" → `man systemd.unit`.

**DevOps**
- Pin documentation to OS release: `man` on RHEL 9 documents RHEL 9 behavior, not Stack Overflow from 2014.

**AI / MLOps**
- Before tuning NUMA: `man numactl` — the flags are subtle.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 20 — `less` / `more` | Same pager keys inside `man` |
| Lab 29 — `whatis` / `apropos` | `man -f` / `man -k` aliases |
| Lab 30 — `info` | Deeper GNU docs for coreutils, bash, gdb |
| Lab 18 — Locate Command Documentation | When `man -k` fails, find RPM docs |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
