# Stage 7: Critic Review Report

* **Target:** `docs/designs/pr_review.md` (`FeatureRange: 1..162`)
* **Reviewers:** `egm-design`, `egm-structural`, `egm-style`

---

## `egm-design` Findings

### 1. Severity: Blocker
* **Affected Scope:** `docs/designs/pr_review.md:1-162` (specifically `Non-Functional Requirements` at lines `155-160`, and missing `Risks & Mitigations` section)
* **Finding & Recommendation:**
  * **Standard Compliance Gap:** `feature-spec-standard.md` ("Risks & Limits" and "Requirements") mandates that the specification explicitly call out its own constraints, identify potential failure modes, security implications, and scalability limits, and document how they will be mitigated. Lines `1-162` contain no `Risks & Mitigations` section, and `Non-Functional Requirements` (`155-159`) only states high-level behavioral rules rather than analyzing failure modes or limits.
  * **Unmitigated Scalability / Cost Risk:** Line `98` chunks diffs > 1,500 lines by module and dispatches 5 parallel Goldfish subagents per chunk (plus 1 retry each at line `110`). For a large PR (e.g., 15,000+ lines across 10+ modules), this fans out to 50–100 subagent invocations with no maximum chunk cap, no total PR size abort threshold, and no token budget ceiling.
  * **Unmitigated Security Risk (Prompt Injection):** Untrusted PR diffs (`gh pr diff` or `.diff` files) are passed directly to 5 Goldfish LLM subagents that may have read-only workspace tools. A malicious diff containing prompt-injection payloads could attempt to manipulate findings or exfiltrate local workspace files.
  * **Unmitigated Blinding Leakage Risk:** Line `97` acknowledges Peanuts (`README.md` / `EGM.md`) blinding is tool-enforced only on OpenCode and "best-effort" via prompt instructions on other harnesses, meaning Goldfish subagents on other harnesses can still read `README.md` / `EGM.md` without detection.
  * **Recommendation:** Add a dedicated `Risks & Mitigations` section addressing: (1) a hard cap on chunks / max diff size with graceful degradation, (2) prompt-injection framing/isolation for untrusted diffs, and (3) explicit reporting/mitigation when Peanuts blinding cannot be tool-enforced.

### 2. Severity: Major
* **Affected Scope:** `docs/designs/pr_review.md:35, 52-56, 87-88, 114-118, 147-151` (Workspace-Mismatch & LSP/Live-Code Verification)
* **Finding & Recommendation:**
  * **Faulty Assumption / Architectural Contradiction:** Non-Goal (`35`) and Alternative D (`147-151`) reject a workspace-mismatch gate and *"assume the user runs in a matching checkout or `git worktree` so LSP and live-code checks remain possible"*. However, CUJ 2 (`52-56`) and Intake #1/#2 (`87-88`) explicitly support reviewing `.diff` files and remote `gh pr diff <id|url>` without running `gh pr checkout`.
  * If local `HEAD` does not match the PR diff's commit/branch, LSP (`114`) and `rg`/file-read checks will query stale local code: line numbers will be misaligned, new PR symbols will be missing from the LSP index, and the Elephant's `CONTEST` Burden-of-Proof Rule (`118`)—which requires citing executable guards or tests in live code—will produce false `PROPOSE FIX` or false `CONTEST` verdicts based on the wrong revision.
  * **Recommendation:** Without making mismatch a blocking gate, require the Elephant to verify whether local `HEAD` matches the diff's base/head revision (e.g., via commit/blob checks). When mismatched, record `[Workspace: mismatched]` in the report and restrict LSP/`CONTEST` claims that depend on unpatched local files.

