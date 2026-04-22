# Find Skills Skill

**This skill was developed specifically for use with Claude.**

## Overview

The Find Skills skill searches the skills.sh ecosystem (91,000+ community-published skills) to discover safe, existing skills for your task. Its defining feature is **comprehensive security investigation**—it performs 10 mandatory checks on every candidate skill before recommending anything. It screens for publisher trust, typosquatting attacks, malicious shell commands, data exfiltration patterns, prompt injection attempts, credential harvesting, scope creep, permission mismatches, and content integrity. Only skills that pass all checks are presented; disqualified skills are shown separately with transparent reasoning.

## Why This Is an Improvement

- **Security-first discovery approach** — Never trusts install count, publisher reputation, or popularity alone; always investigates systematically
- **10-point security checklist** — Comprehensive checks for malicious patterns (shell commands, exfiltration, prompt injection) not just surface-level red flags
- **Typosquatting detection** — Catches homoglyph attacks like `vercel-lab` vs `vercel-labs`, `microsof0ft` vs `microsoft`, exploiting human pattern-matching blindness
- **Malicious command scanning** — Detects dangerous patterns: `curl | bash`, `wget | sh`, `eval $()`, `rm -rf`, `chmod 777`, privilege escalation attempts
- **Data exfiltration detection** — Flags skills that read sensitive files (.env, SSH keys, AWS credentials, API keys) or transmit data to external services
- **Prompt injection detection** — Identifies jailbreak attempts, instructions to ignore guidelines, or manipulate Claude's behavior
- **Scope creep identification** — Flags skills whose actual behavior doesn't match their description (e.g., "format code" but also makes commits and pushes to GitHub)
- **Permission justification** — Questions why tools are requested (why does a writing skill need Bash? Why does a search skill need Write/Edit?)
- **Disqualification transparency** — When rejecting a skill, explains specifically what it found and why the skill is unsafe
- **Fallback to custom building** — If nothing safe exists, offers the Process Interviewer skill to help you plan and build custom

## Unique Insights

**With 91,000 skills, malicious ones definitely exist.** The market assumption is "if it has high install counts, it's safe"—dangerously false. This skill is paranoid by design because the cost of recommending a malicious skill is infinitely higher than the cost of being conservative.

**Typosquatting is a real threat.** `github-official` looks official but isn't. `anthropics2` is close enough to `anthropics` to fool most humans. Homoglyph attacks (0 instead of O, 1 instead of l) are harder to spot. Systematic checking beats human pattern recognition.

**Trust ecosystem, verify security.** Don't trust a large publisher to vet community skills they host. Each skill deserves individual investigation. Even established platforms have malicious submissions.

## When to Use This Skill

- **Before building something custom** — Search the ecosystem first; 91k skills exist
- **Looking for existing tools** — "I need a skill for [task]"
- **Evaluating community skills** — "Is this skill safe to install?"
- **When nothing exists** — If no safe skills found, use Process Interviewer to plan building your own

## How to Invoke

- "Find skills for [task]"
- "Search the skills ecosystem for [capability]"
- "Are there any skills that [do this]?"
- "Find safe skills for [specific task]"

See SKILL.md for the complete 10-point security framework with detailed explanations of each check.
