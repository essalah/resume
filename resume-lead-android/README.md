# Lead Android Developer — targeted CV

Generic (non company-specific) version of the CV, tailored to **Lead / Principal Android
Developer** roles. ATS-friendly: one column, standard font, no icons, selectable text.

## What makes this version different from `resume-adjoe/`

`resume-adjoe` is pitched at a **Senior Android Developer** (hands-on IC, craft depth).
This version is pitched at a **Lead** (people + delivery ownership):

- **Header + Profile** lead with the title and state team size (`5--15 engineers`) so the
  recruiter's screen for "has they led a team?" is answered in the first 4 lines.
- **Skills** opens with a `Leadership` block (hiring, mentoring, code review culture,
  roadmap/sprint planning, stakeholder comms) before the technical blocks.
- **Experience** bullets are reordered and reworded to verb-first ownership language
  (`Lead`, `Set and enforced`, `Owned end to end`, `Hired and grew`) instead of
  `Designed and implemented`. Recruiters scan for ownership verbs.
- A dedicated **Leadership & Mentoring** section consolidates the leadership evidence so it
  is not diluted across 6 job entries.
- **Selected Mobile Projects** trimmed to the 3 most recent, keeping the explicit
  `Stack:` lines (good ATS keyword density per line).

## Files

```
resume-lead-android/
├── Elhachmi_Salah-en.tex
├── sections/
│   ├── summary.tex        # Profile
│   ├── skills.tex         # Leadership first, then Android / delivery / architecture
│   ├── experience.tex     # 6 entries, MDsoft split into mid-level + junior
│   ├── leadership.tex     # Team leadership, hiring, mentoring, decisions, production
│   ├── projects.tex       # ProsperUs, tPay, DigiCash
│   ├── education.tex
│   └── languages.tex
├── fonts/                 # Latin Modern Roman (embedded)
└── Elhachmi_Salah-en.pdf               # 2 pages
```

## Compilation

- **Overleaf**: compiler **XeLaTeX**.
- **Local**: `tectonic Elhachmi_Salah-en.tex` or `xelatex Elhachmi_Salah-en.tex`.

## Adapting it to a specific JD

1. Rename the headline in `Elhachmi_Salah-en.tex` to the exact JD title.
2. Rewrite `sections/summary.tex` around the JD's three core asks.
3. Reorder `sections/skills.tex` so the JD's top 3 requirements are in the first block.
4. Add/remove entries in `sections/projects.tex` by relevance.
5. Check that the relocation line matches the job location.
