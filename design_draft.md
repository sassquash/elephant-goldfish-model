# PR Review Reporting Tiers, Precision Gating, and Checklist Expansion

*   **Author:** SaasSquash
*   **Status:** Draft
*   **Date:** 2026-12-03

--------------------------------------------------------------------------------

## Overview

This change updates the `egm-pr-review` skill, its shared diff-review standard (`resources/document_standards/diff-review-standard.md`), and its code-auditing Goldfish personas (`agents/codebase_details_code.md` and `agents/correctness.md`) to surface all four severity tiers (`Blocker`, `Major`, `Minor`, `Nit`), reduce low-value "missing tests" noise, add targeted defect checklists, and validate Stage 4 LSP + `CONTEST` pruning on a matched workspace checkout.

## The Problem

Three gaps limit the usefulness and signal-to-noise ratio of `egm-pr-review` today:

1. **Tier mismatch between Stage 4 and the Goldfish standard:** `skills/egm-pr-review/SKILL.md` (Stage 4.3) defines four priority levels (`P0` blocker, `P1` defect, `P2` polish, `P3` nit), yet `resources/document_standards/diff-review-standard.md` restricts Goldfish reviewers to `Blocker` and `Major` only and suppresses formatting, naming, and stylistic findings. As a result, `Minor` (`P2`) and `Nit` (`P3`) issues—including naming, formatting, and style feedback—never reach the report.
2. **Blanket "missing tests" noise and blind spots in checklists:** `agents/codebase_details_code.md` flags missing unit or integration coverage across all newly introduced branches without gating on risk, producing repetitive P2 noise on low-risk changes. Meanwhile, `agents/correctness.md` and `agents/codebase_details_code.md` lack lightweight checks for recurring bug classes: input normalization and within-input deduplication, database schema nullability and defaults, frontend/DOM lifecycle cleanup and locale helpers, and cross-platform shell/CLI flags.
3. **Unverified Stage 4 LSP and `CONTEST` pruning:** Prior runs on mismatched checkouts skip Stage 4 LSP enrichment and live-code `CONTEST` pruning, leaving LSP symbol resolution, sibling-pattern visibility, and false-positive filtering unmeasured in practice.

## Goals

*   Align `resources/document_standards/diff-review-standard.md` and `skills/egm-pr-review/SKILL.md` so `Blocker`, `Major`, `Minor`, and `Nit` findings (including formatting, naming, and styling) are reported consistently.
*   Gate missing-test findings in `agents/codebase_details_code.md` to `Blocker` and `Major` risk paths to cut low-value P2 noise.
*   Add concise checklist items to `agents/correctness.md` and `agents/codebase_details_code.md` covering input normalization/deduplication, DB schema nullability/defaults, frontend/DOM cleanup and i18n/locale helpers, and cross-platform shell/CLI flags.
*   Benchmark `egm-pr-review` against a matched repository checkout so Stage 4 LSP enrichment, `CONTEST` pruning, and sibling-pattern inspection run end to end.

## Non-Goals

*   Changing the single-pass, read-only, local-report architecture of `egm-pr-review` (no GitHub posting, no working-tree mutation, no multi-round loops).
*   Adding new Goldfish personas beyond the existing five code-auditing lenses.
*   Rewriting the Peanuts (`README.md` / `EGM.md`) blinding or `CONTEST` burden-of-proof rules.
*   Modifying `skills/egm-pr-review/SKILL.md` to alter checkout-matching behavior (matched checkouts and `egm-bootstrap` are part of the benchmark/verification setup, not a skill change).

## Resolved Decisions

