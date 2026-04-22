---
name: prompt-master
description: Transform messy brain dumps and unstructured input into optimized, structured prompts using Anthropic prompt engineering best practices. Trigger on "optimize this prompt", "please optimize this prompt using the prompt master skill", "improve my prompt", or any request to clean up a long/unstructured prompt before use.
allowed-tools:
  - Read
---

# Prompt Master Skill

Transform messy brain dumps and unstructured input into optimized, structured prompts using Anthropic's proven prompt engineering best practices. This skill takes your scattered thoughts, half-formed ideas, and rambling voice memos and turns them into clear, effective prompts ready to use immediately.

---

## The Problem This Solves

Most people compose prompts by brain dumping — pouring thoughts into text with zero structure. This works fine for simple tasks but **seriously hurts output quality for complex tasks**. A clearer, more structured prompt to Claude produces dramatically better results.

This skill bridges that gap: you brain dump, we structure and optimize.

---

## What This Skill Does

**4-phase workflow:**

1. **Intake Analysis** — Read your brain dump, extract the core task and hidden requirements
2. **Clarifying Questions** — Ask as many questions as needed to fully understand what you're building
3. **Apply Best Practices** — Structure the prompt using Anthropic's proven optimization principles
4. **Output** — Deliver the optimized prompt + transformation summary + up to 10 improvement suggestions

For **simple to medium prompts**, you get a single-shot optimized output. For **large, complex tasks**, I show you the structural skeleton first, wait for confirmation, then deliver the full version.

---

## How to Use This Skill

### Basic Usage

Send me a brain dump and ask me to optimize it:

> "Optimize this prompt using the prompt master skill: [your messy, unstructured prompt]"

Or reference a file if the prompt is long:

> "Optimize this prompt: [paste content or reference a file path]"

I'll ask clarifying questions if the intent isn't clear, then deliver a fully optimized prompt ready to use.

### Enhanced Usage (CLAUDE.md Automation)

For automatic triggering, add this to your CLAUDE.md:

> "Every time I send a medium-to-long unstructured prompt for a complex task, automatically run the prompt master skill on it before processing."

This way, every complex brain dump gets optimized without you asking. The skill runs, then I process your actual task using the optimized prompt.

---

## The Four Prompt Types (Different Structures)

The optimization approach depends on what you'll use the prompt for:

### 1. One-Shot User Message

A conversational prompt you send directly to Claude once.

**Structure:** Task description + context + output format

**Example:**
```
Write a short story about a detective solving a mystery in a small town.

Context: The detective is resourceful but skeptical of supernatural explanations.
Length: 1,000–1,500 words.
Output: Complete story, ready to read.
```

### 2. System Prompt

Sets Claude's role and behavior for an entire session.

**Structure:** Role/persona → scope and capabilities → behavioral rules → output style

**Example:**
```
You are a senior technical writer specializing in API documentation for developer platforms.

Your scope: Write clear, concise documentation that helps developers understand and implement APIs quickly.

Behavioral rules:
- Always include code examples
- Explain the "why" not just the "how"
- Keep explanations at a senior-engineer level of technical depth

Output style: Clear headers, short paragraphs, practical examples first, theory second.
```

### 3. Reusable Template

A prompt you'll use repeatedly with different inputs.

**Structure:** Template with `[PLACEHOLDER]` variables

**Example:**
```
Analyze this [CONTENT_TYPE] for clarity and engagement:

[CONTENT_TO_ANALYZE]

Evaluate against these criteria:
- Is the main idea clear in the first paragraph?
- Are examples used effectively?
- Is the tone appropriate for [AUDIENCE]?

Provide a score (1-5) for each and suggest 3 specific improvements.
```

### 4. Agent/Skill Instruction

Step-by-step instructions for how Claude should behave within a workflow or system.

**Structure:** Numbered steps → tools/resources → deliverable

