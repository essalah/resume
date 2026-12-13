# Software Engineer – Core Banking & Applications — targeted CV (EN + FR)

Targeted at **Al-Seraj Islamic Bank (SIB)**, Benghazi, Libya — IT department, reports to the
Core Banking & Applications Section Head (libyanjobs.ly posting 533110, Dec 2026).
Apply via the Google Form in the posting: https://forms.gle/h3ReqKRyUnotQ1tr8

JD in short: full-stack / backend work on the Core Banking System (CBS), internal systems and web apps;
integrations, APIs and middleware between CBS and other banking platforms; relational databases
(SQL queries, procedures, performance tuning); documentation, testing / UAT, production support,
incident resolution and root cause analysis; IT governance, security and Central Bank of Libya rules.
Stack: one of Laravel (PHP), Node.js, Java, Go, C# (.NET); Oracle / SQL Server / PostgreSQL;
REST / SOAP; HTML, CSS, JavaScript; Git, CI/CD. Arabic + English. 2–4 years asked (Junior to Senior).

```
resume-alseraj-core-banking/
├── preamble.tex      # shared layout
├── Elhachmi_Salah-en.tex          # EN -> Elhachmi_Salah-en.pdf    (1 page) — send this one (English/Arabic posting)
├── Elhachmi_Salah-fr.tex       # FR -> Elhachmi_Salah-fr.pdf (1 page)
├── sections/         # EN (source of truth)
├── sections-fr/      # FR translation
└── fonts/
```

Build: `tectonic Elhachmi_Salah-en.tex && tectonic Elhachmi_Salah-fr.tex`.

## Positioning choices

- Header: "Senior Software Engineer | Banking & Fintech Applications | Java / Spring Boot | SQL".
  "Core Banking" is not claimed as past experience; banking-grade work is shown through financing,
  payments and secure transactions.
- Tamwheel shown as a **Sharia-compliant** financing platform (confirmed), the strongest link to an Islamic bank.
- SQL brought forward as its own focus: data model, queries, **stored procedures, query tuning
  (indexes, execution plans)** on PostgreSQL (confirmed).
- JD vocabulary mirrored: requirements analysis → technical design, integrations, production support,
  incident resolution, root cause analysis, technical documentation, security.
- Location: "Tunis, Tunisia · Remote, occasional travel to Benghazi" (the role is on-site in Benghazi).
- Arabic listed first under Languages (the JD asks for Arabic + English).
- Mobile/Android kept only as secondary detail.

## Not claimed (confirmed not used)

Oracle, SQL Server, SOAP, Node.js, C# / .NET, Laravel / PHP, and UAT with business users.
Address on the call: PostgreSQL → Oracle / SQL Server is a short ramp-up; REST integrations → SOAP;
acceptance criteria written as Product Owner as the closest thing to UAT.

## ATS (freehire rules, manual check on `pdftotext` output)

Headings exact, `Mon YYYY – Mon YYYY` dates, 3–5 bullets per role starting with action verbs,
Profile 60 words, 688 words total, all JD keywords found (Java, Go, SQL, PostgreSQL, REST, HTML, CSS,
JavaScript, Git, CI/CD, stored procedures, performance tuning, root cause, documentation...).
Only one `N%` metric (97.8% crash-free), so the "≥2 quantified results" check is still missed:
a real figure from the SQL tuning (e.g. query time cut by N%) would close it.
