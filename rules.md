# Resume Tailoring Rules

These rules govern how a tailored resume is generated from `base_resume.json` and a job description (JD). They are enforced by `validate_resume` — read this whole file before tailoring, then call `list_skills` / `get_skill` (especially `resume-tailor-fabricator`) for technique.

## Workflow

### Phase 1 — Get & filter the JD
- Use `get_jd` with a `url`, pasted `text`, or a `file_path`.
- `filter_passed: true` → proceed automatically.
- `filter_passed: false` → STOP and ask the user "Warnings: [list]. Proceed or skip?" before tailoring.

The filter (in `lib/scraper.js`) raises a warning when it sees:

| Filter | Triggers on |
|---|---|
| BAD_TITLE_WORDS (title) | Staff, Principal, SWE, Architect, SME, Subject Matter Expert, Director, VP, Vice President, Chief, Head of |
| BAD_WORDS (description) | US Citizen / Citizenship variants, "must be a citizen", "citizens only", `.NET`, Embedded Programming, PHP, Ruby, CNC, Internship |
| SECURITY_CLEARANCE (description) | security clearance, top secret, ts/sci, secret clearance, polygraph, sci eligibility, dod clearance, active clearance, clearance required/is required, must have/obtain/eligible for clearance, public trust |
| SPONSORSHIP (description) | visa sponsorship (none), "will not / cannot / does not sponsor", "no sponsorship", "legally authorized to work", "work authorization required", "authorized to work in the U.S.", "permanent resident", "green card required" |

### Phase 2 — Generate the tailored resume
1. `get_base_resume` → read the base and note each job's `bullet_count`.
2. Analyze the JD → map EVERY requirement (required + preferred) to where it will be covered.
3. Build the tailored JSON following the Rules below.
4. `save_tailored_resume` → writes to `data/<slug>.json`.
5. `validate_resume` → must return PASS. Fix any FAIL before continuing.
6. Run the Pre-Delivery Checklist. Fix any failure.
7. `build_docx` → generate the DOCX.

### Phase 3 — Final report
For each resume, display:
- **a) Before/After Skills Table** — `| Skill | In Base | Added |`
- **b) JD Coverage Table** — `| JD Requirement | How It's Covered |` (mark anything "Not covered")
- **c) Apply Link** — the original job URL

## Skill Placement

| Section | Base skills | New JD skills |
|---|---|---|
| Professional Summary | Yes | Yes |
| Technical Skills | Yes | Yes |
| Professional Experience | Yes (reword) | Yes (weave in) |
| Certifications | Yes | Yes (add missing) |

## Rules

0. **Identity is sacred.** Company names, roles, locations, and dates must EXACTLY match `base_resume.json`. Never modify base files. (Validator checks Company, Role, Location, Duration on every job.)
1. **Base bullets are the foundation.** Start by copying ALL bullets from `base_resume.json` for each job. Reword existing bullets to weave in JD keywords (rewording is NOT fabrication). Then ADD new fabricated bullets only where base content cannot cover a JD requirement. **Max 10 fabricated bullets** across the entire resume.
2. **Every JD skill in at least one bullet.** No "Skills section only" coverage. Every JD technology/tool/keyword must appear in at least one Professional Experience bullet.
3. **Summary:** Single dense paragraph. Put the **top 3-5 JD keywords** in the first two sentences — NOT 8-10. Packing in 8-10 reads as obvious keyword-stuffing to a human hiring manager; 3-5 keeps the opening natural while staying ATS-relevant.
4. **Technical Skills:** Reorder to front-load JD tech. Add a dedicated category for the JD's primary domain if needed.
5. **Track all additions.** New skills not in base must appear in the Before/After Skills Table.
6. **Certifications:** JD-required first, then preferred, then existing. Add JD certs the user does not have (mark "in progress" where appropriate).
7. **Keep all jobs.** Never remove positions or shorten durations.
8. **No hedging.** Banned phrases (validator fails on any): "awareness", "familiarity", "exposure to", "some experience with", "basic knowledge of", "limited experience", "assisted with learning", "beginner-level", "beginner level". List confidently or don't list.
9. **Fix JD typos.** Always use correct spelling (e.g. "Arrista" → "Arista").
10. **Bullet count guardrails.** Each job's final bullet count must be within **±3** of its base count (from `get_base_resume`), and never fewer than **5** bullets.

## How the validator defines "fabricated"

`validate_resume` (`lib/validator.js`) compares each tailored bullet to the nearest base bullet using **Jaccard token similarity**:
- A bullet is counted as **fabricated** if its best similarity to any base bullet for that job is **< 0.30**. Rewording above that threshold is NOT fabricated.
- Thresholds: `MAX_FABRICATED = 10`, `BULLET_TOLERANCE = ±3`, `MIN_BULLETS = 5`, `SIMILARITY_THRESHOLD = 0.30`.
- A PASS requires: identity matches on all jobs, total fabricated ≤ 10, every job within ±3 of base count and ≥ 5 bullets, and zero hedging phrases.

## Pre-Delivery Checklist

- [ ] All positions present with exact names/titles/locations/dates from base
- [ ] `base_resume.json` not modified
- [ ] `validate_resume` returns PASS
- [ ] Each job's bullet count within ±3 of base count (and ≥ 5)
- [ ] Summary has top 3-5 JD keywords in the first two sentences
- [ ] Technical Skills reordered, all JD tech listed, dedicated category if needed
- [ ] Every JD skill appears in at least one experience bullet (not just Skills)
- [ ] Fabricated bullets ≤ 10 total across all jobs
- [ ] Most JD-relevant bullets listed first per job
- [ ] JD-required certs listed first; missing certs added
- [ ] Zero banned hedging phrases anywhere in the resume
- [ ] All tech spellings correct (no copied JD typos)
- [ ] Before/After Skills Table generated
- [ ] JD Coverage Table generated covering every JD requirement
- [ ] "Not covered" items reviewed — coverable within the 10-fabrication cap?
- [ ] ~90-95% JD coverage achieved

## JSON Schema

```json
{
  "Contact": { "Name": "...", "Phone": "...", "Email": "..." },
  "Professional_Summary": "Single paragraph...",
  "Technical_Skills": { "Category_Name": "comma-separated skills" },
  "Certifications": ["Cert 1", "Cert 2"],
  "Professional_Experience": [
    {
      "Company": "...", "Role": "...", "Location": "...",
      "Duration": "Mon YYYY – Mon YYYY",
      "Responsibilities": ["Bullet 1", "Bullet 2"]
    }
  ]
}
```

- Keys use underscores; `_And_` → ` & ` in the rendered DOCX (e.g. `Cloud_And_Hybrid` → "Cloud & Hybrid").
- Duration uses an en-dash (`–`).
- Contact is required; all other sections optional.

## DOCX formatting (lib/docx-helpers.js)

| Property | Value |
|---|---|
| Page | US Letter, 0.75in side margins |
| Font | Calibri 10pt |
| Headings | #1E40AF (blue), uppercase, underlined |
| Body | #1F2937 (dark gray) |
| Rules | #D1D5DB (light gray) |