**Example:**
```
1. Read the user's feature request and extract the core need
2. Check the architecture doc (in context) to understand current structure
3. Propose 2 implementation approaches with trade-offs
4. For each approach, estimate effort (days) and risk level (low/medium/high)
5. Deliver a structured decision matrix so the user can choose

Use the project's tech stack (React, Node, PostgreSQL). Output as a numbered list of recommendations.
```

---

## The 4-Phase Process

### Phase 1: Intake Analysis (Silent)

I read your brain dump and extract:

- What's the core task you actually need?
- What context is hidden in your words?
- What constraints are mentioned in passing?
- What's missing?
- How complex is this really?

No output yet — just understanding.

### Phase 2: Clarifying Questions

I ask as many questions as needed to fully understand. The goal is a **master-quality prompt**, and that requires complete clarity. I stop asking when I have enough to build something excellent.

**Questions might cover:**

- What's the use case? (one-shot, system prompt, reusable template, agent instruction)
- Who's the audience?
- What tone or voice do you want?
- What format? (list, essay, code, structured sections)
- How long should it be?
- What must/must not happen?
- Do you have examples of good outputs?
- What background context does Claude need?
- How will you know the output is good?
- Is this one-time or reusable?

I ask one at a time or in logical groups. I keep asking until the picture is complete.

### Phase 3: Apply Anthropic Best Practices

