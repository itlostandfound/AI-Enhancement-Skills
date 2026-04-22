---
name: emailable-report
description: Convert research output into two HTML reports — a styled dark-theme review
  version and a clean email-safe version for copying into Microsoft Outlook. Trigger on
  "place research output into an emailable report", "put this in an emailable report",
  or "do X and put it in an emailable report".
allowed-tools:
  - Write
  - Read
---

# Emailable Report Skill

Convert any research output into two professionally formatted HTML files in a single invocation:

1. **Report.Review.html** — Dark-themed, styled, beautiful. For internal review of content before sending.
2. **Report.Email.html** — Email-safe, Outlook-optimized, emoji-free. Copy-paste into Outlook for client delivery.

This skill saves you hours of manual formatting when converting research data to client-ready emails.

---

## When to Use This Skill

**Trigger phrases:**

- "Place research output into an emailable report"
- "Put this in an emailable report"
- "Do X and then put it in an emailable report" (chaining at end of research)
- "Emailable report"

**Use cases:**

- You've completed research (AI-assisted or manual) and need to send results to clients
- You have data, analysis, tables, or summaries that need professional formatting
- You want to review content before sending (Review version) and then ship it (Email version)

**What it handles:**

Research output in ANY format — executive summaries, market analysis, competitive intelligence, technical reports, data dashboards, meeting notes, research briefs, survey results, financial summaries.

---

## How It Works: 5 Steps

### Step 1: Detect Input Format

The skill auto-detects your input. Provide content in one of these ways:

- **File reference** — "Look at research.md" or "Use the file at /path/to/file"
  - The skill will use Read tool to retrieve the file
- **Markdown** — Content with `##` headings, `|` table pipes, `- ` bullets
- **JSON** — Structured data starting with `{` or `[`
- **CSV** — Comma-separated values with consistent columns
- **Plain text** — Any prose, conversation context, or unstructured content

The skill examines the content and routes to the appropriate parser. No need to tell it which format — it just works.

### Step 2: Parse & Understand Structure

The skill analyzes your content to identify:

- **Headings** → H1, H2, H3, H4 hierarchy for section structure
- **Tables** → Data tables with rows and columns
- **Lists** → Bullet points, numbered lists, nested lists
- **Code blocks** → Technical content, code snippets
- **Images & links** → Embedded references
- **Prose** → Body text, paragraphs, descriptions

Everything is mapped to a semantic structure.

### Step 3: Generate Report.Review.html

A polished, dark-themed version designed for internal review:

**Styling:**
- **Background** — Dark navy (`#1a1a2e`)
- **Text** — Light gray (`#e0e0e0`) for comfortable reading
- **Accents** — Corporate blue (`#0f3460`) and highlight red (`#e94560`)
- **Tables** — Alternating row colors, colored headers, padded cells
- **Navigation** — Sidebar with anchor links to each section
- **Section numbers** — Auto-generated (1., 1.1, 1.2...) for easy reference
- **Code blocks** — Dark monospace with highlight borders
- **Emojis** — Preserved ✓

**Use this version to:**
- Review content accuracy and structure
- Check formatting and readability
- Approve before sending to clients

### Step 4: Generate Report.Email.html

A clean, email-safe version designed to paste into Microsoft Outlook:

**Critical constraints (Outlook compatibility):**
- **ALL CSS is inline** — No `<style>` blocks (Outlook strips them)
- **NO JavaScript** — Blocked by all email clients
- **NO external resources** — No CDN links, no external images
- **Table-based layout** — Respects Outlook's Word rendering engine

**Styling:**
- **Tables** — Transparent backgrounds, visible borders only (`border: 1px solid #333333`)
- **Text colors** — Black body text, grays for secondary content
- **Headings** — Font size + bold only (no decorative colors)
  - H1: 18px bold
  - H2: 16px bold
  - H3: 14px bold
  - H4: 12px bold
- **Links** — Standard Outlook blue (`#0563C1`)
- **Emojis** — REMOVED (all Unicode emoji ranges stripped)
- **Decorative colors** — None (only grayscale/blacks for hierarchy)

**Result:** A file that pastes cleanly into Outlook, renders consistently across email clients, and looks professional without any formatting surprises.

### Step 5: Output & Confirm

Both files are created simultaneously in your current working directory:

- `Report.Review.html` — Open in your browser to review
- `Report.Email.html` — Copy content from here into Outlook

The skill tells you:
- Both files created ✓
- Their location
- Next steps

---

## Input Format Examples

### Example 1: Markdown Input

```markdown
## Executive Summary
This market report analyzes Q3 growth trends.

### Key Findings

| Metric | Value | Change |
|--------|-------|--------|
| Revenue | $2.1M | +12% |
| Users | 15,000 | +8% |

- Finding 1: Market demand is increasing
- Finding 2: Pricing power is strong
```

