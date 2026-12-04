# Creative Web Design Repertoire

A model-agnostic creative lookbook and art-direction repertoire for **Claude** and **Gemini**.

Instead of a rigid design system with locked-in colors and fonts, this repository gives AI collaborators **shared visual vocabulary, compositional judgment, taste guardrails, clickable reference anchors, and signature CSS craft primitives**—so you can brainstorm, remix, and build distinctive web experiences without falling back on generic SaaS templates.

---

## Repository Structure

```text
creative-repertoire/
├── README.md                    # Overview & AI workflow guide
├── CREATIVE_REPERTOIRE.md       # Complete 14-style art-direction lookbook + CSS snippets
├── _CRAFT_BASELINE.md           # Universal typography, spacing, motion & taste guardrails
├── index.html                   # Live zero-dependency visual previewer (ready for GitHub Pages)
├── docs/
│   └── original-reference-guide.md  # Full original archive & cutout reference document
└── references/
    └── README.md                # Guide for pairing your exported Slides PDF or screenshots
```

---

## How to Use With AI

### Claude (Projects or Claude Code)
* **Claude Projects:** Upload `CREATIVE_REPERTOIRE.md` and `_CRAFT_BASELINE.md` to Project Knowledge. When starting a page, ask: *"Give me 3 creative directions for this landing page drawing from the repertoire."*
* **Claude Code:** Clone this repo locally and reference it in prompts (e.g., *"Use `CREATIVE_REPERTOIRE.md` — blend Swiss Grid structure with Notched Cutouts for the imagery, following `_CRAFT_BASELINE.md`"*).

### Gemini (Gems or Web Chat)
* **Gems:** Upload `CREATIVE_REPERTOIRE.md` and `_CRAFT_BASELINE.md` to a Gem's knowledge base.
* **Web Chat:** Paste the **Raw GitHub URL** (`https://raw.githubusercontent.com/<your-username>/creative-repertoire/main/CREATIVE_REPERTOIRE.md`) or import the repo via **+ → More uploads → Import code**.

### Adding Visual Calibration (Recommended)
Text nails the mechanics and guardrails, while 1–2 screenshots calibrate proportions and visual weight.
* **Option A (On-Demand):** Keep screenshots in `references/` and drag just the 1–2 relevant images into chat once you pick a direction.
* **Option B (Lookbook PDF):** Export your Google Slides lookbook as `references/creative-repertoire-lookbook.pdf` and upload it alongside `CREATIVE_REPERTOIRE.md` in a Claude Project or Gemini Gem.
