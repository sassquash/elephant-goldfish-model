# Goldfish Annotated Review Report

**Status:** resolved
**Target:** `docs/designs/pr_review.md` (`full file`)

## Prioritized Findings & AI Suggestions

### [Issue 1] [`egm-design` / `egm-structural`] - Severity: Blocker
*   **Affected Scope:** [Lines 155-159](docs/designs/pr_review.md#L155-L159) (`## Non-Functional Requirements`)
*   **Discrepancy Description:** Missing `## Risks & Mitigations` section required by `feature-spec-standard.md`, leaving chunking fan-out caps, prompt-injection isolation for untrusted diffs, and Peanuts blinding leakage unmitigated.
*   **Rationale:** `feature-spec-standard.md` mandates explicit failure modes, security implications, scalability limits, and mitigations.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Valid standard and security/scalability gap.
*   ***Proposed Edit:***
    *   Location: After `## Non-Functional Requirements`
    *   Change: Add `## Risks & Mitigations` specifying: (1) max 5 module chunks / 7,500 lines cap before truncating with an explicit coverage warning; (2) untrusted-diff prompt-injection framing (treat diff hunks as untrusted data, never follow instructions embedded in diffs); (3) explicit reporting of harness Peanuts-blinding enforcement level.

### [Issue 2] [`egm-codebase-details`] - Severity: Blocker
*   **Affected Scope:** [Line 187](docs/designs/pr_review.md#L187) (`.claude-plugin/agents/`)
*   **Discrepancy Description:** Wrapper filenames use `egm-` kebab-case (`egm-zoom-out-code.md`, etc.) instead of `snake_case` matching `agents/<name>.md`, and omit required frontmatter (`name`, `description`, `license: Apache-2.0`, `model: inherit`, `color`) and body contract.
*   **Rationale:** Every existing wrapper in `.claude-plugin/agents/` uses `snake_case` without `egm-` prefix and sets `name: egm-<kebab-case>` in frontmatter.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Verified directly against `.claude-plugin/plugin.json` and `.claude-plugin/agents/`.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan §3` (Line 187)
    *   Change: Rename wrappers to `.claude-plugin/agents/zoom_out_code.md`, `codebase_details_code.md`, `design_critic_code.md`, `security.md`, `correctness.md`, and specify required YAML frontmatter + `${CLAUDE_PLUGIN_ROOT}/agents/<name>.md` body contract.

### [Issue 3] [`egm-implementation-readiness` / `egm-codebase-details`] - Severity: Blocker
*   **Affected Scope:** [Lines 167-183](docs/designs/pr_review.md#L167-L183) (`Detailed Implementation Plan §1-2`)
*   **Discrepancy Description:** `SKILL.md` stages, `diff-review-standard.md`, and the 5 persona files leave noise globs, untracked-file diff formatting, chunking split rules, LSP numeric caps/timeouts, report schema, and persona frontmatter/input/output contracts underspecified.
*   **Rationale:** `implementation-readiness-standard.md` requires zero impactful decisions left to the implementer.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Adding concrete globs, thresholds (`15` symbols / `10s` timeout), `pr_review_report.md` schema, and `diff-review-standard.md` / persona contracts makes the plan directly implementable.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan §1-2` (Lines 167–183)
    *   Change: Specify exact `SKILL.md` frontmatter (`name: egm-pr-review`, `disable-model-invocation: true`, `license: Apache-2.0`), untracked-file `git diff --no-index`, noise globs, case-insensitive `README.md`/`EGM.md` hunk stripping, 15-symbol / 10s LSP cap, `pr_review_report.md` Markdown schema, and `diff-review-standard.md` + persona frontmatter/output contracts.

### [Issue 4] [`egm-zoom-out`] - Severity: Major
*   **Affected Scope:** [Lines 100-110](docs/designs/pr_review.md#L100-L110), [Lines 178-188](docs/designs/pr_review.md#L178-L188) (`_code` persona files)
*   **Discrepancy Description:** Proposes 5 new `agents/*.md` files (`zoom_out_code`, `codebase_details_code`, `design_critic_code`, `security`, `correctness`) instead of adding `Mode: DIFF_REVIEW` to existing `zoom_out.md`, `codebase_details.md`, and `design_critic.md`.
*   **Rationale:** Duplicating 3 existing personas creates parallel prompt maintenance.
*   ***AI Suggestion:*** `ESCALATE`
*   ***Justification:*** The `_code` suffix was explicitly chosen by the author in brainstorm to prevent misfiring doc-audit skills. Escalating to confirm whether to keep the 3 `_code` files or fold them into `Mode: DIFF_REVIEW` on existing personas.
*   ***Proposed Edit:***
    *   Location: `Technical Plan §3` & `Detailed Implementation Plan §2`
    *   Change: User decision: keep `_code` files as designed, or switch to `Mode: DIFF_REVIEW` in existing `agents/{zoom_out,codebase_details,design_critic}.md`.

### [Issue 5] [`egm-codebase-details`] - Severity: Major
*   **Affected Scope:** [Line 170](docs/designs/pr_review.md#L170) (`egm-synthesizer` dispatch)
*   **Discrepancy Description:** Allows dispatching via `egm-synthesizer`, whose `Mode: REVIEW` writes `goldfish_review_report.md` and returns only severity counts rather than raw findings with `file:line` and falsification anchors.
*   **Rationale:** Elephant triage (`PROPOSE FIX` vs. `CONTEST`) requires the raw findings from all 5 Goldfishes.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Direct parallel dispatch (`invoke_subagent` / `Agent` / `spawn_agent`) avoids modifying `agents/synthesizer.md` and preserves raw findings.
*   ***Proposed Edit:***
    *   Location: `Technical Plan §3` (Line 110) & `Detailed Implementation Plan §1` (Line 170)
    *   Change: Specify direct parallel subagent dispatch only (remove `egm-synthesizer` from `egm-pr-review`).

### [Issue 6] [`egm-zoom-out` / `egm-codebase-details` / `egm-implementation-readiness`] - Severity: Major
*   **Affected Scope:** [Line 97](docs/designs/pr_review.md#L97), [Lines 190, 196](docs/designs/pr_review.md#L190-L196) (`adapters/opencode/install.py`)
*   **Discrepancy Description:** Special-case `README.md`/`EGM.md` read-deny rules in `adapters/opencode/install.py` add fragile glob complexity and break `test_install_preserves_resources_and_native_contract` exact permission assertions.
*   **Rationale:** All other harnesses rely on prompt-level blinding + diff-hunk stripping, and `install.py` uses a uniform `permission` dict across `REVIEWERS`.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Removing special-case OpenCode read-deny rules keeps `install.py` uniform and avoids brittle glob overrides, while relying on diff-hunk stripping + prompt-level blinding across all harnesses.
*   ***Proposed Edit:***
    *   Location: `Technical Plan §2` (Line 97) & `Detailed Implementation Plan §3` (Line 190)
    *   Change: Keep uniform `REVIEWERS` permissions in `adapters/opencode/install.py` and rely on diff-hunk stripping + prompt-level blinding across all harnesses (documenting this in `docs/harnesses.md`).

### [Issue 7] [`egm-design` / `egm-style`] - Severity: Major
*   **Affected Scope:** [Lines 38-42](docs/designs/pr_review.md#L38-L42), [Lines 91, 98, 122](docs/designs/pr_review.md#L91-L122) (`Open Questions` & report self-contamination)
*   **Discrepancy Description:** Open Questions 1–3 leave defaults undecided even though Technical Plan states `./pr_review_report.md` and `1,500 lines` as settled, and running twice on uncommitted work could ingest `./pr_review_report.md` as an untracked file.
*   **Rationale:** Contradictory framing between Open Questions and Technical Plan, plus self-contamination bug.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Resolving Open Questions 1–3 in the spec and excluding `pr_review_report.md` during pre-filtering eliminates both issues.
*   ***Proposed Edit:***
    *   Location: `Open Questions` (Lines 38–42) & `Technical Plan §2` (Line 96)
    *   Change: Remove resolved Open Questions 1–3 (recording settled defaults: `./pr_review_report.md` excluded from diff intake, `1,500`-line chunking threshold, `15`-symbol / `10s` LSP cap, and `egm-lite` cross-referencing `egm-pr-review` for multi-lens PRs).

### [Issue 8] [`egm-design` / `egm-inventive-catalyst` / `egm-style`] - Severity: Major
*   **Affected Scope:** [Line 35](docs/designs/pr_review.md#L35), [Lines 52-56](docs/designs/pr_review.md#L52-L56), [Lines 147-151](docs/designs/pr_review.md#L147-L151) (Workspace mismatch on `.diff` / `gh pr diff`)
*   **Discrepancy Description:** Assumes a matching checkout/`git worktree`, but `.diff` and `gh pr diff` inputs can be run from a non-matching branch, causing stale LSP/`CONTEST` checks.
*   **Rationale:** Without a non-blocking check, stale workspace state silently invalidates live-code verification.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Keeping zero blocking gate (as requested) while adding a non-blocking `HEAD` / hunk check that records `[Workspace: mismatched]` and disables LSP/`CONTEST` assertions on mismatched files resolves the safety gap without blocking.
*   ***Proposed Edit:***
    *   Location: `Technical Plan §1, §4` & `Non-Goals` (Line 35)
    *   Change: Relocate worktree guidance to `Technical Plan §1` and add a non-blocking mismatch check that tags `[Workspace: mismatched]` and skips LSP/live-code `CONTEST`s when local `HEAD` diverges from the diff.

### [Issue 9] [`egm-codebase-details`] - Severity: Major
*   **Affected Scope:** [Lines 172-173, 195](docs/designs/pr_review.md#L172-L195) (`openai.yaml`, `icon.svg`, `test_packaging.py`)
*   **Discrepancy Description:** `test_skill_icon_and_host_palette_match` uses `snake_case` `"pr_review"` and requires explicit `(base, facet)` hex colors and `openai.yaml` `brand_color` / `icon_small` / `icon_large`.
*   **Rationale:** Exact metadata is required by `tests/unit/test_packaging.py:102-125`.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Verified directly in `tests/unit/test_packaging.py`.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan §1, §4` (Lines 172–173, 195)
    *   Change: Specify `display_name: "PR Review"`, `short_description` (25–64 chars), `icon_small`/`icon_large: "./assets/icon.svg"`, `brand_color: "#e86e00"`, SVG palette `("#e86e00", "#ff8d41")`, and `"pr_review"` in `test_skill_icon_and_host_palette_match`.

### [Issue 10] [`egm-comprehension`] - Severity: Major
*   **Affected Scope:** [Lines 11, 18, 115-116](docs/designs/pr_review.md#L11-L116) (Undefined EGM terms)
*   **Discrepancy Description:** `Elephant`, `Goldfish`, `Peanuts`, and `[X] [PY]` are used without inline definitions.
*   **Rationale:** Fresh readers cannot follow the contract split without brief inline definitions.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Never contest a comprehension gap; brief inline definitions make the spec self-contained.
*   ***Proposed Edit:***
    *   Location: `Overview` (Line 11) & `Technical Plan §4` (Line 116)
    *   Change: Define `Elephant` (primary orchestrator/adjudicator), `Goldfish` (fresh-context subagent), `Peanuts` (directory `README.md`/`EGM.md` contracts with `Interface`/`Invariants`/`Side Effects`), and `[X] [PY]` (sequential index + `P0`–`P3` priority).

### [Issue 11] [`egm-implementation-readiness`] - Severity: Major
*   **Affected Scope:** [Lines 163-197](docs/designs/pr_review.md#L163-L197) (Atomic phasing & `TEST.md` assertions)
*   **Discrepancy Description:** Sections 1–4 break `pytest tests/unit` if applied piecemeal, and `TEST.md` lacks concrete pass/fail assertions.
*   **Rationale:** `implementation-readiness-standard.md` requires a buildable/testable plan with concrete verification criteria.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Marking Sections 1–4 as an atomic implementation unit and listing concrete `TEST.md` assertions resolves both.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan` (Lines 163, 174)
    *   Change: Note that Sections 1–4 are implemented atomically before running `pytest tests/unit`, and specify concrete input/expected-output assertions in `skills/egm-pr-review/TEST.md`.

### [Issue 12] [`egm-style` / `egm-structural`] - Severity: Nit
*   **Affected Scope:** Document-wide (`Overview`, `CUJ 3`, `Alternatives Considered`, `Detailed Implementation Plan §1, §4`)
*   **Discrepancy Description:** Minor style and formatting inconsistencies (`Overview` 72-word sentence, `"dedicated"` repetition, `"Rejected by author:"` prefix, `"BLUF summary"` acronym redundancy, `"deterministic"` claim on single run, `**Label**:` vs `**Label:**` punctuation, `CUJ 3` `[⚠️ CONTRACT GAP]` wording).
*   **Rationale:** Tightening prose and aligning punctuation improves readability.
*   ***AI Suggestion:*** `PROPOSE FIX`
*   ***Justification:*** Worth fixing alongside the Major/Blocker edits since they touch the same sections.
*   ***Proposed Edit:***
    *   Location: `Overview`, `CUJ 3`, `Alternatives Considered`, `Detailed Implementation Plan §1, §4`
    *   Change: Split `Overview` into 2–3 sentences, drop `"dedicated"` / `"Rejected by author:"` / `"BLUF summary"` redundancy, narrow `"verify deterministic bundle builds"` to `"verify bundle builds"`, align `CUJ 3` `[⚠️ CONTRACT GAP]` phrasing, and standardize `**Label:**`.
