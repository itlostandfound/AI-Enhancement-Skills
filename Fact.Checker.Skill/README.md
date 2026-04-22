# Fact Checker Skill

**This skill was developed specifically for use with Claude.**

## Overview

The Fact Checker skill systematically verifies factual claims in any content using a 7-point rating scale and a 6-tier source hierarchy. It works on AI-generated output, your own documents, or third-party articles. The skill extracts only verifiable factual claims (skipping opinions, predictions, and recommendations), conducts 2-3 targeted searches per claim including explicit counter-evidence searches, then produces a structured report with evidence, sources, and corrections. Claims receive verdicts: TRUE, MOSTLY TRUE, MIXED, MOSTLY FALSE, FALSE, UNVERIFIABLE, or OUTDATED.

## Why This Is an Improvement

- **7-point scale instead of binary** — Moves beyond "true or false" to capture nuance with MOSTLY TRUE, MIXED, OUTDATED, and UNVERIFIABLE verdicts
- **6-tier source hierarchy** — Weighs official sources higher than peer-reviewed research, research higher than government data, data higher than news, and news higher than aggregators; applies source authority systematically
- **Claim extraction as gated phase** — Prevents wasted verification effort on opinions, predictions, or recommendations; you approve the claim list before verification begins
- **Complex claim decomposition** — Breaks multi-part claims ("X causes Y and is therefore Z") into sub-claims and rates each separately for precision
- **Mechanism of inaccuracy documented** — When a claim is MOSTLY FALSE or MIXED, explains specifically why it failed (omission, cherry-picking, outdated data, overstated, misattribution, scope creep)
- **Corrected version provided** — Shows what the accurate statement should be, with proper citation
- **Date-aware evaluation** — Recognizes when a claim was true in 2021 but contradicted by 2024 data (rates as OUTDATED, not FALSE)
- **Multi-search verification** — Performs 2-3 searches per claim plus explicit counter-evidence searches instead of single-search verification
- **Clear skipping explanations** — Transparently lists what wasn't checked and why (e.g., "Prediction — cannot verify against current evidence")
- **Integrated with content pipelines** — Designed as middle step: Generate → Fact Check → Humanize → Publish

## Unique Insights

**The OUTDATED verdict is underused in fact-checking.** Traditional fact-checkers use binary true/false. Many claims are true but stale—a 2021 market share statistic is now wrong, but the OUTDATED verdict recognizes that it was once correct. This distinction matters for understanding how claims age.

**Source hierarchy prevents false authority.** A claim that appears in 10 blogs (tier 6) isn't more true than appearing once in an official source (tier 1). Source authority compounds—authoritative sources cite each other, while low-authority sources cite each other. This skill uses hierarchy, not frequency.

**Sub-claim decomposition finds hidden inaccuracy.** A statement like "X is the fastest and cheapest solution" might be true on speed but false on cost. Decomposing complex claims catches the parts that fail while acknowledging parts that succeed.

## When to Use This Skill

- **Before publishing** — Verify your own writing for factual errors
- **Before sharing AI output** — Catch Claude hallucinations or outdated information
- **Analyzing claims** — Identify misleading statements in articles, social media, presentations
- **Research validation** — Confirm that cited sources are accurate and current
- **Compliance requirements** — Ensure published content is factually defensible

## How to Invoke

- "Fact-check this [content]"
- "Run the fact checker skill on this"
- "Fact-check my [document]"
- "Verify claims in [URL or content]"

See SKILL.md for the complete verification methodology and detailed examples.
