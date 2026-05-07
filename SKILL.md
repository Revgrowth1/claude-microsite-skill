---
name: microsite
description: Generate a personalized 1-to-1 microsite (a single self-contained HTML page) for a specific prospect, account, or audience. Templatized brand system - drop in your own colors, fonts, and copy via brand.json, then ship personalized account-based-marketing pages, custom proposals, "Prepared for {Company}" pitch decks, or personalized case studies. USE WHEN user says "microsite" OR "/microsite" OR "personalized microsite" OR "build a microsite for [company]" OR "1-to-1 page for" OR "ABM landing page" OR "account-based landing page" OR "personalized page for" OR "custom page for [prospect]" OR "prospect microsite" OR "Prepared for [company]" OR wants a personalized HTML asset for a specific named account.
---

# /microsite - Personalized Microsite Generator

Generate a self-contained personalized HTML microsite for a specific prospect. Branded via a single `brand.json` config file - swap out colors, fonts, and brand text once, and every microsite you generate inherits your identity.

This skill ships with **3 templates**, **4 personalization depth levels**, and a **portable component library**. Designed to be installed and used by anyone - no hardcoded brand assumptions.

---

## What This Generates

A single `.html` file, mobile-friendly, self-contained (no build step, no server, no dependencies beyond Google Fonts CDN). Open in browser, deploy to Vercel/Netlify, attach to email, or share as a link.

Examples of what it produces:
- "Prepared for Acme Corp" - a personalized "How we'd work with you" microsite
- "Why Acme Should Move Off [Competitor]" - a personalized pitch
- "What We Built for Stripe" - a personalized case study with results
- ABM landing pages tied to specific named accounts

---

## Setup (First Run Only)

If `brand.json` does not exist in the skill directory, copy from `brand.json.example` and edit:

```bash
cp ~/.claude/skills/microsite/brand.json.example ~/.claude/skills/microsite/brand.json
```

Then open `brand.json` and fill in:
- Brand name, tagline, URL
- Color palette (hex values)
- Font family (and matching Google Fonts import URL)
- Default output directory

The skill reads this file before generating anything. **Edit it once, every microsite picks up your brand.**

---

## Trigger Modes

| Trigger | Template | Best For |
|---------|----------|----------|
| `/microsite {Company}` | `classic` (default) | Standard "Prepared for X" consultant-style microsite |
| `/microsite bold {Company}` | `bold` | Hero-driven punchy pitch with one big claim |
| `/microsite case-study {Company}` | `case-study` | Results-forward "what we did for similar company" framed for the prospect |
| `/microsite {template} for {Company}` | any | Explicit template selection |

If the user asks for "a microsite for Acme Corp" without specifying a template, default to `classic`.

---

## Workflow

### Step 1 - Load Brand Config

Read `~/.claude/skills/microsite/brand.json`. If it does not exist:

1. Read `brand.json.example` instead
2. Tell the user: "No `brand.json` found - using example defaults. Copy `brand.json.example` to `brand.json` and edit it to apply your own brand."

Extract these values for token replacement:
- `brand.name`, `brand.tagline`, `brand.url`, `brand.footer_text`
- `colors.background`, `colors.text_primary`, `colors.text_secondary`, `colors.text_muted`, `colors.text_dim`, `colors.accent`, `colors.accent_glow`, `colors.card_bg`, `colors.card_border`, `colors.dark_bg`
- `fonts.heading`, `fonts.body`, `fonts.import_url`, `fonts.heading_weight`
- `output.directory`

### Step 2 - Determine Template

| Argument | Template file |
|----------|---------------|
| (none) or `classic` | `templates/classic.html` |
| `bold` | `templates/bold.html` |
| `case-study` | `templates/case-study.html` |

### Step 3 - Gather Prospect Context

Ask the user (or pull from prior conversation context) for:

**Required:**
- Company name
- Industry / what they do
- Why they would care (the situation/pain you are addressing)

**Recommended:**
- Company size or stage (employee count, ARR band, growth phase)
- Their current approach to the problem
- A specific signal or trigger event (recent funding, hire, expansion, product launch)
- Decision maker name + role (if known)

**Strategic (best output):**
- Metrics from similar clients you have served
- The specific angle/hook you want to lead with
- The CTA / next step you want on the page

If the user provides a one-line brief like "Acme Corp - they sell HR software, fundraised Series B last week, we want to pitch our outbound services," extract what you can, ask one targeted follow-up if a critical field is missing, then proceed.

For deeper personalization, read `references/personalization.md`.

### Step 4 - Map Context to Tokens

Every template uses `{{TOKEN}}` placeholders. Read your chosen template file to see the full list. Common tokens across all templates:

