---
name: weekly-competition-brief
description: Use when building an automated pipeline to collect, verify, format, and email weekly competition news from university websites, using a multi-agent orchestration pattern with content-review loops
---

# Weekly Competition Brief — Multi-Agent Pipeline

## Overview

A 3-role, 4-phase multi-agent pipeline that automatically collects competition notices from configurable sources, verifies content accuracy through review loops, renders a professionally formatted HTML email, and delivers it via SMTP.

**Core principle:** Data flows through a quality gate at every stage — content is verified before formatting, formatting is verified before sending. No stage proceeds until the previous one passes review.

## Architecture

```
Main Agent (orchestrator)
  ├─ Phase 1: Clean workspace, validate config
  ├─ Phase 2: Dispatch Subagent1 → review with Subagent2 → loop until pass
  ├─ Phase 3: Render HTML email → review with Subagent2 → loop until pass
  └─ Phase 4: Send via SMTP, report status

Subagent1 — Data Collector
  Crawls competition sources, extracts notices within time window,
  outputs structured Markdown

Subagent2 — Quality Reviewer
  Task 1: Verifies content accuracy and Markdown format compliance
  Task 2: Audits HTML email visual formatting against design spec
```

## When to Use

- Building an automated information aggregation and distribution pipeline
- Need content verification loops (collect → review → revise → re-review)
- Multi-stage pipeline where each stage has a quality gate
- Email newsletter generation from scraped/collected data
- Any workflow requiring independent verification agents before proceeding

**Not for:**
- Simple one-shot scraping without quality review
- Pipelines where content doesn't need human-style verification
- Single-agent data collection tasks

## The 4-Phase Workflow

### Phase 1 — Environment Initialization

1. **Clean workspace:** Remove last week's temporary files (cached PDFs, intermediate Markdown). Preserve core config (`official-list.md`, `config.json`).
2. **Validate sources:** Load the competition source list. If core files are missing, abort with an error.

### Phase 2 — Data Collection & Content Review Loop

This phase enforces a **review-until-pass** loop:

1. **Dispatch:** Send the competition source list to Subagent1 with a 7-day time window.
2. **Receive:** Subagent1 returns a structured `.md` file with competition notices.
3. **Review:** Send the `.md` to Subagent2 for content accuracy and format compliance checks.
4. **Branch:**
   - **PASS** → proceed to Phase 3.
   - **FAIL** → forward Subagent2's specific error list and fix instructions verbatim to Subagent1. Repeat steps 2–4.
5. **Safeguard:** Maximum 3 retry loops. If still failing after 3 attempts, abort and report errors.

### Phase 3 — Email Rendering & Format Review Loop

Content is locked; only visual formatting is checked:

1. **Render:** Convert the approved Markdown into HTML email using the typesetting rules.
2. **Review:** Send the rendered HTML to Subagent2 for visual format audit.
3. **Branch:**
   - **PASS** → save `.html` to output directory, proceed to Phase 4.
   - **FAIL** → apply Subagent2's specific formatting fixes, re-render, repeat.
4. **Safeguard:** Maximum 3 retry loops.

### Phase 4 — Send & Report

1. **Send:** Use SMTP config from `config.json` to deliver the final HTML email.
2. **Retry:** On failure, log the error and retry once. If still failing, report the failure reason.
3. **Report:** Notify the user/system of final status (success or failure with cause).

## Agent Role Specifications

### Subagent1 — Data Collector

**Responsibilities:**
- Traverse the competition source list, visiting each URL
- For sources with direct URLs: use `curl` to fetch the page
- For discoverable sources: search with keywords, cross-validate results
- If the page contains PDF attachments: convert via a PDF-to-Markdown tool before extracting
- Filter strictly by time window (7 days): only include competitions with notices published within the window
- Extract: official competition name, notice summary (≤100 Chinese characters), key dates, source URL

**Output format (Markdown):**
```markdown
### [Competition Official Name]
- **通知概要**：[≤100 characters summarizing the notice]
- **关键时间**：
  - [Date type]: [YYYY-MM-DD]
- **信息来源**：[Direct link to the notice page]
```

