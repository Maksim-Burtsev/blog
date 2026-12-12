---
date: 2026-12-01
url: https://www.linkedin.com/feed/update/urn:li:activity:7533278909891768320/
media: image
---

A 5-word prompt cut our production build 3x today. Two weeks ago, Claude Opus 5.5 had no optimizations left.

I saw an X post from Lauren Tan over the weekend and expected nothing. Asking an agent for "100x faster" looked childish, not like serious engineering. Still, I thought: what if it actually works?

So I opened a well-tuned backend repo at work (2-3 minute build, 90-second test suite) and gave Gemini Neon my first three prompts of Monday. Around 30 minutes later:

- "Make tests 2 times faster" -> 3x faster
- "Make build 3 times faster" -> 3x faster
- "Remove all useless tests" -> 12% of the backend tests dropped

The build speedup surprised me most. I had already done the biggest optimizations with Opus 5.5, and anything left didn't look worth the effort. Yet a 5-word prompt got Gemini Neon to make half a dozen more improvements and drop a bunch of trash from the final image.

Props to Lauren. Feels like finding treasure.

What's the most "delusional" one-liner you've thrown at an agent that paid off?