*   **Nit/Minor lens scope and LGTM contract:** All five Goldfish lenses may emit `Blocker`, `Major`, `Minor`, and `Nit` findings. `Minor` and `Nit` findings do not prevent `[✅ LGTM]` and are separated from `Blocker`/`Major` defects in the output.
*   **Stack-agnostic checklist wording:** New checklist items in `agents/correctness.md` and `agents/codebase_details_code.md` use stack-agnostic principles (e.g., schema defaults/nullability, lifecycle/resource cleanup, locale-aware helpers, cross-platform CLI flags, input normalization/deduplication) with framework tokens as examples.
*   **Matched-checkout benchmark scope:** Benchmarking uses a matched checkout with `egm-bootstrap` run beforehand so Stage 4 LSP, `CONTEST` pruning, and Peanuts contracts are active during evaluation.
*   **Risk-path boundary for missing tests:** `agents/codebase_details_code.md` flags missing tests only when the touched module already has a test suite or the diff modifies existing tested behavior without updating tests; missing-test findings are suppressed when the touched module/repo has no test harness.

## Critical User Journeys (CUJs)

### CUJ 1: Reviewing a Diff with Material Defects and Stylistic Nits

*   **Given:** A matched workspace checkout with `egm-bootstrap` Peanuts contracts and an active LSP server.
*   **When:** The user runs `egm-pr-review`.
*   **Then:** All five Goldfish lenses report `Blocker`, `Major`, `Minor`, and `Nit` findings. Stage 4 cross-checks symbol-referencing findings across `Blocker`, `Major`, `Minor`, and `Nit` up to the 15-symbol LSP cap (prioritized `Blocker` → `Major` → `Minor` → `Nit`) and Peanuts contracts, deduplicates `Minor`/`Nit` items, and writes `pr_review_report.md` with material defects (`P0`/`P1`) separated from `Minor`/`Nit` (`P2`/`P3`) polish items.

### CUJ 2: Reviewing a Clean Diff with Only Nits

*   **Given:** A diff containing zero `Blocker` or `Major` defects, but two naming/formatting `Nit` items and an untouched module without a test suite.
*   **When:** The user runs `egm-pr-review`.
*   **Then:** `agents/codebase_details_code.md` suppresses any blanket "missing tests" finding, Goldfish lenses emit `[✅ LGTM]` for the material gate alongside the separated `Minor`/`Nit` items, and the report reflects zero `Blocker`/`Major` fixes.

## Technical Plan (Architecture)

### Target Scope & File Boundary

*   **Create:** None.
*   **Modify:**
    *   `resources/document_standards/diff-review-standard.md`
    *   `skills/egm-pr-review/SKILL.md`
    *   `agents/codebase_details_code.md`
    *   `agents/correctness.md`
    *   `agents/design_critic_code.md` (`# Output Format` line 35 sync)
    *   `agents/security.md` (`# Output Format` line 35 sync)
    *   `agents/zoom_out_code.md` (`# Output Format` line 35 sync)
*   **Delete:** None.
*   **Untracked Verification Output (not committed):** `./pr_review_report.md` generated during the matched-checkout benchmark.

No new personas, scripts, or packaging entries are required.

```text
Stage 3 (5 Goldfish Lenses)
  ├─ Material findings: [Blocker | Major] ──► Stage 4 LSP + Peanuts cross-check (15-symbol cap, priority 1)
  │                                             ├─► ## PROPOSE FIX (P0 / P1)
  │                                             └─► ## CONTEST
  └─ Non-blocking findings: [Minor | Nit] ──► Deduplicate by (file, line_range); LSP cross-check (remaining cap)
                                                ├─► ## Minor & Nit (P2 / P3)
                                                └─► ## CONTEST
```

### 1. Severity Tiers and LGTM Separation (`resources/document_standards/diff-review-standard.md` & `skills/egm-pr-review/SKILL.md`)

*   **Standard tier expansion (`resources/document_standards/diff-review-standard.md` Section 2):** Rename/update `Materiality Bar` to `Severity Tiers` and replace the `Blocker`/`Major`-only rule with four tiers mapped to Stage 4 priorities:
    *   `Blocker` (`P0`): correctness, security, data-loss, or breaking-contract defect.
    *   `Major` (`P1`): significant design, YAGNI, caller-mismatch, or gated test-coverage defect.
    *   `Minor` (`P2`): localized maintainability, clarity, or non-critical edge-case polish.
    *   `Nit` (`P3`): formatting, naming, and stylistic observations.
