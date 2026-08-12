# Salah Elhachmi — CV LaTeX

CV ATS-friendly (Applicant Tracking Systems), une colonne, police standard, texte sélectionnable, 2 pages.

## Structure

```
resume/
├── main.tex              # Configuration du document, en-tête, inclusion des sections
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
xelatex main.tex
```

Avec Tectonic (aucune installation TeX requise) :

```sh
tectonic main.tex
```

Le PDF généré : `main.pdf`.

## Maintenance
- Chaque section vit dans son fichier `sections/*.tex` ; modifiez le contenu sans toucher à `main.tex`.
- En-tête et coordonnées (email, téléphone, LinkedIn) : `main.tex`, bloc `Header`.
- Le gabarit `\job{poste}{dates}{entreprise}{lieu}` dans `main.tex` crée un bloc d'expérience.
- Pour changer la police : déposez les fichiers OTF dans `fonts/` et adaptez `\setmainfont` dans `main.tex`.
