## how to install configure use linux

### install

### configure

### use

## 1- how to batch modify file names using a shell

## To batch modify file names using a shell, you can use built-in commands like

'mv' with loops, or specialized tools like 'rename' and 'mmv'.

#### rename

## The rename command (specifically the perl-based version) uses perl-compatible

Regular expressions (PCRE) to perform batch file renaming.

### 1. basic syntax

## The standard syntax: rename [options] 's/pattern/replacement' files

- s: stands for "substitute"
- pattern: the regular expression to search for
- replacement: the new string to replace it with
- files: the list of files to process (often using wildcards like *).

### 1. common regualr expression examples

- replace first occurence:

## Rename 's/old/new' *

- replace all occurences (global)

## Rename 's/old/new/g' *

- change case (transliteration):

## Rename 'y/A-Z/a-z/' * (convert all files to lowercase)

- add a prefix

## Rename 's/^/prefix_/' *

- remove an extension

## Rename 's/\.bak$//' *.bak

### 1. using capture gourps

## You can "capture" parts of the original filename using parentheses and reuse

Them in the replacement using $1, $2, etc.

  - example: swap a name and a number (e.g. file123.txt to 123file.txt)
  - rename 's/([a-z]+)([0-9]+)/$2$1' *

### 1. important options

- dry run (-n): highly recommended. it shows what would be renamed without

Making actual changes.

rename -n 's/old/new' *
- verbose (-v): list every file that was successfully renamed.

### 1. troubleshooting installation

- ubuntu/debian: sudo apt install rename
- fedora/redhat: sudo dnf install prename
- arch linux: sudo pacman -S perl-rename

---

## Show linux log latest 10

tail -f yourlog.log

To view the latest 10 log entries in Linux, use the tail command for traditional text log files or journalctl for systemd-based systems.

### 1. For Standard Log Files (tail)

The tail command displays the last 10 lines of a file by default. Open your terminal and run the command that matches your Linux distribution:

* **Debian / Ubuntu:** Run sudo tail /var/log/syslog to view the last 10 lines of the main system log.
* **RHEL / CentOS / Fedora:** Run sudo tail /var/log/messages to view the last 10 entries of the system log.
* **Custom or Application Logs:** Run tail /path/to/your/file.log (add sudo if you get a "Permission denied" error).

(Note: If you meant the last 10 minutes instead of 10 lines, text logs do not have a built-in time flag, so you should use journalctl below.)

### 2. For Systemd Logs (journalctl)

Most modern Linux distributions store system and service logs in the systemd journal. You can query it using the journalctl command:

* **Latest 10 lines across all logs:** Run journalctl -n 10.
* **Latest 10 lines for a specific service:** Run journalctl -u <service-name> -n 10 (for example, journalctl -u sshd -n 10).
* **Logs from the last 10 minutes:** Run journalctl --since "10 minutes ago".

## Helpful Modifiers

* **Watch live updates:** Add -f to either command (e.g., tail -f /var/log/syslog or journalctl -n 10 -f) to keep the terminal open and display new entries as they happen. Press Ctrl + C to exit.
* **Show newest first:** Add -r to journalctl (e.g., journalctl -r -n 10) to print the most recent message at the very top.
