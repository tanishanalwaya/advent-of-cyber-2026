# Day 2: Key Under the Mat

**Event:** TryHackMe Advent of Cyber 2026 | **Difficulty:** Easy | **Time:** about 30 minutes | **Status:** Completed

> Questions, answers and flags are left out, in line with the event rules.

## Topic

Password security: how attackers exploit weak passwords. In the story, McSkidy's SOC dashboard detects unauthorised access to SleighTrack, Wareville's gift-tracking system, because several elf accounts had predictable passwords.

## Tools used

- **PassSec site** (opened with **View Site**): three interactive challenges

No virtual machine or other technical tools were needed for the introduction.

## Walkthrough

### What makes a password weak

- **Credential stuffing:** leaked username and password pairs are tried on other websites, which works because people reuse passwords.
- **Keyboard walks:** runs of adjacent keys are predictable and easy for cracking tools to recognise.

### Building a strong password

A strong password is long, unique and hard to guess. Swapping letters for look-alike symbols (`a` to `@`, `o` to `0`) does not help much, because attackers test those swaps. A long passphrase of unrelated words is better.

### Managing and protecting passwords

A password manager generates and stores a different password for each service, unlocked by one main password. Multi-Factor Authentication (MFA) adds a second proof of identity:

1. Something you know (password or PIN)
2. Something you have (phone, authenticator app or security key)
3. Something you are (fingerprint or face)

### Challenge 1: The Break-In

I sorted 20 sample passwords into **Survives** or **Cracked** by thinking in the attacker's order:

1. Common password lists
2. Dictionary words
3. Words with numbers or years
4. Letter-to-symbol swaps
5. Exhaustive brute force

Numbers or symbols alone do not save a predictable password.

### Challenge 2: The Stalker's Notebook

I read through public profile posts and picked out details an attacker could build guesses from, such as pet names, birth years, sports teams and hometowns.

### Challenge 3: The Spare Key

The simulation showed a password leaked from one site being tried on other accounts. I explored generating a separate password per service and saw MFA block access even with the correct password.

## What I learned

- How credential stuffing works
- Why common passwords and keyboard patterns are unsafe
- Why length and unpredictability matter
- How attackers use OSINT to make targeted guesses
- How password managers prevent reuse
- How MFA protects an account when the password is stolen

## How to defend against it

- Use a long, unique password for every account and store them in a password manager
- Keep personal details out of passwords
- Turn on MFA wherever it is offered
