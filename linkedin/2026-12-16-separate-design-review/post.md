---
date: 2026-12-16
url:
media: text
---

I kept trying to teach coding agents engineering taste. Bundling book rules into regular code review barely worked.

Once agents prove the code runs, most human review goes to structure, abstractions, and maintainability. Agents have no drive to leave a codebase clean, so that layer always falls on you.

Pulling design into its own skill, punchcard:design, finally moved the needle:
- Books: Clean Code, Refactoring, A Philosophy of Software Design, The Pragmatic Programmer, Domain-Driven Design, etc.
- Caught last week: duplicate code in one task, multiple entry points reading the same data instead of one abstraction, extra DB locks, etc.
- Timing: ~7 min first pass, a couple of minutes for delta-only re-check after fixes (under 10 min total).

That gap is why we'll see more design-review skills built on classic principles.

It's open source inside Punchcard (link in the first comment). Try it on your next PR.

Are you still reviewing code at all? If so, does an agent review the design before you open the diff?
