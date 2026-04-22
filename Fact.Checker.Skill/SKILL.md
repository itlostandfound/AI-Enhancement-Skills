---
name: fact-checker
description: Systematically verify factual claims in any content using web search and evidence-based analysis. Use when asked to fact-check, verify, or validate content — AI-generated output, user-written documents, or third-party articles. Produces a structured report with a verdict for each claim.
allowed-tools:
  - WebFetch
  - Read
  - WebSearch
---

# Fact Checker Skill

Systematically verify factual claims in any content using evidence-based web search, source hierarchy analysis, and a rigorous 7-point rating system. This skill works on three types of content: AI-generated output, your own documents, or third-party articles.

---

## The 7-Point Rating Scale

Each claim receives one of these verdicts:

- **TRUE** — Accurate and fully supported by reliable evidence
- **MOSTLY TRUE** — Accurate but missing context or minor details
- **MIXED** — Contains both true and false elements; sub-claims are decomposed below
- **MOSTLY FALSE** — Misleading or largely inaccurate; has a kernel of truth
- **FALSE** — Demonstrably incorrect; directly contradicted by evidence
- **UNVERIFIABLE** — No authoritative source can confirm or deny the claim
- **OUTDATED** — Was true but is no longer accurate; current state noted

---

## How This Works: 5 Phases

### Phase 1: Claim Extraction (Separate Pass)

Before any verification happens, I read the entire content and extract ONLY verifiable factual claims.

**What gets extracted:**
- Factual assertions ("X is Y", "X has property Y")
- Statistical claims ("40% of X", "in year 2024")
- Attributions ("X said Y", "X did Y", "X published/released Y")
- Causal claims ("X leads to Y")
- Historical events ("X happened on date Y", "X occurred in location Y")
- Technical specifications ("X has Y capability", "X supports Y format")

**What gets skipped (with explanation):**
- Opinions ("This approach seems more efficient" — subjective judgment)
- Recommendations ("You should consider X" — advice, not fact)
- Predictions ("In the future, AI will..." — cannot verify against current evidence)
- Rhetorical statements or hyperbole

Each skipped item is documented with a reason, so you know why it wasn't checked.

**Deliverable:** Numbered list of extracted claims (1, 2, 3...) with the original text. I ask for your confirmation before proceeding to verification. This prevents wasted effort on claims you want to remove or clarify.

---

### Phase 2: Claim Classification

For each claim that passes Phase 1, I classify it into one of six types:

1. **Factual Assertion** — "X is Y" or "X has property Y"
2. **Statistical/Numeric** — Percentages, counts, measurements with or without year
3. **Attribution** — "X said Y" or "X did/released/published Y"
4. **Causal** — "X causes Y" or "X leads to Y"
5. **Historical** — Events tied to dates, locations, or historical periods
6. **Technical Specification** — Capabilities, compatibility, format support

This classification helps me search strategically. For example, a statistical claim needs different evidence sources (government data, research reports) than an attribution (news archives, official statements).

---

### Phase 3: Verification

For each claim, I conduct a rigorous verification using the **6-tier source hierarchy**:

**Source Hierarchy (Highest to Lowest Authority):**
1. **Official organization pages** — Direct from the source (company, government, institution)
2. **Peer-reviewed research** — Studies published in academic journals
3. **Government statistics/documentation** — Census data, regulatory filings, official reports
4. **API docs, official release notes** — Technical documentation from source
5. **Established news organizations** — Reuters, AP, BBC, Wall Street Journal, etc.
6. **Third-party aggregators** — Wikipedia, fact-checking sites, blogs (lowest authority; used only to find primary sources)

**Verification strategy:**
- Perform 2-3 searches per claim (variations, related queries)
- Search for counter-evidence explicitly (what contradicts this claim?)
- Note source dates — recency matters. A 2021 source contradicted by 2024 data means the claim is outdated
- Decompose complex claims into sub-claims if needed
- Look for context shifts: was the claim true in one context but stated as universal?

---

### Phase 4: Verdict Assignment

I assign a rating from the 7-point scale based on evidence.

**For TRUE/MOSTLY TRUE/FALSE/UNVERIFIABLE:** Straightforward assignment based on evidence strength.

**For MIXED or MOSTLY FALSE:** I provide extra detail:
- **Sub-claim breakdown** — Which parts are true vs. false
- **Mechanism of inaccuracy** — Why the claim failed:
  - Omission (missing important context)
  - Cherry-picking (true fact used to support a false conclusion)
  - Outdated data (was true, no longer is)
  - Overstated (directionally correct but magnitude is wrong)
  - Misattribution (claim attributed to wrong source)
  - Scope creep (claim is true for X but stated as universal)