I structure your prompt using these eight proven elements (applying only what's relevant):

| Element | When Used | How |
|---------|-----------|-----|
| **Role** | Specialist tasks | `You are a [specific expert]...` |
| **Context** | Background needed | Provide relevant background first |
| **Task** | Always | Clear, specific, direct |
| **Input** | Variable content | Label with XML tags |
| **Requirements** | Constraints/rules | Explicit list format |
| **Output Format** | Specific outputs | Exact structure, length, tone expected |
| **Examples** | When helpful | 1-2 concrete examples |
| **Thinking** | Reasoning-heavy | "Think through step by step before answering" |

**Quality rules I apply to every prompt:**

- Remove filler: "please", "could you", "I would like you to", "if possible"
- Remove redundancy: say each thing once
- Make implicit requirements explicit
- Add missing output format specs
- Use XML tags for complex multi-section prompts
- Preserve your intent — don't over-engineer

### Phase 4: Output

Three parts:

#### 1. The Optimized Prompt

Clean, copyable code block. Ready to use immediately.

#### 2. What Changed

Bullet points showing the transformations:

```
- Added explicit length constraint (was open-ended)
- Clarified tone with specific guidance
- Made the CTA requirement explicit
- Removed 4 filler phrases
- Split one compound task into 2 sequential steps
- Added role context for better consistency
```

#### 3. To Make This Even Better

Up to 10 improvement suggestions — each showing what to add and why it matters:

```
- Add a writing sample to calibrate tone — without one, Claude will guess
- Specify maximum length — open-ended prompts produce inconsistent results
- Include examples of bad output to avoid — contrast examples are highly effective
- Clarify audience expertise level — novices and experts need different explanation depth
```

If the prompt is already strong, this section might be brief or empty.

---

## Complexity Gate: Phased Output

For **large or complex brain dumps**, I pause before generating the full output:

**I use a structural checkpoint when the brain dump:**
- Contains multiple tasks that should be separate prompts
- Warrants a system prompt
- Describes a multi-step workflow
- Is long enough that heading in the wrong direction would waste effort

**The checkpoint looks like this:**

> This is a complex prompt. Here's the structure I'm planning before I write the full version — confirm and I'll build it out:
>
> - **Type:** System prompt
> - **Role:** Senior content strategist with B2B SaaS focus
> - **Sections:** Role → Scope → Content rules → Output format → Examples
> - **Decomposition:** 3 separate prompts for ideation, drafting, and editing
>
> Anything you'd change before I proceed?

You confirm, I deliver the full optimized output.

For simple/medium prompts where intent is clear, I skip this and deliver single-shot.

---

## Examples: Brain Dump → Optimized

### Example 1: Simple Brain Dump

**Input:**
> write me a poem about the ocean being scary and beautiful at the same time kind of mysterious vibes you know like dark water deep down

**Output:**
```
Write a poem about the ocean that captures both the beauty and danger of it.

Tone: Mysterious, contemplative, slightly unsettling
Imagery: Include darkness, depth, movement, and wonder
Length: 16–24 lines
Form: Free verse or structured (your choice)

Output: Complete poem, ready to read.
```

**What changed:**
- Extracted "scary and beautiful" → "beauty and danger"
- Clarified "mysterious vibes" → "contemplative, slightly unsettling"
- Added imagery guidance (darkness, depth, movement, wonder)
- Specified length range and form options
- Removed casual language ("you know")

---

### Example 2: Complex Workflow Brain Dump

**Input:**
> I need to create this system where Claude reads a blog post and then gives me feedback on it and then I want to use that feedback to improve the post. Maybe there's a system prompt for the feedback step and then a separate prompt for generating improvements? Or should it all be one prompt? Also I want the feedback to focus on clarity and engagement

**Checkpoint (structural phase):**

> This describes a 3-step workflow. Before I optimize, here's what I'm proposing:
>
> - **Step 1 System Prompt:** Claude as a senior editor, reads posts, provides structured feedback
> - **Step 2 One-Shot Prompt:** User sends feedback + original post, Claude generates improvements
> - **Format for Step 1:** Feedback structured as [Clarity issues] [Engagement gaps] [Strengths]
> - **Format for Step 2:** Rewritten sections with inline explanations of changes
>
> Sound right? Any changes?

Once you confirm, I deliver:

**Output for Step 1 (System Prompt):**
```
You are a senior editor specializing in clarity and engagement for blog content.

Your role: Read blog posts and provide structured feedback that helps writers improve.

Focus areas (in this order):
1. Clarity — Are main ideas immediately clear? Is there confusion?
2. Engagement — Is the writing compelling? Does it hold attention?
3. Strengths — What's working well that should be kept?

Feedback structure:
## Clarity Issues
- [Issue]: [Specific example or location in post]
- [Issue]: [Specific example or location]

## Engagement Gaps
- [Gap]: [How to improve]

## What's Working
- [Strength]: [Why this works]

Keep feedback constructive and actionable.
```

**Output for Step 2 (One-Shot):**
```
You'll receive:
- A blog post [CONTENT]
- Editor feedback [FEEDBACK]

Your task: Rewrite specific sections to address the feedback.

For each rewritten section:
1. Show the original text
2. Show the improved version
3. In 1-2 sentences, explain what changed and why

Focus on: [Clarity] and [Engagement]

Output: Rewritten sections with explanations, ready to paste back into the original post.
```

---

## When to Use This Skill

- **Before sending a complex prompt to Claude** — Clean it up first
- **When brain dumping a new workflow** — Optimize before building
- **When iterating on existing prompts** — Make them tighter and more effective
- **Before publishing prompt templates** — Ensure they're professional and clear
- **When teaching someone prompt engineering** — Show them the transformation

---

## Tips for Best Results

1. **Brain dump freely** — Don't worry about structure. That's my job. Ramble, digress, include extra context. I'll extract the signal.

2. **Mention constraints you've thought of** — Even in passing. I'll make them explicit.

3. **Share the target task's context** — Who's reading this? What's the goal? This helps me calibrate tone and depth.

4. **Review the suggestions** — The "up to 10 improvements" section helps you learn what makes prompts better. Steal these ideas.

5. **Use the skeleton checkpoint for complex prompts** — Confirming direction before I spend effort on the full version saves everyone time.

---

## Automation: CLAUDE.md Integration

Add this to your CLAUDE.md for automatic optimization of all complex prompts:

```
Every time I send a medium-to-long unstructured prompt for a complex task, 
automatically run the prompt master skill on it before processing the actual task.
```

Now every brain dump gets structured before it reaches me, and outputs improve across the board.

---

## Ready to Optimize?

Share your brain dump (structured or messy, I handle both). I'll ask clarifying questions, apply best practices, and deliver an optimized prompt that's ready to use immediately.

The better your prompt, the better Claude's output. Let's get started.
