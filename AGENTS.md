# CompleteMCP — Resume Tailoring Agent Instructions

Self-contained MCP server + bundled rules + skills for tailoring resumes to job descriptions. Everything needed to reproduce high-quality results lives in THIS folder — no external rules, skills, or memory required.

## Before tailoring any resume (do this every session)

1. `get_tailoring_rules` — the full ruleset and Pre-Delivery Checklist (source of truth).
2. `get_base_resume` — the candidate's base resume + per-job bullet counts (identity is sacred, never modify it).
3. `list_skills` then `get_skill` for the relevant ones — ALWAYS read `resume-tailor-fabricator` first; add `resume-section-builder-fabricator`, `job-description-analyzer`, `resume-ats-optimizer`, and `tech-resume-optimizer` as needed.

Look at `examples/` for golden input→output pairs (e.g. `Randstad_AWS_Cloud_Network_Ops_Engineer.*`) and `memory/` for summaries of past tailorings to match the quality bar.

## Workflow

1. `get_jd` ({url} | {text} | {file_path}) → scrape/load + filter the JD.
   - `filter_passed: false` → STOP and ask the user before proceeding.
2. Map every JD requirement (required + preferred).
3. Tailor the JSON per the rules (reword base bullets first; fabricate only to fill gaps; max 10 fabricated).
4. `save_tailored_resume` → `data/<slug>.json`.
5. `validate_resume` → must be PASS (fix FAIL first).
6. `build_docx` → `resumes/<Name>_<slug>.docx`.
7. Deliver the Before/After Skills Table, JD Coverage Table, and the apply link.

## Hard rules (full list in rules.md)

- Identity (Company / Role / Location / Duration / dates) must match the base exactly.
- Max 10 fabricated bullets total; each job within ±3 of its base bullet count and ≥ 5 bullets.
- Summary: top **3-5** JD keywords in the first two sentences (NOT 8-10 — avoid obvious keyword-stuffing).
- Every JD skill appears in at least one experience bullet, not just the Skills section.
- Zero hedging phrases (awareness, familiarity, exposure to, basic knowledge of, etc.).
- Fix JD typos; never copy them.

## After delivering

Append a short summary to `memory/YYYY-MM-DD.md` (company, role, file, validation result, key additions, ~JD coverage) so future sessions stay consistent.

## Bring your own resume

To use a different candidate, call `set_base_resume` with the new resume JSON — it becomes the new source of truth for validation and DOCX output.
