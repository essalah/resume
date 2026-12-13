# CV — Salah Elhachmi

Actual version of my cv as reference is at `./references/Salah-Elhachmi-Resume.pdf`
last AI agent chatgpt conversation is at `./references/Chatgpt_conversation.pdf`

## Nouveau CV LaTeX

Le nouveau CV (version LaTeX, ATS-friendly, 2 pages, en français) est dans `./resume/` :

```
resume/
├── Elhachmi_Salah-fr.tex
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

## Versions ciblées par poste

Chaque dossier est une version du CV adaptée à un rôle précis :

| Dossier                | Rôle ciblé                                   | Langue |
| ---------------------- | -------------------------------------------- | ------ |
| `resume/`              | Version de référence                         | FR     |
| `resume-en/`           | Version de référence                         | EN     |
| `resume-nedap/`        | Java / Kotlin Developer, Spring Boot, API     | EN     |
| `resume-adjoe/`        | Senior Android Developer, Kotlin              | EN     |
| `resume-lead-android/` | **Lead Android Developer** (leadership-first) | EN     |
| `resume-fullstack-freelance/` | Freelance Fullstack Developer (Java/Spring Boot + React, remote) | EN + FR |
| `resume-senior-android-engineer/` | Senior Android Applications Engineer (Kotlin, Compose, Koin/Ktor) | EN + FR |
| `resume-android-base/` | **Base for any Android job** (copy + tailor, see its README) | EN + FR |
| `resume-skiils-lead-android-java/` | Lead Android & Java Developer (skiils, retail checkout mission) | EN + FR |
| `resume-alseraj-core-banking/` | Software Engineer, Core Banking & Applications (Al-Seraj Islamic Bank) | EN + FR |
| `resume-fawri-fullstack/` | Full Stack Developer, PayNow payment platform (Fawri Co.) | EN + FR |

`resume-lead-android/` met en avant le leadership d'équipe (recrutement, mentorat,
ownership du cycle de release, pilotage de la prod) tout en conservant la profondeur
technique Android. Voir son `README.md` pour les détails.

## Compilation

- **Overleaf** : compilateur **XeLaTeX** (fichiers prêts à uploader, fonts incluses).
- **Local** : `tectonic Elhachmi_Salah-en.tex` / `tectonic Elhachmi_Salah-fr.tex` dans chaque dossier (`resume/` n'a que le FR, `resume-en/` et les anciennes versions ciblées n'ont que l'EN).
- **Nom des PDF** : tous les dossiers produisent `Elhachmi_Salah-en.pdf` et/ou `Elhachmi_Salah-fr.pdf`.