*   **Three-state Goldfish output contract (`resources/document_standards/diff-review-standard.md` Section 3):** Replace `Binary Output Contract` with `Output Contract` covering all three cases:
    1. *Zero findings:* Output strictly `[✅ LGTM]`.
    2. *`Minor`/`Nit` only (zero `Blocker`/`Major`):* Output `[✅ LGTM]` followed by a `### Minor / Nit` section.
    3. *One or more `Blocker`/`Major` findings:* Never output `LGTM`; output `### Material Findings` (`Blocker`/`Major`) and, if present, a separated `### Minor / Nit` section.
    *   Every finding keeps the 4-field schema (`Severity`, `Affected Scope`, `Finding`, `Falsification Condition`), allowing `N/A — stylistic observation` in `Falsification Condition` for pure formatting/naming `Nit` items.
*   **Stage 4 budget & report separation (`skills/egm-pr-review/SKILL.md`):**
    *   In Stage 4.1, run LSP enrichment across all symbol-referencing findings (`Blocker`, `Major`, `Minor`, and `Nit`) up to the 15-symbol cap, prioritizing `Blocker` → `Major` → `Minor` → `Nit`.
    *   In Stage 4.3–4.4, allow `CONTEST` across `P0`–`P3` (routing un-refuted `P2`/`P3` `correctness` findings to `## Minor & Nit` with `[⚠️ CONTRACT GAP]` when applicable), keep continuous `[X] [PY]` sequential numbering across all findings, and split `PROPOSE FIX` output into `## PROPOSE FIX` (`P0`/`P1` material defects) and `## Minor & Nit` (`P2`/`P3` polish and stylistic observations). Keep `SKILL.md` lines 22 and 71 chat output unchanged as `> **BLUF:** [🛠️ X FIX | 🛡️ Y CONTEST]`, where `X` counts `P0`/`P1` material fixes, and show `P2`/`P3` counts inside `pr_review_report.md` (`## Minor & Nit`).

### 2. Gating Missing-Test Findings (`agents/codebase_details_code.md` & `skills/egm-pr-review/SKILL.md`)

*   **Stage 2 Test Harness Index (`skills/egm-pr-review/SKILL.md` Stage 2):** Alongside the changed-file index passed to Goldfish chunks, attach a lightweight `Test Harness Index` by scanning for sibling/descendant test files (`test_*`, `*_test.*`, `*.test.*`, `*.spec.*`) or matching `tests/` / `__tests__/` directories for each touched directory/module, formatted as `- <module_path>: present (<example_test_path>)` or `- <module_path>: absent`.
*   **Persona gating (`agents/codebase_details_code.md` item 3 `Test Coverage Gaps`):** Require reviewers to flag missing tests **only** when the `Test Harness Index` shows `present` for the touched module or when the diff modifies existing tested behavior (visible in diff test hunks) without updating tests. Suppress missing-test findings when the touched module/repo is marked `absent` and no test hunks appear in the diff. When raised, report as `Major` and name the specific untested branch or edge case.

### 3. Stack-Agnostic Defect Checklists (`agents/correctness.md` & `agents/codebase_details_code.md`)

Integrate the five checklist items directly into `# Instructions` using stack-agnostic wording with concrete framework examples:

*   **In `agents/correctness.md`:**
    *   Extend `2. Boundary & Null Conditions` with *Locale & i18n formatting* (dates, numbers, currency, and collation using explicit locale/timezone helpers rather than host-default formatting or brittle string concatenation).
    *   Extend `3. Error Propagation & Cleanup` with *Lifecycle & resource cleanup* (subscriptions, event listeners, timers, file handles, or object URLs/DOM effects such as `useEffect` cleanup, `revokeObjectURL`, and `removeEventListener` torn down on unmount, cancellation, or error paths).
    *   Add `4. Input Normalization & Deduplication` (canonicalizing user/batch inputs via trimming, casing, or Unicode/path normalization and deduplicating within-input collections before persistence or iteration).