**What the skill does:** Parses headings, converts table to HTML `<table>`, converts bullets to `<ul><li>`, creates both HTML versions automatically.

### Example 2: File Input

User: "Put the research from market_analysis.json into an emailable report"

**What the skill does:** Reads the file using Read tool, detects JSON format, parses structure, generates both HTML files.

### Example 3: Plain Text / Conversation Context

User: "Here's our findings: Revenue is up 15%. Customer satisfaction improved. Next steps include market expansion. Put this in an emailable report"

**What the skill does:** Analyzes prose, identifies key points, structures into sections, generates both HTML files.

---

## Supported Content Types

The skill handles all of these dynamically:

- ✓ **Bullet points & unordered lists**
- ✓ **Numbered lists**
- ✓ **Nested lists** (multiple depth levels)
- ✓ **Tables with data** (most common in research)
- ✓ **Headings & sections** (H1–H4 hierarchy)
- ✓ **Code blocks & technical content**
- ✓ **Images & embedded links**
- ✓ **Mixed content** (any combination of the above)

**No special formatting needed.** The skill adapts to whatever structure your input has.

---

## File Location

**Default behavior:**
- Both files created in your current working directory

**Custom folder:**
- If you specify a folder in your prompt ("save to `/my/folder`"), the skill uses that
- Example: "Put research into emailable report in the `/Volumes/Reports/` folder"

**Home directory:**
- Never uses `~/` unless you explicitly ask

**Filenames:**
Always:
- `Report.Review.html`
- `Report.Email.html`

---

## Email Version Special Considerations

### Why All CSS Must Be Inline

Outlook uses Microsoft Word's rendering engine (not a web browser). It:
- Strips `<style>` blocks entirely
- Doesn't support CSS classes or selectors
- Requires all styles in `style="..."` attributes

### Why No JavaScript

Email clients block all JavaScript for security. The Email version is pure HTML.

### Why Tables Must Be Transparent

When users paste the HTML into Outlook, they want it to adopt their email's background color and styling. Transparent tables let the email client handle the background while maintaining the table structure and borders.

### Why Emojis Are Removed

Some email clients render emojis inconsistently, and they can break Outlook's Word rendering. The Email version strips all emoji characters for maximum compatibility:

- 😀 → removed
- ❌ → removed
- 🚀 → removed
- Any other emoji → removed

The Review version keeps emojis for internal use.

---

## Workflow Examples

### Example A: End-of-Research Trigger

```
1. You complete research: "I've analyzed Q3 market data. Here's the summary:
   - Revenue: +15%
   - Users: +8%
   - Churn: -2%"

2. You ask: "Put this in an emailable report"

3. Skill generates both HTML files instantly
```

### Example B: Research + Report Chaining

```
1. You ask: "Research the top 3 competitors in SaaS and put results in an emailable report"

2. Skill:
   - Researches competitors
   - Structures findings
   - Generates both HTML files
```

### Example C: File-Based Input

```
1. You have a file: research_findings.csv

2. You ask: "Put research_findings.csv into an emailable report"

3. Skill:
   - Reads the CSV file
   - Parses structure
   - Generates both HTML files
```

---

## Quality Checklist: Review Version

Open `Report.Review.html` and verify:

- ✓ All content is present and correct
- ✓ Headings are properly hierarchical
- ✓ Tables display clearly with color-coded rows
- ✓ Lists are properly formatted
- ✓ Images/links are included
- ✓ Navigation sidebar is functional
- ✓ Overall look is professional and readable

If something is wrong, tell me and I'll regenerate.

---

## Quality Checklist: Email Version

Before copying into Outlook:

- ✓ No emojis visible
- ✓ Tables have visible borders but no fill color
- ✓ Headings use size/bold, not color
- ✓ All text is black or dark gray
- ✓ Links are blue
- ✓ No JavaScript errors in browser console
- ✓ Minimal, clean appearance

Copy the entire HTML content from `Report.Email.html`, paste into Outlook, and send.

---

## Tips for Best Results

1. **Provide context** — If your input is messy, give me a sentence about what type of research this is (e.g., "This is competitor analysis")

2. **Let the skill auto-detect** — You don't need to tell me the format. Just provide the content.

3. **Check the Review version first** — Always open and review `Report.Review.html` before sending the Email version. Catches any parsing issues.

4. **Use the Email version as-is** — Copy the entire HTML file into Outlook. Don't edit it manually (defeats the purpose).

5. **Custom folder** — If you want files saved to a specific location, mention it in your trigger: "Put this into emailable report in `/my/folder/`"

---

## Ready?

Provide your research output and ask me to place it into an emailable report. I'll generate both HTML files instantly.

Example: "Place this market research into an emailable report"
