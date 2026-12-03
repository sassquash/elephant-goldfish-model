Status: resolved

# Goldfish Annotated Review Report (Round 2)

**Target:** `design_draft.md` (`lines 1-130`, `full file`)

## Prioritized Findings & AI Suggestions

### [Issue 1] [`implementation_readiness`] - Severity: Major
*   **Affected Scope:** [Lines 97-100](design_draft.md#L97-L100) (`### 2. Gating Missing-Test Findings`)
*   **Discrepancy Description:** Unspecified `Test Harness Index` detection heuristic and schema.
*   **Rationale:** Section 2 does not define what counts as a matching test file/directory or the exact format/labels (`present` vs. `absent`) that `agents/codebase_details_code.md` must parse.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Defining a concrete heuristic (sibling/descendant or repo-level `tests/`/`__tests__/` files matching `test_*`, `*_test.*`, `*.test.*`, `*.spec.*`) and an explicit markdown format (`- <module_path>: present (<example_test_path>) | absent`) removes guesswork between `SKILL.md` Stage 2 and `codebase_details_code.md`.
*   ***Proposed Edit:***
    *   Location: `design_draft.md` lines 97–100
    *   Change: Specify the exact `Test Harness Index` detection heuristic and `present`/`absent` entry format.

### [Issue 2] [`implementation_readiness`] - Severity: Major
*   **Affected Scope:** [Line 95](design_draft.md#L95) (`### 1. Severity Tiers and LGTM Separation`)
*   **Discrepancy Description:** Ambiguous chat `BLUF` / `P2`/`P3` reporting format in `SKILL.md`.
*   **Rationale:** Line 95 says `(and P2/P3 count is noted separately or in the report)`, leaving undecided whether chat output (`SKILL.md` lines 22 and 71) changes or stays strictly `> **BLUF:** [🛠️ X FIX | 🛡️ Y CONTEST]`.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Keeping chat output unchanged (`> **BLUF:** [🛠️ X FIX | 🛡️ Y CONTEST]` where `X` counts `P0`/`P1` material fixes, plus the report link) and reporting `P2`/`P3` counts inside `pr_review_report.md` (`## Minor & Nit`) preserves Execution Constraint 2 without ambiguity.
*   ***Proposed Edit:***
    *   Location: `design_draft.md` line 95
    *   Change: Specify that `P2`/`P3` counts appear only in `pr_review_report.md` (`## Minor & Nit`) and `SKILL.md` line 22/71 chat `BLUF` remains unchanged (`X` = `P0`/`P1` material fixes).

### [Issue 3] [`implementation_readiness`] - Severity: Major
*   **Affected Scope:** [Lines 88-92, 102-112, 118](design_draft.md#L88-L118) (`agents/codebase_details_code.md` & `agents/correctness.md` `# Output Format`)
*   **Discrepancy Description:** Omitted `# Output Format` updates in `agents/codebase_details_code.md` and `agents/correctness.md` (and sibling code personas).
*   **Rationale:** `agents/codebase_details_code.md` line 35 and `agents/correctness.md` line 35 still reference `the binary contract ... ([✅ LGTM] on zero findings; otherwise ...)`, contradicting the new three-state `Output Contract`.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Updating `# Output Format` in `agents/codebase_details_code.md` and `agents/correctness.md` (and noting the matching one-line update in `agents/design_critic_code.md`, `agents/security.md`, and `agents/zoom_out_code.md` if needed, or keeping all 5 in sync) prevents contradiction.
*   ***Proposed Edit:***
    *   Location: `design_draft.md` lines 61–65, 88–92, 102–112
    *   Change: Add explicit `# Output Format` update instructions for `agents/codebase_details_code.md` and `agents/correctness.md` (and the remaining three code-auditing personas `design_critic_code.md`, `security.md`, `zoom_out_code.md` so all 5 match `diff-review-standard.md` Section 3).

### [Issue 4] [`implementation_readiness`] - Severity: Nit
*   **Affected Scope:** [Lines 48, 76, 94](design_draft.md#L48-L94) (CUJ 1 vs. Stage 4.1)
*   **Discrepancy Description:** Contradiction on LSP budget for `Nit` findings between CUJ 1 and Stage 4.1.
*   **Rationale:** CUJ 1 line 48 says "without spending LSP budget on formatting/naming nits," while lines 76 and 94 include symbol-referencing `Minor` and `Nit` findings within the remaining 15-symbol LSP cap.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Aligning CUJ 1 line 48 with the user's decision ("do not skip lsp for Minor/Nit") removes the contradiction.
*   ***Proposed Edit:***
    *   Location: `design_draft.md` line 48
    *   Change: Update CUJ 1 to state that Stage 4 prioritizes `Blocker` → `Major` → `Minor` → `Nit` within the 15-symbol LSP cap.

### [Issue 5] [`implementation_readiness`] - Severity: Nit
*   **Affected Scope:** [Lines 95, 120](design_draft.md#L95-L120) (Stage 4.3 `CONTEST` routing & Phase 3 baseline timing)
*   **Discrepancy Description:** `CONTEST` Burden-of-Proof routing for `P2`/`P3` `correctness` findings and Phase 3 baseline capture order.
*   **Rationale:** Clarify that un-refuted `P2`/`P3` `correctness` findings route to `## Minor & Nit` (with `[⚠️ CONTRACT GAP]` when applicable), and that Phase 3's "before" baseline run must be captured prior to Phase 1 edits.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Removes minor ambiguity during `SKILL.md` Stage 4.3 edits and Phase 3 execution.
*   ***Proposed Edit:***
    *   Location: `design_draft.md` lines 95 and 120
    *   Change: Add routing note for `P2`/`P3` `correctness` findings and clarify Phase 3 baseline ordering.
