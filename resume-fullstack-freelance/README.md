# Freelance Fullstack Developer — targeted CV (EN + FR)

Targeted at a **remote freelance Fullstack Developer** role (6 months, Tunisia-based):
React frontend + Java/Spring Boot backend, REST APIs & microservices, SQL, Git, CI/CD,
automated testing, architecture / design patterns / clean code, Scrum.

## Bilingual layout

Sources are written in **English** first; the French PDF is a translation of the same content.

```
resume-fullstack-freelance/
├── preamble.tex        # shared layout, fonts, \job and \contactline macros
├── Elhachmi_Salah-en.tex            # EN entry point  -> Elhachmi_Salah-en.pdf
├── Elhachmi_Salah-fr.tex         # FR entry point  -> Elhachmi_Salah-fr.pdf  (both 1 page)
├── sections/           # EN content (source of truth)
├── sections-fr/        # FR translation (same file names, same structure)
└── fonts/              # Latin Modern Roman (embedded)
```

When editing: change `sections/*.tex` first, then mirror the change in `sections-fr/*.tex`.

## Compilation

- **Overleaf**: compiler **XeLaTeX**; set the main document to `Elhachmi_Salah-en.tex` or `Elhachmi_Salah-fr.tex`.
- **Local**: `tectonic Elhachmi_Salah-en.tex && tectonic Elhachmi_Salah-fr.tex` (or `xelatex`).

## ATS rules applied (freehire.me `internal/candidate/atscheck`)

Scored locally with freehire's own Go code on `pdftotext -q -nopgbrk` output: **EN 92/100**.

- Section headings on their own line, exactly `Profile`, `Skills`, `Experience`, `Education`.
- Role dates as `Mon YYYY -- Present` / `Mon YYYY -- Mon YYYY` (`MM/YYYY` end dates are not parsed).
- No `YYYY-YYYY` ranges inside bullets (they would be read as a new role).
- Every Experience role has 3-5 bullets, starting with listed verbs (Led, Built, Designed, Delivered...).
- Profile ≤ 70 words with ≥ 2 tech keywords; whole CV 150-1200 words.
- No separate Projects section (it would be counted as extra roles inside Experience).
- Remaining: `csharp` keyword (−2) and a 2nd quantified result with %/x/$ (−6).
- The FR PDF scores ~62 on freehire only because its parser knows English/Russian headings
  and English verbs; use the EN PDF for English-language ATS portals.

## JD alignment notes

- Header/Profile lead with *Senior Fullstack Developer · Java / Spring Boot · React / TypeScript*,
  state 7+ years of fullstack and freelance/remote availability.
- Skills ordered as the JD reads: frontend → backend → SQL → testing → CI/CD & Docker → architecture.
- Mobile/Android depth is kept but moved to "Additional" and to secondary bullets.
- Added after confirmation: Kubernetes, AWS, Azure, Python, AI-assisted development.
- Not claimed: Angular, Vue.js, Node.js, C#/.NET, Kanban, previous freelance work for international clients.