**Brand tokens** (from brand.json - replace verbatim):
- `{{BRAND_NAME}}`, `{{BRAND_TAGLINE}}`, `{{BRAND_URL}}`
- `{{COLOR_BG}}`, `{{COLOR_TEXT}}`, `{{COLOR_ACCENT}}`, etc.
- `{{FONT_HEADING}}`, `{{FONT_BODY}}`, `{{FONT_IMPORT_URL}}`
- `{{FOOTER_TEXT}}`

**Prospect tokens** (from gathered context):
- `{{COMPANY}}` - prospect company name
- `{{COMPANY_TAGLINE}}` - what they do, one line
- `{{INDUSTRY}}` - their industry
- `{{DATE}}` - current date in "Month DD, YYYY" format
- `{{DECISION_MAKER}}` - if known, otherwise omit/blank

**Content tokens** (template-specific - varies by template):
- `{{HEADLINE}}`, `{{SUBHEAD}}`, `{{INSIGHT}}`, `{{STEP_1_TITLE}}`, `{{METRIC_1_VALUE}}`, etc.

### Step 5 - Generate the HTML

1. Read the template file
2. Replace **every** `{{TOKEN}}` with its mapped value (use `Edit` tool with `replace_all: true` for each token, or build the file with `Write` after assembling content)
3. Verify no `{{TOKEN}}` placeholders remain in the output

Important:
- Brand tokens are global (same value everywhere)
- Content tokens may appear once - make every replacement count
- If a recommended token has no value (e.g., user did not provide a decision maker), use a sensible neutral fallback or remove that line entirely. Never leave `{{TOKEN}}` literal in output.

### Step 6 - Save and Open

Save to `{output.directory}/{company-slug}-{template}.html`. Slugify the company name (lowercase, hyphenated, alphanumeric only).

Then open in browser:
```bash
open "{output.directory}/{company-slug}-{template}.html"
```

### Step 7 - Suggest Next Steps

After the file opens, tell the user:
- The path it was saved to
- One suggestion for what to do next (deploy to Vercel, attach to email, share as link, iterate on a specific section)

---

## File Structure

```
~/.claude/skills/microsite/
├── SKILL.md                      # This file
├── README.md                     # Setup guide for new users
├── brand.json                    # YOUR brand config (gitignored if shared)
├── brand.json.example            # Template - copy to brand.json
├── templates/
│   ├── classic.html              # Default: consultant-style pitch
│   ├── bold.html                 # Hero-driven punchy variant
│   └── case-study.html           # Results-forward case study
├── references/
│   ├── components.md             # Reusable HTML/CSS components
│   └── personalization.md        # 4-level personalization framework
└── examples/                     # Filled-in example outputs (reference only)
```

---

## Personalization Depth

Always aim for at least **Situational** depth (Level 2). Read `references/personalization.md` for the framework.

| Level | What It Looks Like | Effort |
|-------|-------------------|--------|
| 1. Surface | Company name + industry | Low |
| 2. Situational | Specific pain tied to their stage/size | Medium |
| 3. Proof-based | + metrics from similar clients | Medium-high |
| 4. Strategic | + custom recommendation tied to their strategy | High |

A microsite at Level 1 is a templated form-letter. A microsite at Level 4 reads like you spent 4 hours on it.

---

## Brand Customization Rules

- Edit only `brand.json` - templates inherit from CSS variables
- Color values must be hex (e.g., `#FFA500`)
- Font names must match the Google Fonts URL exactly (e.g., `Montserrat`)
- If you swap fonts, update both `fonts.heading`/`fonts.body` AND `fonts.import_url`
- The skill never mutates `brand.json` - only reads it

---

## Self-Check Before Saving

1. **No leftover tokens** - search the output for `{{` and confirm zero matches
2. **Brand applied** - colors/fonts in the output match `brand.json`
3. **Personalization present** - prospect-specific content appears in at least 3 sections (not just the header)
4. **Self-contained** - only Google Fonts CDN referenced; no broken images or external scripts
5. **Mobile-friendly** - viewport meta tag present, max-width container set

---

## Integration with Other Skills

**Upstream (feeds context into this skill):**
- `/situation-mine` - prospect intelligence, pain points
- `/research` - company research output
- `/sales-prep` - meeting prep brief
- `/icp-list` - target account context

**Downstream (uses microsite output):**
- Cold email follow-up - link to the personalized microsite
- Pre-meeting send - "Here is a page I made for you"
- Post-meeting recap - "Prepared for {Company}" follow-up asset
- Vercel deploy - host the page at a personalized URL