- **Correct version** — What the accurate statement should be, with citation

---

### Phase 5: Report Generation

The final report has two sections:

#### Summary Table

```
| Rating      | Count |
|-------------|-------|
| TRUE        | 5     |
| MOSTLY TRUE | 2     |
| MIXED       | 1     |
| MOSTLY FALSE| 0     |
| FALSE       | 1     |
| UNVERIFIABLE| 1     |
| OUTDATED    | 0     |
```

#### Overall Assessment

1-2 sentences summarizing the content's factual health:
- "Factually clean — all claims verified or unverifiable" (green)
- "Needs minor corrections — 1-2 MOSTLY FALSE claims, rest accurate" (yellow)
- "Needs significant corrections — multiple FALSE or MOSTLY FALSE claims" (red)

#### Per-Claim Detail

For each claim:

```
---
Claim #3: "X generates 40% more revenue than Y"
Type: Statistical
Verdict: MOSTLY FALSE

Analysis:
The 40% figure appears in one 2021 Gartner report but contradicts more 
recent 2024 data. Directionally correct (X does generate more revenue) 
but significantly overstated.

Evidence:
- 2021 Gartner Industry Report: "40% more" ✓ supports claim (but outdated)
- 2024 IDC Annual Report: "12% more" ✗ contradicts claim (current)

Mechanism of inaccuracy: Outdated data presented as current fact

Correct version: "X generates approximately 12% more revenue than Y 
(IDC, 2024)."

Sources:
1. https://... — Gartner Industry Report, 2021
2. https://... — IDC Annual Report, 2024
---
```

---

## Three Use Cases

### Use Case 1: AI-Generated Content

**Trigger phrase:** "Fact-check this [content]" or "Run the fact checker skill on this"

Paste or reference AI-generated text (from Claude, ChatGPT, or another model). I extract claims, verify them, and flag hallucinations or outdated information before you share it.

**Example:** "Fact-check this LinkedIn post I just drafted" → I verify every factual claim in it.

### Use Case 2: Your Own Documents

**Trigger phrase:** "Fact-check my [document]" or "Verify this article/outline"

Reference a file you've written or an outline you're building. I can read it directly (using Read tool) and verify all factual claims.

**Example:** "Fact-check my research proposal" → I read the file and verify every data point.

### Use Case 3: Third-Party Content

**Trigger phrase:** "Fact-check this article" or "Verify claims in [URL/content]"

Paste an article, social media post, or external content. I verify all claims and highlight misinformation.

**Example:** "Fact-check this blog post about AI safety" → I verify every factual claim and flag misleading statements.

---

## Opinions & Non-Verifiable Claims

When I encounter non-factual statements, I skip them with an explanation:

> **Skipped:** "This approach seems more efficient" — opinion/subjective judgment, not verifiable

> **Skipped:** "You should consider this strategy" — recommendation, not a factual claim

> **Skipped:** "In the future, AI will become sentient" — prediction, cannot be verified against current evidence

This transparency helps you understand what was checked and what wasn't.

---

## Integration: The Content Pipeline

This skill pairs well with other writing skills in a workflow:

**Generate** → **Fact Check** → **Humanize** → **Publish**

1. Generate content (draft essay, social post, article)
2. Run Fact Checker on it (catches hallucinations, outdated claims)
3. Run Humanizer on it (removes AI writing patterns)
4. Publish with confidence

---

## What You Bring

When using this skill, provide:
- **The content** (paste directly, reference a file path, or paste a URL)
- **Optional context** (e.g., "This is a technical post aimed at engineers" helps me calibrate source authority)
- **Any claims you want prioritized** (e.g., "Focus on the statistics about market size")

That's it. I handle the extraction, verification, and reporting.

---

## When to Use This Skill

- **Before publishing:** Fact-check your own writing to catch errors
- **Before sharing AI output:** Verify that Claude didn't hallucinate
- **Analyzing third-party content:** Identify misleading claims in articles or posts
- **Research validation:** Confirm that sources cited are accurate and current
- **Compliance/accuracy checks:** Ensure published content is factually defensible

---

## What You Get Back

A structured report with:
- **Summary table** of claim verdicts
- **Overall health assessment** (clean / minor fixes / major fixes)
- **Per-claim breakdown** with evidence, sources, and corrections
- **Clear explanations** of what was checked and why

Ready to fact-check something? Share the content, and I'll get started.
