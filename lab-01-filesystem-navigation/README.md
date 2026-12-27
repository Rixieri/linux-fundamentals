# Lab 01 — Filesystem and Navigation

## Overview

This lab covers Linux filesystem navigation, directory
inspection, hidden files, file ownership and basic permissions.

## Environment

- Operating System: Ubuntu 24.04 LTS
- Virtualisation: WSL2
- Host OS: Windows 11
- Shell: Bash
- Editor: Visual Studio Code
- Version Control: Git and GitHub

## Objectives

- Understand the Linux filesystem hierarchy.
- Navigate using absolute and relative paths.
- Identify hidden files and directories.
- Inspect file ownership and permissions.
- Locate and inspect system logs.

## Commands Practised

| Command | Description |
|---------|-------------|
| whoami | Display the current username |
| hostname | Display the system hostname |
| pwd | Print the current working directory |
| cd | Change directories |
| cd .. | Move up one directory level |
| cd - | Return to the previous directory |
| ls | List directory contents |
| ls -lah | Display detailed information and hidden files |
| ls -ld | Inspect a directory itself |
| ls -laS | Sort entries by size |
| ls -lat | Sort entries by modification time |

## Practical Exercises

### Absolute and Relative Paths

I navigated between system directories using both absolute
and relative paths.

```bash
cd /var/log
cd ../../etc
cd -
```

### File Permissions

I inspected the Git metadata directory using the following
command.

```bash
ls -ld ~/projects/linux-fundamentals/.git
```

Observed permissions: `drwxr-xr-x` (755).

| Category | Permissions |
|----------|-------------|
| Owner | Read, write and traverse |
| Group | Read and traverse |
| Others | Read and traverse |

### System Log Inspection

I inspected the contents of /var/log and sorted the entries
by size and modification time.

```bash
cd /var/log
ls -laS
ls -lat
```

At the time of inspection, syslog.1 was the largest regular
file, with a size of 1,797,681 bytes. The syslog file
appeared first when sorted by modification time.

## Troubleshooting

### Directory Not Found

While navigating from my home directory, I executed:

```bash
cd var/log
```

The command returned the following error:

```text
-bash: cd: var/log: No such file or directory
```

I identified that the shell was resolving the relative
path from my current working directory.

I resolved the issue by using an absolute path.

```bash
cd /var/log
```

I also practised reaching the same destination from my
home directory using a relative path.

```bash
cd ../../var/log
```

## Key Takeaways

- Absolute paths start from the root directory.
- Relative paths depend on the current working directory.
- Hidden filenames begin with a dot.
- File permissions are divided into owner, group and others.
- Directory contents can be inspected without changing
  the current working directory.