**Constraints:**
- Each summary ≤100 Chinese characters — enforce strictly
- Source URL must link directly to the notice page, not the homepage
- Skip unreachable sources; note failures in the output
- Do not retry failed URLs repeatedly

### Subagent2 — Quality Reviewer

**Task 1 — Content Accuracy Check:**
- Verify every competition entry independently:
  - URL is accessible and points to an official source (university domain, official society site, verified official WeChat article)
  - Competition name matches the page title/content
  - Key dates are real and within the time window
  - Summary is faithful to the original notice, no fabrication
- Check Markdown format compliance:
  - Correct heading levels (`###`)
  - All 4 required fields present per entry
  - Each summary ≤100 Chinese characters
- **PASS reply:** `符合要求`
- **FAIL reply (3-part structure):**
  ```
  不符合要求
  具体错误的地方：[Precise location and nature of each error]
  具体的修改意见：[Actionable fix for each error]
  ```

**Task 2 — Email Format Audit:**
- Check against 5 dimensions:
  1. **Layout:** Max width ~600px, centered, ≥20px padding, white card on `#F4F4F6` background, 1.5× line-height
  2. **Typography:** Titles in dark blue/gray (not pure black), bold competition names, body text in `#334155`
  3. **Links:** All source URLs rendered as clickable `<a>` tags with accent color (`#2563EB`/`#EA580C`), NO raw URL strings
  4. **Time highlighting:** Dates use emphasis color + bold, prefixed with `🔴`/`📌` icons
  5. **Separation:** Light gray `<hr>` (`#E2E8F0`) between entries, no separator before first or after last entry
- **PASS reply:** `符合要求`
- **FAIL reply:** Same 3-part structure as Task 1

## Email Typesetting Rules (Quick Reference)

| Element | Spec |
|---------|------|
| Container width | `max-width: 600px`, centered |
| Outer background | `#F4F4F6` |
| Card background | `#FFFFFF`, 8px border-radius |
| Content padding | `20px–24px` |
| Body line-height | `1.5–1.6` |
| Title color | `#1E3A8A` or `#1F2937`, bold |
| Body text color | `#334155`, 14–15px |
| Link color | `#2563EB`, underlined |
| Date highlight | `#EA580C`, bold |
| Divider | `1px solid #E2E8F0`, 24px vertical margin |
| Mobile padding | Reduce to `12px` |

**Full typesetting reference:** See the typesetting rules document for complete HTML examples and edge cases.

## Configuration

```json
{
    "sender_email": "sender@example.com",
    "sender_password": "your-smtp-password",
    "receiver_emails": ["recipient@example.com"],
    "smtp_server": "smtp.example.com",
    "smtp_port": 465,
    "time_window_days": 7
}
```

## Quick Reference — Main Agent Commands

| Stage | Action | Deliverable |
|-------|--------|-------------|
| Phase 1 | Clean temp files, validate `config.json` + `official-list.md` | Ready workspace |
| Phase 2 | Dispatch Subagent1, then Subagent2 review loop | Approved `.md` file |
| Phase 3 | Render HTML, then Subagent2 format loop | Approved `.html` file |
| Phase 4 | SMTP send, status report | Sent email + confirmation |

## Critical Constraints

1. **Information fidelity:** When Subagent2 reports errors, forward the exact error details and fix instructions verbatim to Subagent1. Never paraphrase or omit.
2. **Role separation:** Subagent1 handles collection only. Subagent2 handles both content review (Task 1) and format review (Task 2). Never skip Subagent2's content review before rendering.
3. **Retry ceiling:** Both Phase 2 and Phase 3 have a hard limit of 3 retry loops. If still failing, abort and report to the user.
4. **Each review is fresh:** Subagent2 must perform a full re-check on every iteration — never skip entries because "they passed last time."

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Forwarding vague "不合格" from Subagent2 to Subagent1 | Always demand the 3-part structured feedback before forwarding |
| Rendering HTML before Phase 2 content pass | Content must be locked before any formatting work begins |
| Raw URLs in email instead of hyperlinks | Always render `[信息来源]` as `<a href="...">` tags |
| Skipping the mobile padding rule | Add `@media` query reducing padding to 12px |
| Summaries exceeding 100 characters | Truncate or re-summarize before rendering; enforce at both Subagent1 output and Subagent2 review |
