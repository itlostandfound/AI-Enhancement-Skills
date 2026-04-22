# Emailable Report Skill

**This skill was developed specifically for use with Claude.**

## Overview

The Emailable Report skill converts any research output into two professionally formatted HTML files in a single invocation: a styled dark-theme Report.Review.html for internal review, and an Outlook-safe Report.Email.html for copying directly into email clients. It auto-detects input format (Markdown, JSON, CSV, plain text, or files), parses semantic structure (headings, tables, lists, code blocks, images), and generates both versions instantly. The email version uses inline CSS only, no JavaScript, table-based layout, and no emojis—guaranteeing compatibility with Microsoft Outlook and other email clients.

## Why This Is an Improvement

- **Dual-output workflow** — Separates internal review (beautiful styling, dark theme, emojis preserved) from client delivery (stripped down, email-safe, Outlook-compatible)
- **Format auto-detection** — Intelligently handles Markdown, JSON, CSV, or plain text without requiring you to specify the input type
- **Semantic parsing** — Automatically identifies headings, tables, lists, code blocks, images, links, and prose structure
- **Outlook-specific constraints** — Built with understanding that Outlook uses Word's rendering engine (not a web browser) and strips all `<style>` blocks, so generates only inline CSS
- **Email-safe transformations** — Removes emojis, uses table-based layout instead of divs, applies grayscale styling only (no decorative colors)
- **Navigation sidebar** — Review version includes auto-generated anchor links for easy navigation through sections
- **Auto-numbered sections** — Review version auto-generates hierarchical section numbers (1., 1.1, 1.2) for easy reference
- **Zero manual formatting** — Takes any structured content and produces publication-ready HTML without manual cleanup
- **Chainable end step** — Integrates seamlessly at the end of research workflows ("research X and put results in emailable report")

## Unique Insights

**Outlook is not a web browser.** Most HTML-to-email tools fail because they assume email clients render like browsers. Outlook uses Microsoft Word's rendering engine, which strips styles, doesn't support CSS classes, and requires inline styling. This skill builds for Word, not for the web.

**Two outputs solve the polish problem.** You want beautiful, styled output for internal review (builds confidence in quality). But email clients hate decorative colors and emojis. Instead of compromising with one mediocre version, this skill generates two: beautiful for review, safe for email.

**Tables are structural, not decorative.** The email version uses tables for layout (respecting Outlook's constraints) with transparent backgrounds. This lets the email client provide background color while maintaining structure and borders.

## When to Use This Skill

- **After completing research** — Turn findings into client-ready reports
- **Competitor analysis** — Format competitive intelligence for stakeholder sharing
- **Market research** — Professional reports with data tables and findings
- **Meeting notes to clients** — Convert discussion summaries into polished reports
- **Survey results** — Turn survey data into visual, structured reports
- **Technical reports** — Present technical findings in accessible format
- **Data dashboards** — Communicate data insights in email-compatible format

## How to Invoke

- "Place this research into an emailable report"
- "Put this in an emailable report"
- "Do [research task] and put it in an emailable report"
- "Emailable report: [content]"

See SKILL.md for detailed format examples and quality checklists.
