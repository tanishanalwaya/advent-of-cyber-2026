# Day 5: Open House

**Event:** TryHackMe Advent of Cyber 2026 | **Difficulty:** Easy | **Category:** Open Source Intelligence (OSINT) | **Status:** Completed

> Questions, answers and flags are left out, in line with the event rules.

## Topic

OSINT: collecting public information from the Wareville Gazette to see how harmless-looking details can feed targeted phishing.

## Tools used

- **`robots.txt`:** instructions for web crawlers that can reveal interesting paths
- **`exiftool`:** reads metadata such as author, creator and modification details
- **`curl` and `grep`:** fetch pages and search text

```bash
curl https://TARGET/robots.txt
exiftool document.pdf
grep -i "username" file.txt
```

## Walkthrough

1. Visited the target Wareville Gazette website.
2. Checked `robots.txt` for interesting paths.
3. Explored the publicly accessible pages.
4. Downloaded the relevant PDF.
5. Inspected its metadata with `exiftool`.
6. Searched for usernames and compared public profiles.
7. Connected the clues to identify the person in question.

## What I learned

- How to collect publicly available information
- How `robots.txt` can reveal website paths
- How PDF metadata can expose details about a document
- How username reuse links online identities
- How OSINT can support targeted phishing

## How to defend against it

- Strip metadata from documents before publishing them
- Do not rely on `robots.txt` to hide anything; protect private pages with access controls
- Avoid reusing the same username across personal and work accounts
