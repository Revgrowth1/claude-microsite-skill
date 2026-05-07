# Microsite Skill - Setup Guide

A Claude Code skill that generates personalized 1-to-1 microsites for any prospect or named account. Branded once via `brand.json`, then every microsite you generate uses your colors, fonts, and identity.

Designed to be installed and shared. No hardcoded brand assumptions.

---

## What You Get

- 3 templated microsite layouts (`classic`, `bold`, `case-study`)
- 1 brand config file (`brand.json`) - the only thing you customize
- A 4-level personalization framework
- A self-contained component library
- A full SKILL.md that teaches Claude how to generate microsites for you

You will be able to say `/microsite Acme Corp` (or just "build me a microsite for Acme Corp") and get back a personalized HTML page in your brand.

---

## Install

### 1. Drop the skill into your Claude Code skills directory

```bash
# If you received the skill as a folder:
cp -r microsite ~/.claude/skills/

# If you received it as a zip:
unzip microsite.zip -d ~/.claude/skills/
```

Verify the structure:
```
~/.claude/skills/microsite/
├── SKILL.md
├── README.md            <- you are here
├── brand.json.example
├── templates/
│   ├── classic.html
│   ├── bold.html
│   └── case-study.html
└── references/
    ├── components.md
    └── personalization.md
```

### 2. Create your brand.json

```bash
cp ~/.claude/skills/microsite/brand.json.example ~/.claude/skills/microsite/brand.json
```

### 3. Edit brand.json with your brand

Open `~/.claude/skills/microsite/brand.json` and customize:

- **brand.name** - your company name (e.g., "Acme Consulting")
- **brand.tagline** - one-line description of what you do
- **brand.url** - your website URL
- **colors.\*** - hex values for your brand palette
- **fonts.\*** - font family + matching Google Fonts import URL
- **output.directory** - where generated microsites should be saved (default: `~/Downloads/microsites`)

The `_examples` block at the bottom shows alternative palettes (dark premium, blue corporate). Copy from those if you need inspiration.

### 4. Verify the skill is registered

In Claude Code, type `/` and look for `microsite` in the slash command list. If it appears, you are set up.

---

## Use

### Quickest path
```
/microsite Acme Corp
```

Claude will ask 1-3 questions to gather context (industry, situation, etc.), then generate a personalized HTML page using the `classic` template and your brand. The file opens automatically.

### Pick a different template
```
/microsite bold Acme Corp
/microsite case-study Acme Corp
```

### One-shot with full context
```
/microsite Acme Corp - they sell HR software, just raised Series B,
we want to pitch outbound services. Use the case-study template.
```

Claude will skip the clarifying questions and generate directly.

### Without a slash command
Any of these work too:
- "build me a microsite for Acme Corp"
- "personalized page for Acme Corp"
- "ABM landing page for Acme Corp"
- "Prepared for Acme Corp pitch"

---

## What the Output Looks Like

A single self-contained `.html` file:

- Uses your brand colors and fonts (from `brand.json`)
- Personalized "Prepared for {Company}" header
- Specific to that prospect's situation, not a templated form-letter
- Mobile-responsive
- No build step, no dependencies beyond Google Fonts CDN
- Ready to deploy to Vercel/Netlify, attach to email, or share as a link

---

## Customizing Beyond brand.json

If you want more control:

| What you want | Where to edit |
|---------------|---------------|
| Different colors / fonts | `brand.json` |
| Different content structure (more sections, fewer steps) | `templates/{name}.html` - edit the HTML structure, keep the `{{TOKEN}}` placeholders |
| New layout entirely | Copy a template as a starting point, see `references/components.md` for the component vocabulary |
| Different output location | `output.directory` in `brand.json` |
| Default template | Edit "Trigger Modes" section in `SKILL.md` |

---

## Troubleshooting

### "No brand.json found"
You skipped step 2. Run:
```bash
cp ~/.claude/skills/microsite/brand.json.example ~/.claude/skills/microsite/brand.json
```

### Output looks unstyled / fonts not loading
Check that `fonts.import_url` in `brand.json` is a valid Google Fonts URL and matches the `heading` and `body` font names. Open the URL in a browser - it should return CSS.

### Tokens like `{{COMPANY}}` appear in the output
Claude missed a substitution. Open the file, find any leftover `{{...}}`, and ask Claude: "There are leftover tokens in the microsite for {Company}, please fill them in or remove them."

### I want to remove or rebrand the footer
Edit `brand.footer_text` in `brand.json`. To kill the footer entirely, edit each template HTML and remove the `<footer>` block.

---

## Sharing This Skill

The skill is a folder. You can:
- Zip it: `cd ~/.claude/skills && zip -r microsite.zip microsite/`
- Share over Slack / email / Drive
- The recipient drops it into their `~/.claude/skills/`, edits their own `brand.json`, and they are running

**Important:** Tell recipients to NOT share their `brand.json` if it contains anything proprietary - only share `brand.json.example`. Your colors and brand text are yours.

If checking into git, add to `.gitignore`:
```
brand.json
```

---

## Credits

Built on top of design patterns from the `/html-page` skill. The component vocabulary is portable - the same building blocks could power additional template variants if you write them.
