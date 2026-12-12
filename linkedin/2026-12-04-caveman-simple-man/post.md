---
date: 2026-12-04
url: https://www.linkedin.com/feed/update/urn:li:activity:7534359693713072128/
media: text
---

Caveman hit 120k GitHub stars promising 65% fewer tokens. In daily use, almost nothing changed.

Ask a coding agent "is it done?" and you get five paragraphs of recap and unsolicited suggestions. I kept Caveman on ultra for a month and still got walls of text. Then Denis Shiryaev published a JetBrains benchmark: ~8.5% real savings, and some prompts used more tokens.

So I built Simple Man: no caveman-speak, just facts, blockers, and fixes. Early tests looked great, but Codex benchmarks hit the same wall. Over 10 nights (~100 Codex hours), I steered the iterations and decided what to test next. Codex pitched every new idea as promising — even though most weren't worth testing at all.

Then I handed Claude the repo. Two words in AGENTS.md ("be concise") matched Simple Man's compression, while the skill still made some answers longer and earlier versions dropped facts. Claude's take: stop pushing, it won't go further. The repo is still live (even merged into a few large repos). I just moved on.

Three takeaways:
1. Understand the domain conceptually. If you don't know what you're evaluating, you can't verify the output.
2. Most models won't say there's nothing left to improve. Ask what else to try and they'll invent edge cases or loop back.
3. Autonomy without understanding just burns time and tokens in the wrong direction.

How do you catch yourself burning agent hours and tokens on something that isn't worth optimizing?
