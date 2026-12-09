# Day 9: Next Door Neighbour

**Event:** TryHackMe Advent of Cyber 2026 | **Category:** Web Security | **Difficulty:** Beginner | **Status:** Completed

> Questions, answers and flags are left out, in line with the event rules.

## Topic

IDOR (Insecure Direct Object Reference): accessing another user's data by changing an identifier in a request, such as a `user_id` in the URL.

## Tools used

- Browser and Developer Tools, to read and edit the request URL

## Walkthrough

1. Logged in to the subscriber portal with the account provided by the room.
2. Looked at the address bar and noticed a `user_id` parameter controlling which account was shown.
3. Changed the number and found that the application displayed a different subscriber's account without checking whether I was allowed to see it.
4. Worked through lower account numbers and reached an account belonging to a different role, whose notes held the information needed for the task.

## What I learned

- What IDOR is and why it's a type of broken access control
- The difference between authentication (who you are) and authorization (what you're allowed to access)
- That testing several identifiers in turn (enumeration) can reveal which ones are accessible
- That hiding or obscuring an ID is not a fix

## How to defend against it

- Check object ownership on the server for every request, not just that the user is logged in
- Never rely on an ID being hard to guess as a security control
- Apply role-based access control where it's needed
- Log and monitor repeated or sequential access attempts
