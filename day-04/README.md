# Day 4: /home Alone

**Event:** TryHackMe Advent of Cyber 2026 | **Difficulty:** Easy | **Category:** Linux Command Line | **Status:** Completed

> Questions, answers and flags are left out, in line with the event rules.

## Topic

Linux command-line basics: moving between directories, inspecting files and using simple commands to investigate a machine.

## Tools used

| Command | Purpose |
| --- | --- |
| `pwd` | Show the current directory |
| `ls` | List files and directories |
| `ls -la` | List everything, including hidden files |
| `cd` | Change directory |
| `cat` | Print a file |
| `less` | Read a file page by page |
| `find` | Search for files and directories |
| `grep` | Search for matching text |
| `whoami` | Show the current user |
| `file` | Identify a file's type |

## Walkthrough

1. Opened the Linux terminal.
2. Checked where I was with `pwd`.
3. Listed the files, including hidden ones, with `ls -la`.
4. Moved through directories with `cd`.
5. Read interesting files with `cat`.
6. Searched for relevant information with `grep` and `find`.
7. Examined the provided script to find what it was hiding.

## What I learned

- Navigating the Linux filesystem
- Reading and searching files
- How hidden files work
- Using basic commands during an investigation

## How to defend against it

- Never store secrets directly in scripts
- Remove or shut down old scripts and services that are no longer used
- Limit who can read files that contain sensitive information
