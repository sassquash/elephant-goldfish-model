# Adversarial Pull Request Review Skill (`egm-pr-review`)

*   **Author:** SaasSquash
*   **Status:** Draft
*   **Date:** 2026-11-27

--------------------------------------------------------------------------------

## Overview

`egm-pr-review` is a dedicated single-pass adversarial code-auditing skill for the Elephant-Goldfish Model (EGM). It ingests code diffs from `git diff`, `gh pr diff`, or `.diff` files, dispatches parallel Goldfish subagents across five code-auditing lenses (`zoom_out_code`, `codebase_details_code`, `design_critic_code`, `security`, `correctness`) blinded to Peanuts (`README.md`) contracts, and uses the Elephant to cross-check findings against Peanuts contracts and live code (preferring LSP over text search whenever available) to write a local `PROPOSE FIX` vs. `CONTEST` report.

## The Problem

Existing EGM workflows do not cover multi-lens adversarial code-diff auditing:

1.  **Doc-only review skills misfire on code diffs:** `egm-review` and `egm-review-loop` audit Markdown design documents against `resources/document_standards/`. Running `zoom_out` or `codebase_details` unmodified on a code diff causes them to flag valid implementation code as "weeds" or report missing document sections.
2.  **`egm-lite` is too narrow for full PR audits:** `skills/egm-lite/SKILL.md` (Section 4/5) runs a single generic Goldfish reviewer with a 5-point diff rubric, keeps standalone diff results in chat rather than a local report file, has no LSP symbol/caller enrichment, and does not separate Peanuts contract verification from Goldfish code review.
3.  **Stacked PRs and multi-turn loops introduce noise and sycophancy:** Without explicit base-branch selection, `git diff` against `main` pulls in lower PRs of a stack. Conversely, multi-round review loops allow the Elephant to rationalize away valid findings across turns.

## Goals

*   Provide a dedicated 9th EGM skill (`skills/egm-pr-review/`) for single-pass adversarial code-diff auditing without mutating the working tree.
*   Ingest diffs from `.diff`/`.patch` files, `gh pr diff`, or `git diff`, with explicit base-branch confirmation for stacked PRs.
*   Isolate Goldfish reviewers from Peanuts (`README.md`) contracts (both in workspace instructions and by stripping `README.md` hunks from diff payloads).
*   Adapt existing `zoom_out`, `codebase_details`, and `design_critic` personas for code auditing using a `_code` suffix alongside dedicated `security` and `correctness` lenses.
*   Use LSP-first enrichment (`lsp_find_references`, `lsp_goto_definition`, `lsp_hover`, `lsp_diagnostics`, `lsp_call_hierarchy`) whenever LSP tools and a language server are available, falling back to `rg`/file reads only when LSP is unavailable or times out.
*   Cross-check all Goldfish findings on the Elephant side against Peanuts contracts and live code into a local `PROPOSE FIX` vs. `CONTEST` report (`[X] [PY]` priority indexing) with diff provenance, LSP status, and per-lens coverage accounting.

## Non-Goals

*   Multi-round review loops or automated code edits (strictly single-pass to prevent Elephant sycophancy).
*   Posting review comments, approvals, or status checks to GitHub.
*   Requiring LSP or MCP servers as a hard dependency (must degrade gracefully to `rg`/file reads).
*   Blocking execution on a workspace-mismatch gate (users are expected to run in a matching checkout or `git worktree`).
*   Adding a separate `architect` persona (covered by `design_critic_code` and `zoom_out_code`).

## Open Questions

*   **Question 1:** Where should the local review report be written by default (e.g., `./pr_review_report.md` in the working directory vs. the harness artifact directory) so it does not dirty tracked files?
*   **Question 2:** What line/byte threshold should trigger module-level diff chunking across large PRs, and what symbol/timeout cap should bound LSP-first enrichment?
*   **Question 3:** Should `egm-lite` Section 4/5 retain its lightweight standalone diff mode for quick single-reviewer checks, or cross-reference `egm-pr-review` for multi-lens PR audits?

## Critical User Journeys (CUJs)

### CUJ 1: Stacked PR Branch Diff with LSP-First Enrichment