### 3. Severity: Major
* **Affected Scope:** `docs/designs/pr_review.md:38-42, 91, 98, 114, 122` (Unresolved Open Questions Affecting Core Mechanics)
* **Finding & Recommendation:**
  * **Open Question 1 vs. Self-Contamination (`40, 91, 122`):** Line `122` defaults output to `./pr_review_report.md`, while Question 1 (`40`) notes the risk of dirtying tracked/working-tree files. Furthermore, under Intake #4 (`91`), running `egm-pr-review` twice on uncommitted work (`git diff HEAD` + untracked files) will cause `./pr_review_report.md` from the first run to be ingested as an untracked file in the second run.
  * **Open Question 2 vs. Unbounded LSP (`41, 98, 114`):** Line `98` states a 1,500-line chunking threshold while Question 2 (`41`) still treats that threshold as open, and line `114` leaves the LSP symbol cap and query timeout completely unquantified (*"capped at modified/exported symbols in changed hunks, with a query timeout"*).
  * **Recommendation:** Resolve Questions 1 and 2 in the spec: default the report path outside the repo working tree (or explicitly exclude `pr_review_report.md` in pre-filtering), and specify concrete numeric defaults for the LSP symbol cap and per-query/total timeout.

### 4. Severity: Major
* **Affected Scope:** `docs/designs/pr_review.md:98` (Module-Level Chunking & Deduplication)
* **Finding & Recommendation:**
  * **Architectural Flaw:** Grouping hunks by directory/module boundary when a diff exceeds 1,500 lines (`98`) creates cross-module blind spots: a Goldfish reviewer auditing a caller in `module_a/` cannot see callee signature or invariant changes in `module_b/`, leading to false positives in `codebase_details_code`, `security`, and `correctness`.
  * Additionally, the spec does not define how to split a single directory/module that itself exceeds 1,500 lines, and deduplicating strictly by `(file, line_range, lens)` is brittle when overlapping or adjacent hunks yield slightly different `line_range` spans.
  * **Recommendation:** Define a secondary file/hunk-level split when a single module exceeds 1,500 lines, specify whether a lightweight cross-chunk summary (e.g., changed file/symbol index) is passed to each chunk, and relax deduplication to overlapping line ranges.

### 5. Severity: Nit
* **Affected Scope:** `docs/designs/pr_review.md:96, 110` (Filter Heuristics & Subagent Nesting Detection)
* **Finding & Recommendation:**
  * Line `96` excludes *"generated/minified assets"* without defining concrete matching rules (e.g., `*.min.js`, `dist/`, line-length heuristics).
  * Line `110` allows dispatch *"via `egm-synthesizer` or direct `invoke_subagent` / `Agent` / `spawn_agent` dispatch when nesting is unsupported"*, without specifying how nesting support is detected or how `egm-synthesizer` enforces Peanuts blinding across the 5 code-auditing personas.
  * **Recommendation:** Document the concrete asset-exclusion patterns and clarify the `egm-synthesizer` vs. direct-dispatch selection rule.

---

## `egm-structural` Findings

1. **Severity**: Major
   **Affected Scope**: Lines 155–159 (`## Non-Functional Requirements`) / Document-wide structure (Lines 1–162)
   **Discrepancy Description & Rationale**: Missing dedicated `## Risks & Mitigations` (or `## Risks & Limits`) section. `resources/document_standards/feature-spec-standard.md` requires specifications to explicitly call out constraints, potential failure modes, security implications, scalability limits, and their mitigations (`## Risks & Limits` / `**Risks & Mitigations**`). While `## Non-Functional Requirements` (lines 155–159) addresses security/privacy, performance/latency, and rollout/rollback, it does not provide a dedicated section enumerating failure modes and explicit mitigations as prescribed by the standard.

2. **Severity**: Nit
   **Affected Scope**: Lines 48–62 (`## Critical User Journeys (CUJs)`), Lines 129–151 (`## Alternatives Considered`), Lines 155–159 (`## Non-Functional Requirements`) vs. Lines 3–5, 17–19, 40–42, 87–123
   **Discrepancy Description & Rationale**: Inconsistent bold-colon punctuation in list items. Metadata (lines 3–5), `## The Problem` (lines 17–19), `## Open Questions` (lines 40–42), and `## Technical Plan (Architecture)` (lines 87–123) place the colon inside the bold span (`**Label:**`), whereas `## Critical User Journeys (CUJs)` (lines 48–62), `## Alternatives Considered` (lines 131–151), and `## Non-Functional Requirements` (lines 157–159) place the colon outside the bold span (`**Label**:`).

