# Day 1: Who's Home?

**Event:** TryHackMe Advent of Cyber 2026 | **Difficulty:** Easy | **Category:** Windows Fundamentals | **Status:** Completed

> Questions, answers and flags are left out, in line with the event rules.

## Topic

Windows user accounts and Event Viewer. In the story, Wareville is empty for the holidays, but the SOC sees signs that someone is still accessing McSkidy's workstation.

## Tools used

- **Local Users and Groups** (`lusrmgr.msc`): view and manage local accounts and groups
- **Event Viewer:** inspect system, application and security logs

## Walkthrough

### Basics

An operating system manages hardware, software, memory, processes and user accounts. Windows accounts include:

- **Standard user:** limited permissions, generally no system-wide changes
- **Administrator:** can manage users, install software and change system settings
- **Service account:** used by applications and services for specific tasks

### The investigation

1. Opened the browser-based workstation with **View Site**.
2. Ran `lusrmgr.msc`, selected **Users** and reviewed each account and its description.
3. Compared the accounts with the clues on the workstation, such as the notice board and emails, to see which ones had a reason to be there.
4. Picked out the account that did not fit.
5. Disabled it: right-click the account, **Properties**, **General** tab, tick **Account is disabled**, then **Apply** and **OK**.

## What I learned

- The role of an operating system
- The difference between standard, administrator and service accounts
- How to review accounts in Local Users and Groups
- That Event ID 4624 records a successful login
- To check the evidence before disabling an account

## How to defend against it

- Review local accounts regularly and disable those with no clear owner or purpose
- Give administrator rights only where needed
- Check Security logs for unexpected logins