*   **Given**: The developer is in a `git worktree` checked out to the top branch of a stacked PR, and an LSP server is active in the harness.
*   **When**: The developer invokes `/egm:egm-pr-review` without an explicit diff file.
*   **Then**: The Elephant detects the branch stack, asks the developer to confirm the base branch (or reads `gh pr view` `baseRefName`), strips noise/lockfiles and `README.md` hunks, dispatches the 5 blinded Goldfish lenses in parallel, uses LSP to verify callers/types/diagnostics, cross-checks findings against Peanuts `README.md` contracts, and writes a local `PROPOSE FIX` vs. `CONTEST` report.

### CUJ 2: Remote PR or `.diff` File Without LSP

*   **Given**: The developer supplies a `.diff` file or `gh pr diff <id>` in a harness without LSP tools.
*   **When**: The developer invokes `/egm:egm-pr-review <target>`.
*   **Then**: The skill ingests the diff read-only without running `gh pr checkout`, dispatches the 5 blinded Goldfish lenses, falls back to `rg`/file reads for Elephant verification, records `[LSP: unavailable]` in the report header, and outputs the local `PROPOSE FIX` vs. `CONTEST` report.

### CUJ 3: Peanuts Contract vs. Security/Correctness Finding

*   **Given**: A blinded Goldfish `security` or `correctness` reviewer flags an unhandled input or missing auth check in a modified function, while a Peanuts `README.md` claims the caller enforces that invariant.
*   **When**: The Elephant cross-checks the finding against Peanuts and live code.
*   **Then**: The Elephant verifies whether executable guards, type invariants, or tests enforce that claim in live code; if not, it refuses to `CONTEST` on prose alone and emits `PROPOSE FIX` (or `[⚠️ CONTRACT GAP]`).

--------------------------------------------------------------------------------

## Technical Plan (Architecture)

`egm-pr-review` executes a strict single-pass pipeline with four stages: **Diff Intake & Blinding**, **Parallel Goldfish Audit**, **Elephant LSP-First & Peanuts Cross-Check**, and **Local Report Emission**.

```mermaid
flowchart TD
    In["Input: .diff | gh pr diff | git diff (+ stacked base check)"] --> Pre["Pre-Filter: strip binaries/lockfiles + README.md hunks"]
    Pre --> Dispatch["Parallel Goldfish Dispatch (blinded to Peanuts)"]
    Dispatch --> G1["zoom_out_code"]
    Dispatch --> G2["codebase_details_code"]
    Dispatch --> G3["design_critic_code"]
    Dispatch --> G4["security"]
    Dispatch --> G5["correctness"]
    G1 & G2 & G3 & G4 & G5 --> Tri["Elephant Triage: LSP-First (or rg fallback) + Peanuts README.md"]
    Tri --> Out["Local Report: pr_review_report.md (PROPOSE FIX vs. CONTEST)"]
```

### 1. Diff Intake & Stacked-PR Base Selection

The Elephant resolves the diff read-only (never running `gh pr checkout` or mutating the working tree) using this precedence:

1.  **Explicit `.diff` / `.patch` file path:** Read the file directly.
2.  **Explicit PR ID or GitHub PR URL:** Run `gh pr diff <id|url>` (read-only). If `gh` is unauthenticated or fails, stop and report the error.
3.  **Explicit git range or `--base <branch>`:** Run `git diff <base>...HEAD` (or the supplied range).
4.  **Workspace auto-detect (no argument):**
    *   If uncommitted tracked or untracked changes exist, collect `git diff HEAD` plus untracked file contents.
    *   Otherwise (clean working tree on a branch), resolve the base branch before diffing: check `gh pr view --json baseRefName` if `gh` is available, or present a single-select gate asking the user to confirm the base branch (e.g., parent branch in a stack vs. `main`) so lower PRs in a stack are not pulled into the review.

### 2. Pre-Filtering, Chunking & Peanuts Blinding