---

## `egm-style` Findings

1. **Severity**: Major
   **Affected Scope**: Section 2 (`Pre-Filtering, Chunking & Peanuts Blinding`), line 97
   **Style Rationale**: Uncalibrated claim / vague hedging ("enforce this at the tool level where supported, and document best-effort workspace-read limits per harness"). "Where supported" and "best-effort" do not identify which harnesses enforce tool-level blocking versus prompt-only blinding, nor what an operator should do if a harness leaks `README.md` reads. **Action: `CALIBRATE`** — name the exact OpenCode tool-blocking capability and state the concrete fallback behavior for harnesses that only support prompt-level blinding.

2. **Severity**: Major
   **Affected Scope**: `Non-Goals` (line 35) and `Alternatives Considered — Alternative D` (line 151)
   **Style Rationale**: Defensive caveat / uncalibrated assumption ("users are expected to run in a matching checkout or `git worktree`" / "assume the user runs in a matching checkout or `git worktree` so LSP and live-code checks remain possible without a blocking gate"). Neither location states what happens or what decision the operator must make when invoking the skill with a `.diff` or `gh pr diff` in a mismatched checkout. **Action: `RELOCATE`** — move this operational requirement to Section 1 (`Diff Intake`) and Section 4 (`LSP-First Enrichment`) at the point where the user supplies an external diff, and specify that LSP/live-code checks will be skipped or invalidated if `HEAD` does not match the diff base.

3. **Severity**: Major
   **Affected Scope**: `Open Questions` (lines 40–41) vs. `Technical Plan` (lines 80, 98, 122, 158, 159)
   **Style Rationale**: Ambiguous/contradictory framing. `Open Questions` 1 and 2 ask where the report should be written by default and what line threshold triggers chunking, yet lines 80, 98, 122, 158, and 159 state `./pr_review_report.md` and `1,500 lines` as settled behavior. Either calibrate the Technical Plan items as tentative proposals (`proposed default: ...`) or resolve the corresponding Open Questions.

4. **Severity**: Nit
   **Affected Scope**: `Overview` (line 11)
   **Style Rationale**: Wordiness / run-on structure. Line 11 packs four distinct stages and parenthetical lists into a single 72-word sentence. Split it into two or three short, direct sentences (purpose, inputs/Goldfish dispatch, Elephant adjudication/output).

5. **Severity**: Nit
   **Affected Scope**: `Overview` (line 11), `Goals` (lines 23, 26), `Section 3` (line 102), `Alternative B` (line 137)
   **Style Rationale**: Repetitive filler word ("dedicated" appears five times). In each case, removing "dedicated" (e.g., "Add `skills/egm-pr-review/`..." instead of "Provide a dedicated 9th EGM skill...") tightens the prose without losing meaning.

6. **Severity**: Nit
   **Affected Scope**: `CUJ 3` (line 62) vs. `Section 4` (line 118)
   **Style Rationale**: Imprecise phrasing. Line 62 writes `emits PROPOSE FIX (or [⚠️ CONTRACT GAP])`, whereas line 118 defines `[⚠️ CONTRACT GAP]` as an annotation on a `PROPOSE FIX` entry (`with a [⚠️ CONTRACT GAP] note`). Align line 62 to match line 118.

7. **Severity**: Nit
   **Affected Scope**: `Alternatives Considered` (lines 133, 139, 145, 151)
   **Style Rationale**: Redundant prefix. Every `**Reason for Rejection**` bullet begins with `Rejected by author:`. The heading already establishes that the alternative was rejected; drop the prefix and start directly with the technical rationale.

8. **Severity**: Nit
   **Affected Scope**: `Non-Functional Requirements` (line 159)
   **Style Rationale**: Minor hyperbole/wording ("requires zero cleanup of repository source files"). Replace "zero cleanup" with "no cleanup" for a drier, factual tone.
