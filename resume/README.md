# Salah Elhachmi — CV LaTeX

CV ATS-friendly (Applicant Tracking Systems), une colonne, police standard, texte sélectionnable, 2 pages.

## Structure

```
resume/
├── Elhachmi_Salah-fr.tex              # Configuration du document, en-tête, inclusion des sections
├── sections/
│   ├── summary.tex       # Profil
│   ├── skills.tex        # Compétences
│   ├── experience.tex    # Expérience professionnelle
│   ├── projects.tex      # Projets clés
│   ├── education.tex     # Éducation
│   └── languages.tex     # Langues
├── fonts/                # Latin Modern Roman (OTF) pour compilation auto-contenue
└── README.md
```

## Compilation

### Overleaf
- Nouveau projet > Upload, déposez le contenu de `resume/` (avec `fonts/`).
- Menu > Compilateur : **XeLaTeX** > Recompile.
- La police Latin Modern est embarquée dans `fonts/`, aucun téléchargement nécessaire.

### En local
Avec XeLaTeX installé :

```sh
xelatex Elhachmi_Salah-fr.tex
```

Avec Tectonic (aucune installation TeX requise) :

```sh
tectonic Elhachmi_Salah-fr.tex
```

Le PDF généré : `Elhachmi_Salah-fr.pdf`.

## Maintenance
- Chaque section vit dans son fichier `sections/*.tex` ; modifiez le contenu sans toucher à `Elhachmi_Salah-fr.tex`.
- En-tête et coordonnées (email, téléphone, LinkedIn) : `Elhachmi_Salah-fr.tex`, bloc `Header`.
- Le gabarit `\job{poste}{dates}{entreprise}{lieu}` dans `Elhachmi_Salah-fr.tex` crée un bloc d'expérience.
- Pour changer la police : déposez les fichiers OTF dans `fonts/` et adaptez `\setmainfont` dans `Elhachmi_Salah-fr.tex`.