*   **Noise Stripping:** Exclude binary diffs, lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Cargo.lock`, `uv.lock`, `poetry.lock`), and generated/minified assets before Goldfish dispatch. Record excluded paths in the report's Provenance section.
*   **Peanuts Blinding:** Strip all `README.md` / `EGM.md` hunks from the diff payloads sent to Goldfish reviewers (retaining them exclusively for the Elephant). Instruct Goldfish subagents not to read `README.md` / `EGM.md` files during review; on OpenCode (`adapters/opencode/install.py`), enforce this at the tool level where supported, and document best-effort workspace-read limits per harness in `docs/harnesses.md`.
*   **Module-Level Chunking:** When the filtered diff exceeds 1,500 lines, group hunks by directory/module boundary so related files stay together, dispatch per-chunk Goldfish passes, and deduplicate findings by `(file, line_range, lens)`.

### 3. Code-Auditing Personas (`_code` Suffix) & Rubric

To prevent doc-audit prompts from misfiring on raw code diffs, `egm-pr-review` uses dedicated `_code`-suffixed personas paired with `resources/document_standards/diff-review-standard.md`:

*   **`egm-zoom-out-code` (`agents/zoom_out_code.md`):** YAGNI, dead/speculative abstractions, and reuse of existing codebase utilities.
*   **`egm-codebase-details-code` (`agents/codebase_details_code.md`):** API/signature consistency with callers, type/schema alignment, and test coverage gaps.
*   **`egm-design-critic-code` (`agents/design_critic_code.md`):** Architecture, failure modes, scaling limits, and module boundary coupling (replacing a separate `architect` persona).
*   **`egm-security` (`agents/security.md`):** Auth/authz checks, injection, secrets, path traversal, and unsafe deserialization/input handling.
*   **`egm-correctness` (`agents/correctness.md`):** Concurrency/async races, state mutations, null/boundary conditions, and error propagation.

All 5 Goldfish reviewers run in parallel (via `egm-synthesizer` or direct `invoke_subagent` / `Agent` / `spawn_agent` dispatch when nesting is unsupported), retry once on failure, and record `not run` if a retry fails. Every Goldfish finding must include a `file:line` anchor, materiality classification, and falsification condition.

### 4. Elephant LSP-First Enrichment & Peanuts Cross-Check

*   **LSP-First Enrichment:** Whenever LSP tools are available and a language server is active for the touched files, the Elephant **must** use LSP (`lsp_find_references`, `lsp_goto_definition`, `lsp_hover`, `lsp_diagnostics`, `lsp_call_hierarchy`) *instead of* `grep`/`rg` for symbol, caller, and type resolution (capped at modified/exported symbols in changed hunks, with a query timeout). Fall back to `rg`/file reads only when LSP is unavailable or times out, and record `[LSP: enabled | unavailable | skipped]`.
*   **Peanuts Discovery:** For every touched file, the Elephant walks upward from the file's directory to the repo root, collecting `README.md` / `EGM.md` files containing EGM contract headings (`## Interface`, `## Invariants`, `## Side Effects`).
*   **Adjudication (`PROPOSE FIX` vs. `CONTEST`):** Reusing `egm-lite` Section 5's continuous `[X] [PY]` (`P0`–`P3`) taxonomy without its checklist/loop state machine:
    *   **`PROPOSE FIX`:** Verified defect or missing edge case with `file:line` link, live-code/LSP evidence, and proposed patch or fix direction.
    *   **`CONTEST`:** False alarm refuted by live code or Peanuts invariants. **Burden-of-Proof Rule:** `security` and `correctness` findings cannot be `CONTEST`ed using `README.md` prose alone; the Elephant must cite executable guards, type invariants, or tests in live code, or else emit `PROPOSE FIX` (with a `[⚠️ CONTRACT GAP]` note if Peanuts contradicts live code).

### 5. Local Report Output & Packaging

*   **Output:** Write the full report to `./pr_review_report.md` (or the harness artifact directory / user-supplied path), containing Diff Provenance, LSP & Per-Lens Coverage, `PROPOSE FIX`, and `CONTEST`. Emit only a concise BLUF summary (`> **BLUF:** [🛠️ X FIX | 🛡️ Y CONTEST]`) and clickable file link in chat. No GitHub posting and no second pass.
*   **Cross-Harness Packaging:** Register `egm-pr-review` as the 9th skill in `scripts/pack_plugin.py` (`SKILLS`, `REQUIRED_SHARED`), `adapters/opencode/install.py` (`REVIEWERS` + command count), `.claude-plugin/plugin.json` / `.claude-plugin/agents/`, and unit tests (`tests/unit/`).

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: Extending `egm-lite` Section 4/5 Instead of Adding a 9th Skill

