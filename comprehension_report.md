# Stage 6: Comprehension Test Report

* **Target:** `docs/designs/pr_review.md` (`FeatureRange: 1..162`, `DetailedRange: 163..197`)
* **Reviewer:** `egm-comprehension`

---

**What this proposes**
This document proposes adding a new 9th skill, `egm-pr-review`, to the Elephant-Goldfish Model (EGM) for single-pass adversarial code-diff auditing. It ingests read-only diffs from `.diff`/`.patch` files, `gh pr diff`, or `git diff` (with stacked-PR base-branch confirmation), filters out noise and `README.md`/`EGM.md` hunks, and dispatches five parallel, blinded Goldfish code-auditing personas (`zoom_out_code`, `codebase_details_code`, `design_critic_code`, `security`, `correctness`) using a new `diff-review-standard.md` rubric. The Elephant then cross-checks Goldfish findings against live code—preferring LSP tools with an `rg`/file-read fallback—and against `README.md`/`EGM.md` contracts, adjudicating each finding as `PROPOSE FIX` or `CONTEST` in a local report (`./pr_review_report.md`) without mutating the repository or posting to GitHub.

**How the existing system works, per this document**
Currently, EGM has 8 skills packaged and installed across harnesses via `scripts/pack_plugin.py`, `adapters/opencode/install.py`, and `.claude-plugin/plugin.json`. Existing review skills (`egm-review` and `egm-review-loop`) audit Markdown design documents against `resources/document_standards/` using personas such as `zoom_out`, `codebase_details`, and `design_critic`, which misfire when applied to code diffs. Meanwhile, `egm-lite` (Section 4/5) provides a lightweight, single-reviewer diff mode with a 5-point rubric and `[X] [PY]` priority indexing that outputs results in chat rather than a local report file, lacks LSP enrichment, and does not separate contract verification from code review.

---

### Findings

1. **Severity**: Major
2. **Affected Scope**: Overview, Goals, CUJ 1–3, Technical Plan (Lines 11, 25, 50, 60–62, 68, 97, 115, 118) — `Elephant-Goldfish Model (EGM)`, `Elephant`, `Goldfish`, and `Peanuts`
3. **Discrepancy Description & Rationale**: These four core project-specific terms are used throughout the document without being defined inline or linked to project documentation. While a fresh reader can partially infer from context that `Goldfish` are subagents, `Elephant` is the orchestrator/adjudicator, and `Peanuts` relates to `README.md`/`EGM.md` contract files (with headings `## Interface`, `## Invariants`, `## Side Effects` mentioned on line 115), the document never explains what the Elephant-Goldfish Model is, why Goldfish must be "blinded to Peanuts," or what Peanuts contracts represent in EGM.

4. **Severity**: Major
5. **Affected Scope**: The Problem, Technical Plan §4 (Lines 18, 116, 171) — `egm-lite` Section 5 `[X] [PY]` taxonomy and checklist/loop state machine
6. **Discrepancy Description & Rationale**: The design states that `egm-pr-review` reuses "`egm-lite` Section 5's continuous `[X] [PY]` (`P0`–`P3`) taxonomy without its checklist/loop state machine" (line 116). Neither `egm-lite` nor the `[X] [PY]` notation is defined or linked in this document. A naive reader can infer `PY` is priority (`P0`–`P3`), but `[X]` (e.g., whether it is a sequential index, status icon, or lens tag) and the referenced checklist/loop state machine are completely unexplained.

7. **Severity**: Major
8. **Affected Scope**: Technical Plan §3, Detailed Implementation Plan §1 (Lines 110, 170) — `egm-synthesizer`
9. **Discrepancy Description & Rationale**: Both sections state that the 5 Goldfish reviewers run in parallel "via `egm-synthesizer` or direct `invoke_subagent` / `Agent` / `spawn_agent` dispatch when nesting is unsupported." `egm-synthesizer` is a project-specific component that is neither defined inline nor linked anywhere in the document, leaving a new reader unable to understand what `egm-synthesizer` does, how it dispatches or aggregates subagents, or when nesting is considered unsupported.

10. **Severity**: Nit
11. **Affected Scope**: The Problem (Line 17) — `egm-review`, `egm-review-loop`, and `"weeds"`
12. **Discrepancy Description & Rationale**: `egm-review` and `egm-review-loop` are referenced without brief inline descriptions or links, and the term `"weeds"` ("flag valid implementation code as 'weeds'") is project-specific jargon from those personas that is left undefined.

13. **Severity**: Nit
14. **Affected Scope**: Technical Plan §3–4, Detailed Implementation Plan §2 (Lines 62, 110, 118, 178) — `"materiality classification"`, `"falsification condition"`, and `"[⚠️ CONTRACT GAP]"`
15. **Discrepancy Description & Rationale**: Line 110 requires every Goldfish finding to include a "materiality classification, and falsification condition," and line 178 references materiality thresholds in `resources/document_standards/diff-review-standard.md` (a file that does not yet exist). Because these terms are not briefly defined inline, it is unclear what values or format "materiality classification" and "falsification condition" take. Similarly, `[⚠️ CONTRACT GAP]` (lines 62, 118) is introduced without clarifying whether it is purely an informational tag on a `PROPOSE FIX` item or implies any follow-up action on the `README.md`/`EGM.md` file.

16. **Severity**: Nit
17. **Affected Scope**: Detailed Implementation Plan §1 (Line 173) — `"the repo's skill icon palette convention"`
18. **Discrepancy Description & Rationale**: Line 173 specifies adding a 24x24 two-color SVG icon "matching the repo's skill icon palette convention," without linking to where that palette convention is documented or stating the expected colors.
