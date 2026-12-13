# Salah Elhachmi — CV LaTeX (English)

English version of the ATS-friendly (Applicant Tracking Systems) CV: one column, standard font, selectable text, 2 pages.

## Structure

```
resume-en/
├── Elhachmi_Salah-en.tex              # Document configuration, header, section includes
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
xelatex Elhachmi_Salah-en.tex
```

With Tectonic (no TeX installation required):

```sh
tectonic Elhachmi_Salah-en.tex
```

The generated PDF: `Elhachmi_Salah-en.pdf`.

## Maintenance
- Each section lives in its own `sections/*.tex` file; edit the content without touching `Elhachmi_Salah-en.tex`.
- Header and contact details (email, phone, LinkedIn): `Elhachmi_Salah-en.tex`, Header block.
- The `\job{title}{dates}{company}{location}` template in `Elhachmi_Salah-en.tex` creates an experience block.
- To change the font: drop the OTF files in `fonts/` and adapt `\setmainfont` in `Elhachmi_Salah-en.tex`.
