# Personalization Framework

A microsite that says "Prepared for Acme Corp" but contains generic content is a templated form-letter. Personalization is what separates a 1-to-1 asset from a mail-merge.

This document defines four levels of personalization depth and how to gather context to support each.

---

## The 4 Levels

### Level 1 - Surface
Company name, industry, tagline. Anyone reading the about page could write this.

**Effort:** 5 minutes
**Signal to prospect:** "You found my LinkedIn"
**Use when:** Mass ABM campaigns, low-stakes follow-ups

Example sentence: *"Acme Corp is a B2B SaaS company in the HR technology space."*

---

### Level 2 - Situational
Specific pain or opportunity tied to their stage, size, recent activity, or visible state. You can only write this if you actually researched them.

**Effort:** 15-30 minutes
**Signal to prospect:** "You spent more time on me than the rep before you"
**Use when:** Default for any prospect microsite. Below this, do not bother personalizing.

Example sentence: *"Your Series B announcement last month means you're now committing to triple headcount in 18 months - which means your current 2-SDR outbound team will hit a ceiling around month 4."*

---

### Level 3 - Proof-based
Situational + metrics from similar clients you have served. The prospect sees themselves in your case studies.

**Effort:** 30-60 minutes (requires having case study data)
**Signal to prospect:** "You've actually solved this for someone like me"
**Use when:** High-value accounts, late-stage deals, post-meeting follow-ups

Example sentence: *"Three other Series B HR-tech companies we worked with hit similar walls - the closest analog (47 employees, similar ACV band) added 23 meetings/month within 60 days by switching to a TAM-first outbound model."*

---

### Level 4 - Strategic
Proof-based + a custom recommendation tied to a specific aspect of their strategy or constraints. Reads like the first deck of a consulting engagement.

**Effort:** 1-2 hours
**Signal to prospect:** "You're already thinking like a partner"
**Use when:** Top-of-funnel for whale accounts, board-level pitches, accounts where the deal size justifies the prep

Example sentence: *"Given your stated APAC expansion in the Q3 letter, we'd front-load APAC SDR ramp-up over US in the first 60 days - your North American baseline is already strong, and APAC outbound has different timezone/sequencing requirements that take 6 weeks to dial in."*

---

## Required Context by Level

| Field | L1 | L2 | L3 | L4 |
|-------|----|----|----|----|
| Company name | required | required | required | required |
| Industry | required | required | required | required |
| Size/stage | optional | required | required | required |
| Trigger event (recent news) | - | required | required | required |
| Specific pain | - | required | required | required |
| Their current approach | - | optional | required | required |
| Similar-client metrics | - | - | required | required |
| Strategic priorities (from earnings, exec posts, hiring patterns) | - | - | optional | required |
| Decision-maker name + role | - | optional | optional | required |

---

## Where to Find Context

### Free / fast
- Company website (about, careers, customer lists, blog)
- LinkedIn company page (recent updates, headcount trend, leadership posts)
- Founder/exec social profiles (X, LinkedIn) - what are they posting about?
- Their pricing/product page (positioning, ICP signals)
- Crunchbase / Pitchbook (funding, growth stage)
- Glassdoor (culture, friction points)
- News search: `[Company] site:techcrunch.com OR site:reuters.com`

### Tools (if available)
- `/situation-mine` - structured prospect intelligence using the Stealth Offer framework
- `/research` - Serper-driven company research
- `/sales-prep` - if a meeting is scheduled, this builds a full brief

### From your own data
- Past customer cohort with similar attributes (size, stage, ACV, vertical)
- Campaign performance data on similar accounts
- Internal CRM notes / past prospect interactions

---

## Token Mapping by Level

When generating the microsite, map the gathered context to the template tokens. The richer the inputs, the higher the level achieved.

**For `classic.html`:**
- `{{OPENING_INSIGHT}}` is the strongest personalization signal - load Level 2+ here
- `{{STEP_X_DESCRIPTION}}` should reference their specifics, not generic "your team"
- `{{METRIC_X_DETAIL}}` should cite the comparable client at Level 3+
- `{{CTA_TEXT}}` should reference a specific timeline or trigger event

**For `bold.html`:**
- `{{HEADLINE_ACCENT}}` the bold word is often a competitor name, a metric they will recognize, or their own product name
- `{{INSIGHT_LEAD}}` carries the situational depth
- `{{APPROACH_X_TEXT}}` should bend the generic approach to their specific shape

**For `case-study.html`:**
- `{{RELEVANCE_HEADLINE}}` the explicit "why this matters for you" section - Level 3+ critical
- `{{CHALLENGE_QUOTE}}` if you have a real customer quote, use it; if not, write a hypothetical that mirrors the prospect's likely state and label it accordingly

---

## Anti-Patterns

| What you might do | Why it fails |
|-------------------|--------------|
| Replace `{{COMPANY}}` everywhere but leave generic copy elsewhere | Reader feels mail-merged the moment a section reads generic |
| Cite "70% of companies struggle with X" without specifics | Generic stats signal you have no data on them |
| Include 10 personalization points superficially | Sounds robotic; better to have 4 deep, specific points |
| Promise outcomes without comparable evidence | "We'll get you 50 meetings/month" with no proof = pitch deck noise |
| Leave any `{{TOKEN}}` literal in the output | Instant credibility kill |

---

## Self-Check Before Saving

1. Does at least one section reference a specific recent event, metric, or detail about the prospect that proves I researched them?
2. Could I send this to a competitor of the prospect with only `{{COMPANY}}` swapped? If yes, I am at Level 1. Add specificity.
3. Does the CTA tie to a real timeline or trigger event, not a generic "let's chat"?
4. If I claim a comparable client outcome, can I name the cohort (vertical, size, stage) without breaking confidentiality?
