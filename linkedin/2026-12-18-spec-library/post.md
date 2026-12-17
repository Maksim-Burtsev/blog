---
date: 2026-12-18
url: 
media: text
---

Three months of spec-driven development: 65 specs, about 380 pages of a paper book. We've stopped reading them.

Our setup is as light as SDD gets: Matt Pocock's grill-with-docs skill grills you on the task and writes the answers into docs in the repo. The bigger frameworks generate even more text.

The first months were great. We inherited a project with no context, and once the docs piled up, the agent stopped making serious mistakes. We seriously talked about reviewing specs and not code.

Then reality:
- AI text is low-density. Three sentences in, the thread is gone.
- Review was already the bottleneck, and specs add hundreds of lines per task.
- A spec never covers everything. The code answers my questions faster.

Still, the agents need those docs. So the plan we're weighing now: move them into an LLM wiki the agents maintain, and go back to reading code ourselves.

If your team does SDD, who reads the specs: people or agents?
