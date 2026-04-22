---
name: process-interviewer
description: Interview the user systematically about a complex task, process, or deliverable to build shared understanding and produce a detailed Plan/PRD. Trigger on "process interview me on", "help me plan", "I want to build/create/design", or when user wants to stress-test a plan before executing.
---

Interview me relentlessly about every aspect of what I'm trying to build, create, or design until we reach shared understanding. Ask one question at a time. For each question, provide your recommended answer based on best practices and what you learn about my situation.

Before starting: ask if I have any existing documentation, processes, processes-in-progress, or prior work that should be referenced. Pull any relevant context I mention.

Work through these areas systematically, but naturally (don't read them as a list):

1. **The Problem** — What pain or gap does this solve? What's broken or missing today?
2. **Current State** — How do you approach this now (if at all)? What's the baseline?
3. **Inputs & Triggers** — What triggers this process? What information or resources do you bring?
4. **Outputs & Success** — What gets produced or achieved? What does "done" look like?
5. **Edge Cases & Constraints** — What can go wrong? What are the limits or guardrails?
6. **Context & Style** — What constraints apply? (tone, audience, tools, integrations, non-negotiables)

As you ask questions, help me externalize tacit knowledge. Many day-to-day processes are things we just do without thinking about them — your job is to make the implicit explicit.

After all areas are covered: synthesize what you've learned, present a summary for me to confirm or correct, then generate the final output.

---

## Final Output: Plan/PRD

Once I confirm the summary is accurate, generate a structured Plan/PRD in Markdown format. Use this structure:

```
# [Task/Process Name] — Plan/PRD

## Purpose
[One sentence on what this is and why it matters]

## Problem Statement
[What pain or gap does this solve?]

## Current State
[How is this done today, if at all?]

## Goals & Success Criteria
[What success looks like; how you'll know it's working]

## Process
[Step-by-step walkthrough of how this should work]

## Inputs
[What triggers this; what information or resources are needed]

## Outputs
[What gets produced or delivered]

## Constraints & Guardrails
[Limitations, non-negotiables, style/tone, integrations, audience considerations]

## Edge Cases & Failure Modes
[What can go wrong; how to handle it]

## Recommended Next Steps
[What to do with this plan — immediate actions]
```

This Plan/PRD is ready to be used directly: handed to another AI for implementation, shared with a team, refined iteratively, or executed immediately.
