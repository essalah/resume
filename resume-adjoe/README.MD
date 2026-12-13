# Senior Android Developer (f/m/d) — adjoe, Hamburg

Targeted version of the CV for the adjoe Senior Android Developer role (adjoe Ads SDK team).

## Target role

- **Company**: adjoe (Hamburg, Germany)
- **Role**: Senior Android Developer (f/m/d), adjoe Ads SDK — Kotlin SDK shipped inside hundreds of publisher apps
- **Posted**: 2026-09-18
- **Link**: https://www.arbeitnow.com/jobs/companies/adjoe/senior-android-developer-hamburg-6679
- **Facts**: Visa sponsorship, relocation support to Hamburg, English-speaking workplace

## What the JD asks for, and how this CV answers it

| JD requirement | Where it is answered |
| --- | --- |
| Kotlin & Android internals, 8+ years Android | Profile, Languages, Android \& Mobile; all 5 roles are Android |
| Android lifecycles, multithreading | Kotlin Coroutines/Flow, real-time balance sync (ProsperUs) |
| SDK/library development | Device-wide reliability + resource optimization bullets; no library-authoring claim made |
| High-performance network design, API design | REST API Design, OkHttp, Retrofit; API contract ownership (Tamwheel) |
| Backward compatibility for external integrators | Third-party service integration + backward-compatible API changes (Tamwheel) |
| Resource-constrained optimization (battery, memory) | Resource Efficiency, Performance Optimization; optimization bullets at ConceptLab, DigiCash, ProsperUs |
| Observability at scale | Firebase Crashlytics, Production Incident Monitoring; Crashlytics triage bullet (Tamwheel) |
| CI/CD, Gradle, GitLab CI | Build \& Delivery; Android release lifecycle bullet (Tamwheel) |
| NDK/JNI (major plus) | JNI/NDK at ProsperUs, tPay, DigiCash |
| AdTech / IAB specifications | Not claimed — no evidence |

## Deliberate omissions

- **Backend and frontend** (Spring Boot, React, TypeScript, TailwindCSS) removed: the role is
  mobile-only, so those sections cost space without adding signal.
- **AWS** (S3, QuickSight, Athena) left out despite being in the JD keyword list.
- **Protobuf / gRPC / Wire** and **Sentry / Kibana** left out: not used.
- **AdTech / IAB** and **iOS** left out: no evidence.

## Structure

```
resume-adjoe/
├── Elhachmi_Salah-en.tex              # Document setup + header (title, contacts, relocation line)
├── sections/
│   ├── summary.tex       # Profile
│   ├── skills.tex        # Skills, ordered by JD priority
│   ├── experience.tex    # Professional Experience
│   ├── projects.tex      # Selected Mobile Projects (payment and mobile app work, with stacks)
│   ├── education.tex     # Education
│   └── languages.tex     # Languages
├── fonts/                # Latin Modern Roman (OTF) for self-contained builds
└── README.MD
```

## Compilation

### Overleaf
- New project > Upload, upload the contents of `resume-adjoe/` (with `fonts/`).
- Menu > Compiler: **XeLaTeX** > Recompile.

### Local
With XeLaTeX:

```sh
xelatex Elhachmi_Salah-en.tex
```

With Tectonic (no TeX installation required):

```sh
tectonic Elhachmi_Salah-en.tex
```

Tectonic is not packaged by most distributions. Install the static binary instead:

```sh
curl -sSL -o tectonic.tar.gz \
  "https://github.com/tectonic-typesetting/tectonic/releases/download/tectonic%400.17.0/tectonic-0.17.0-x86_64-unknown-linux-gnu.tar.gz"
tar -xzf tectonic.tar.gz
install -m 755 tectonic ~/.local/bin/
```

Output: `Elhachmi_Salah-en.pdf` (2 pages).

## Maintenance
- Each section lives in its own `sections/*.tex`; edit content without touching `Elhachmi_Salah-en.tex`.
- Header and contact details: the `Header` block in `Elhachmi_Salah-en.tex`.
- The `\job{role}{dates}{company}{location}` helper in `Elhachmi_Salah-en.tex` renders a job header.
- To create another targeted version: copy this directory to `resume-{company}/`, then retitle the
  header, rewrite the profile, reorder skills, and reframe the experience bullets.