*   **Pros**: Avoids updating hardcoded 8-skill counts in `scripts/pack_plugin.py`, `adapters/opencode/install.py`, and unit tests.
*   **Cons**: Overloads `egm-lite`'s single-reviewer, checklist-coupled chat workflow with 5 parallel code-auditing lenses, stacked-PR base selection, Peanuts blinding, LSP-first enrichment, and local file report generation.
*   **Reason for Rejection**: Rejected by author: the code-auditing workflow diverges too much from `egm-lite`'s lightweight task/diff loop.

### Alternative B: Adding a Separate `architect` Persona

*   **Pros**: Gives architectural coupling and module boundaries a dedicated named persona.
*   **Cons**: Duplicates the scope of `design_critic_code` and `zoom_out_code`, increasing token fan-out and overlapping findings.
*   **Reason for Rejection**: Rejected by author: reuse `design_critic` equivalent (`design_critic_code`) instead of adding a separate `architect` persona.

### Alternative C: Multi-Round Review Loop and GitHub PR Comment Posting

*   **Pros**: Allows iterative follow-up on contested findings and posts feedback directly to GitHub.
*   **Cons**: Multi-turn resolution triggers Elephant sycophancy toward the PR author, and GitHub posting adds auth/mutation risk.
*   **Reason for Rejection**: Rejected by author: single-pass local report only, with no loop and no GitHub posting.

### Alternative D: Blocking Workspace-Mismatch Gate and Mandatory LSP

*   **Pros**: Guarantees workspace `HEAD` matches the diff before running LSP or live-code checks.
*   **Cons**: Blocks workflows on `.diff` or `gh pr diff` inputs and breaks portability on EGM harnesses that do not expose LSP tools or forbid MCP dependencies.
*   **Reason for Rejection**: Rejected by author: assume the user runs in a matching checkout or `git worktree` so LSP and live-code checks remain possible without a blocking gate, while keeping LSP optional with `rg`/file-read fallback when unavailable.

--------------------------------------------------------------------------------

## Non-Functional Requirements

*   **Security & Privacy**: Never run `gh pr checkout` or mutate the working tree during diff ingestion; never send telemetry or post comments to external hosts.
*   **Performance & Latency**: Filter binary files, lockfiles, and generated assets before parallel dispatch; bound LSP queries per symbol and timeout; chunk diffs above 1,500 lines by module.
*   **Rollout & Rollback**: Read-only local report emission (`./pr_review_report.md`) means rollback requires zero cleanup of repository source files. Keep existing `egm-review` and `egm-lite` workflows untouched by isolating code-auditing prompts in `_code`-suffixed files.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### 1. New Skill Package (`skills/egm-pr-review/`)

*   `skills/egm-pr-review/SKILL.md`: Create the skill definition implementing the 4-stage single-pass workflow:
    1.  **Intake & Stacked-PR Base Selection:** Resolve `.diff`/`.patch` file -> `gh pr diff <id|url>` -> explicit git range/`--base` -> workspace auto-detect (uncommitted `git diff HEAD` + untracked files, or `gh pr view --json baseRefName` / single-select base-branch prompt for clean branches).
    2.  **Pre-Filter & Blinding:** Strip binaries, lockfiles, generated/minified assets (recording skipped paths), and all `README.md`/`EGM.md` hunks from Goldfish payloads; chunk diffs > 1,500 lines by directory/module boundary.
    3.  **Parallel Goldfish Dispatch:** Spawn `egm-zoom-out-code`, `egm-codebase-details-code`, `egm-design-critic-code`, `egm-security`, and `egm-correctness` in parallel (via `egm-synthesizer` or direct subagent dispatch), retrying once on failure and recording `not run` if a retry fails.
    4.  **Elephant Adjudication & Report:** Run LSP-first enrichment (`lsp_find_references`, `lsp_goto_definition`, `lsp_hover`, `lsp_diagnostics`, `lsp_call_hierarchy`) when available (falling back to `rg`/file reads only when unavailable/timed out), walk upward from touched files to collect Peanuts `README.md`/`EGM.md` contracts, classify findings as `PROPOSE FIX` vs. `CONTEST` (`[X] [PY]`, enforcing live-code/test evidence for `security`/`correctness` `CONTEST`s), write `./pr_review_report.md`, and emit only the BLUF summary + file link in chat.
