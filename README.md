# CV — Salah Elhachmi

Actual version of my cv as reference is at `./references/Salah-Elhachmi-Resume.pdf`
last AI agent chatgpt conversation is at `./references/Chatgpt_conversation.pdf`

## Nouveau CV LaTeX

Le nouveau CV (version LaTeX, ATS-friendly, 2 pages, en français) est dans `./resume/` :

```
resume/
├── main.tex
├── sections/
│   ├── summary.tex
│   ├── skills.tex
│   ├── experience.tex
│   ├── projects.tex
│   ├── education.tex
│   └── languages.tex
├── fonts/                # Latin Modern Roman (embarqué)
└── README.md             # Instructions de compilation (Overleaf / local)
```

Une version **anglaise** équivalente est dans `./resume-en/` (même structure).

## Compilation

- **Overleaf** : compilateur **XeLaTeX** (fichiers prêts à uploader, fonts incluses).
- **Local** : `xelatex main.tex` ou `tectonic main.tex` dans `resume/` (ou `resume-en/` pour la version anglaise).
