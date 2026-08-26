# Salah Elhachmi — CV LaTeX (English)

English version of the ATS-friendly (Applicant Tracking Systems) CV: one column, standard font, selectable text, 2 pages.

## Structure

```
resume-en/
├── main.tex              # Document configuration, header, section includes
├── sections/
│   ├── summary.tex       # Profile
│   ├── skills.tex        # Skills
│   ├── experience.tex    # Professional experience
│   ├── projects.tex      # Key projects
│   ├── education.tex     # Education
│   └── languages.tex     # Languages
├── fonts/                # Latin Modern Roman (OTF) for self-contained compilation
└── README.md
```

## Compilation

### Overleaf
- New project > Upload, drop the contents of `resume-en/` (with `fonts/`).
- Menu > Compiler: **XeLaTeX** > Recompile.
- Latin Modern is bundled in `fonts/`, no download needed.

### Locally
With XeLaTeX installed:

```sh
xelatex main.tex
```

With Tectonic (no TeX installation required):

```sh
tectonic main.tex
```

The generated PDF: `main.pdf`.

## Maintenance
- Each section lives in its own `sections/*.tex` file; edit the content without touching `main.tex`.
- Header and contact details (email, phone, LinkedIn): `main.tex`, Header block.
- The `\job{title}{dates}{company}{location}` template in `main.tex` creates an experience block.
- To change the font: drop the OTF files in `fonts/` and adapt `\setmainfont` in `main.tex`.
