# AI Design System v1.1.0 | Quick start
A portable instruction set, not an image generation model or automatic publishing integration. The guide is based on previously established brand design preferences; actual approved images and official logos must be added by you.

## Codex
Extract into a dedicated design project. Open that folder in Codex. AGENTS.md points to the master guide; an optional project skill is included under .agents/skills/brand-image-design/. Place approved images and logos in approved-references/. Provide the current product photo/title in a task. Actual image generation requires an available image tool; exact text/product compositions may use appropriate local tools. No API keys or plugins installed by this ZIP.

## Gemini
Create a custom Gem in Gemini web app (Gems > New Gem). Paste GEMINI_INSTRUCTIONS.md into Instructions. Upload MASTER_DESIGN_SYSTEM.md and selected reference/logo files separately under Knowledge (do not rely on ZIP upload). Save. Provide product photo and title in each new task. If persistent Knowledge is unavailable, attach guide and references in the chat. Image capabilities depend on the selected environment.

## ChatGPT / Claude / other
Use MASTER_DESIGN_SYSTEM.md as persistent project instructions or a project knowledge file with a short instruction to follow it. Add approved references and actual product photo. Use the same brief format. Tool access varies by platform.

## Daily prompt (minimal)
Title: [product title]
[attach actual product image]

## Optional overrides
Brand: Import Park / SAS Smart Lock Bangladesh / Blade Smart
Purpose: Facebook Ad / Website / Lifestyle / Print
Size: [ratio or exact dimensions]
Offer / exact copy: [only if relevant]
Reference: [attached approved design]
Variants: [number]
Output: [PNG/JPG/SVG/PDF/etc.]

## Test before regular use
Run one identical product brief in each AI using the same approved images and guide. Compare product fidelity, brand identity, typography, Bengali spelling, claims, ratio and overall layout. If inconsistencies remain, add approved references or refine guide; use fixed compositing templates where reproducibility is essential. This v1.1.0 has not been tested in your Codex/Gemini environments.

## All-brand website default (v1.1.0)
An explicit website image request uses white subtle texture, short product title, verified icon-led feature points and authentic supplied logo placed to fit. See the master and `templates/WEBSITE_PRODUCT_IMAGE.md`. Suggested 1:1, 1600 px; explicit requests override defaults. Facebook defaults remain unchanged.

## Version maintenance
`VERSION` and `CHANGELOG.md` describe the design system. Use the current main revision (`git pull --ff-only` in a clean clone) and re-upload current knowledge files to Gemini when updated. Claude Code uses `CLAUDE.md`; ChatGPT may use `CHATGPT_INSTRUCTIONS.md` alongside the master. For permanent changes, update the master, affected adapters, templates, checklist and changelog; commit only approved rules. Keep customer data, secrets and non-public brand assets outside public repositories. No automatic sync or external publishing is configured.