*   `skills/egm-pr-review/agents/openai.yaml`: Add OpenAI/Codex skill metadata (`display_name`, 25–64 char `short_description`, icon references) required by `scripts/pack_plugin.py`.
*   `skills/egm-pr-review/assets/icon.svg`: Add 24x24 two-color SVG icon with `<title>` matching the repo's skill icon palette convention.
*   `skills/egm-pr-review/TEST.md`: Add manual/automated verification scenarios covering stacked-PR base selection, `README.md` hunk stripping, LSP-first vs. `rg` fallback, and `PROPOSE FIX` vs. `CONTEST` burden-of-proof.

### 2. Code-Auditing Rubric & Personas (`resources/document_standards/`, `agents/`)

*   `resources/document_standards/diff-review-standard.md`: Create the shared code-diff rubric defining materiality thresholds (no style nits), required `file:line` + falsification anchors, and binary findings-only vs. `[✅ LGTM]` output.
*   `agents/zoom_out_code.md`: Create `egm-zoom-out-code` adapted from `agents/zoom_out.md` for code diffs (YAGNI, speculative abstractions, utility reuse).
*   `agents/codebase_details_code.md`: Create `egm-codebase-details-code` adapted from `agents/codebase_details.md` for code diffs (caller/signature consistency, type/schema alignment, missing unit tests).
*   `agents/design_critic_code.md`: Create `egm-design-critic-code` adapted from `agents/design_critic.md` for code diffs (architecture, failure modes, scaling limits, boundary coupling).
*   `agents/security.md`: Create `egm-security` read-only persona auditing auth/authz, injection, hardcoded secrets, path traversal, and unsafe input/deserialization.
*   `agents/correctness.md`: Create `egm-correctness` read-only persona auditing async/concurrency races, state mutations, boundary conditions, and error propagation.

### 3. Harness Adapters, Packaging & Docs

*   `.claude-plugin/agents/egm-zoom-out-code.md`, `.claude-plugin/agents/egm-codebase-details-code.md`, `.claude-plugin/agents/egm-design-critic-code.md`, `.claude-plugin/agents/egm-security.md`, `.claude-plugin/agents/egm-correctness.md`: Create Claude Code subagent wrappers (`tools: [Read, Grep, Glob]`, `omitClaudeMd: true`).
*   `.claude-plugin/plugin.json`: Register the 5 new agent wrapper paths in the `agents` array.
*   `scripts/pack_plugin.py`: Add `'egm-pr-review'` to `SKILLS` and add `resources/document_standards/diff-review-standard.md` plus the 5 new `agents/*.md` files to `REQUIRED_SHARED`.
*   `adapters/opencode/install.py`: Add the 5 new reviewer names to `REVIEWERS` and configure read-only subagent permissions (denying `README.md`/`EGM.md` reads for blinded code-review subagents where supported).
*   `docs/harnesses.md`: Document best-effort Peanuts blinding limits and LSP-first fallback behavior across supported harnesses.

### 4. Unit Tests & Verification

*   `tests/unit/test_packaging.py`: Update the expected skill count (`8` -> `9`) and add `egm-pr-review` to `test_skill_icon_and_host_palette_match`.
*   `tests/unit/test_opencode_adapter.py`: Update expected `command` count (`8` -> `9`) and `agent` count (`9` -> `14`).
*   **Verification Commands:** Run `pytest tests/unit` to verify frontmatter, link integrity, OpenCode adapter, and packaging tests, and run `python3 scripts/pack_plugin.py --target claude --output <tmp>` and `--target openai` to verify deterministic bundle builds.
