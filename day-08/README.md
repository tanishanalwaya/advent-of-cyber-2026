# Day 8: Behind Every Door

**Event:** TryHackMe Advent of Cyber 2026 | **Category:** Web Enumeration | **Difficulty:** Easy | **Status:** Completed

> Questions, answers and flags are left out, in line with the event rules.

## Topic

Directory brute-forcing: finding website directories and files that aren't linked from the homepage, using Gobuster.

## Tools used

- **Gobuster:** automated directory/file enumeration
- **AttackBox / curl:** browsing and fetching discovered paths

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env
```

`-u` sets the target, `-w` sets the wordlist, and `-x env` also tests wordlist entries with a `.env` extension.

## Walkthrough

1. Opened the target site and confirmed the homepage looked ordinary.
2. Ran Gobuster with a common wordlist and reviewed the HTTP status codes returned (200 = OK, 301 = redirect, 403 = forbidden).
3. A 301 result pointed to a hidden admin login page, which needed credentials.
4. Re-ran Gobuster with the `-x env` option to look for configuration files.
5. Found an exposed `.env` file and read it in the browser.
6. It contained CMS credentials, which I used to log in to the admin panel and reach the staff dashboard.

## What I learned

- How Gobuster automates directory and file enumeration
- Dictionary attack vs pure brute force
- What HTTP 200, 301, 403 and 404 mean
- That a hidden page is not the same as a secured page
- That `.env` files can leak database or application credentials if exposed

## How to defend against it

- Keep configuration files like `.env` outside the public web root
- Never rely on an unlinked or "hidden" URL as the only protection for an admin page
- Rotate any credentials that get exposed this way
- Monitor web logs for the heavy, repeated requests that brute-forcing produces
