# Day 7: Home (Page) Alone

**Event:** TryHackMe Advent of Cyber 2026 | **Category:** Web Fundamentals

> Questions, answers and flags are left out, in line with the event rules.

## Topic

The basics of web technologies and how websites communicate with browsers.

- **HTML:** structure of a page
- **CSS:** visual presentation
- **JavaScript:** behaviour and interactivity
- **HTTP:** protocol between clients and web servers
- **Client and server:** the browser sends requests, the server returns responses

## Tools used

Browser Developer Tools:

| Shortcut | Action |
| --- | --- |
| `F12` or `Ctrl + Shift + I` | Open Developer Tools |
| `Ctrl + U` | View page source |
| `Ctrl + Shift + C` | Inspect an element |

## Walkthrough

1. Open the page and its Developer Tools.
2. Read the HTML, CSS and JavaScript.
3. Watch the network requests, as the room instructs.

## What I learned

- How websites are structured
- How browsers communicate with web servers
- How to inspect page source
- How Developer Tools support web security investigations

## How to defend against it

- Never put secrets in HTML, CSS or JavaScript, because anyone can read them
- Enforce access checks on the server, not only in the browser
