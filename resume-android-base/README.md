# Android base CV (EN + FR) — copy this for every Android job

Generic senior Android version. Replaces the outdated `resume-adjoe/` and `resume-lead-android/`
(old dates, "13+ years", MM/YYYY dates and "Professional Experience" heading that fail ATS parsing).
Content = `resume-senior-android-engineer/` with a neutral headline and summary (Hilt/Retrofit first).

## Per-job tailoring (5 minutes)

1. `cp -r resume-android-base resume-<company>`
2. Headline in `Elhachmi_Salah-en.tex` / `Elhachmi_Salah-fr.tex`: paste the posting's exact job title.
3. `sections/summary.tex`: rewrite around the job's top 3 asks; keep it under 70 words.
4. `sections/skills.tex`: make sure the job's keywords appear, only ones you've really used.
5. Lead/Staff roles: move the leadership bullets (team of 5, hiring, Tech Lead, PO) first.
6. Add "Open to relocation" / "Remote" to the contact line if the job needs it.
7. Mirror every change in `sections-fr/`, then `tectonic Elhachmi_Salah-en.tex && tectonic Elhachmi_Salah-fr.tex`.

## ATS rules to keep (freehire)

Headings exactly `Profile` / `Skills` / `Experience` / `Education`; dates `Mon YYYY -- Present`;
3-5 bullets per role starting with verbs (Led, Built, Designed, Delivered...); no `YYYY-YYYY` inside
bullets; no extra section between Experience and Education; one page.

Not claimed (not used yet): A/B testing, React Native, C#/.NET.