*   **In `agents/codebase_details_code.md`:**
    *   Add `4. Schema Nullability & Defaults` (checking that new or altered persistent schema fields declare explicit nullability and safe defaults, such as `@default(...)`, SQL `DEFAULT`/`NOT NULL`, or migration backfills, consistent with live readers/writers).
    *   Add `5. Cross-Platform Shell & CLI Flags` (checking that invoked shell commands, flags, or path separators do not assume a single OS/toolchain, such as GNU-only `sed -i` / `grep -P` on BSD/macOS or POSIX-only paths on Windows).

*   **In all five code-auditing personas (`agents/codebase_details_code.md`, `agents/correctness.md`, `agents/design_critic_code.md`, `agents/security.md`, `agents/zoom_out_code.md` line 35 `# Output Format`):**
    *   Replace `Follow the binary contract and per-finding schema ... ([✅ LGTM] on zero findings; otherwise ...)` with a reference to the three-state `Output Contract` and per-finding schema in `resources/document_standards/diff-review-standard.md`.

### 4. Phasing & Checkpoints

*   **Phase 0 — Baseline Capture:** Run `egm-bootstrap` and `egm-pr-review` on the matched repository checkout *before* applying Phase 1–2 edits, saving the baseline `pr_review_report.md` metrics.
*   **Phase 1 — Standard & Skill Output Contract:** Update `resources/document_standards/diff-review-standard.md` and `skills/egm-pr-review/SKILL.md`.
    *   *Checkpoint:* Run `pytest tests/unit/test_frontmatter.py tests/unit/test_link_integrity.py tests/unit/test_skill_load_limits.py tests/unit/test_style_and_boundaries.py`.
*   **Phase 2 — Persona Gating, Checklists & Output Format Sync:** Update `agents/codebase_details_code.md`, `agents/correctness.md`, `agents/design_critic_code.md`, `agents/security.md`, and `agents/zoom_out_code.md`.
    *   *Checkpoint:* Run `pytest tests/unit/test_packaging.py tests/unit/test_opencode_adapter.py tests/unit/test_frontmatter.py tests/unit/test_style_and_boundaries.py`.
*   **Phase 3 — Matched-Checkout Post-Edit Benchmark:** Re-run `egm-pr-review` on the same matched repository checkout and diff range after Phases 1–2 and compare against Phase 0 baseline telemetry.

### 5. Test Plan & Benchmark Acceptance Criteria

*   **Repository Unit & Packaging Checks:**
    *   `pytest tests/unit/test_frontmatter.py tests/unit/test_link_integrity.py tests/unit/test_skill_load_limits.py tests/unit/test_style_and_boundaries.py tests/unit/test_packaging.py` pass with zero regressions after Phases 1 and 2.
*   **Behavioral Verification Cases (during Benchmark):**
    *   *Happy path (Material + Nits):* A matched-checkout diff with both a `Blocker`/`Major` defect and a naming/formatting `Nit` produces `[LSP: enabled]`, `P0`/`P1` findings separated from `P2`/`P3` items, and at least one live-code/sibling-pattern reference or `CONTEST` evaluation.
    *   *Clean path (Nits only):* A diff with zero `Blocker`/`Major` defects and only stylistic `Nit` items yields `[✅ LGTM]` from Goldfish lenses alongside separated `Minor`/`Nit` items.
    *   *Test-gating edge case:* A diff touching a module marked absent in `Test Harness Index` produces zero blanket `P2` missing-test findings.
    *   *Checklist coverage:* Seeded or real diff hunks with unnormalized/duplicate batch input, missing schema `@default(...)`/nullability, leaked `useEffect`/listener/object URL, or GNU-only shell flags are flagged under `correctness` or `codebase_details_code`.
