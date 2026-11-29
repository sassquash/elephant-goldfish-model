# Adversarial Pull Request Review Skill (`egm-pr-review`)

*   **Author:** SaasSquash
*   **Status:** Draft
*   **Date:** 2026-11-27

--------------------------------------------------------------------------------

## Overview

`egm-pr-review` is a single-pass adversarial code-auditing skill for the Elephant-Goldfish Model (EGM), where the **Elephant** (primary orchestrator holding workspace context) coordinates **Goldfish** reviewers (fresh-context subagents). It ingests code diffs from `git diff`, `gh pr diff`, or `.diff` files, discovers relevant **Peanuts** (directory `README.md` / `EGM.md` contracts defining `Interface`, `Invariants`, and `Side Effects`), and dispatches five parallel Goldfish lenses (`zoom_out_code`, `codebase_details_code`, `design_critic_code`, `security`, `correctness`) fed with those Peanuts contracts. The Elephant then cross-checks findings against Peanuts contracts and live code—using Language Server Protocol (LSP) tools first whenever available—to write a local `PROPOSE FIX` vs. `CONTEST` report.

## The Problem

Existing EGM workflows do not cover multi-lens adversarial code-diff auditing:

1.  **Doc-only review skills misfire on code diffs:** `egm-review` and `egm-review-loop` audit Markdown design documents against `resources/document_standards/`. Running `zoom_out` or `codebase_details` unmodified on a code diff causes them to flag valid implementation code as low-level "weeds" or report missing document sections.
2.  **`egm-lite` is too narrow for full PR audits:** `skills/egm-lite/SKILL.md` (Section 4/5) runs a single generic Goldfish reviewer with a 5-point diff rubric, keeps standalone diff results in chat rather than a local report file, has no LSP symbol/caller enrichment, and does not separate Peanuts contract verification from Goldfish code review.
3.  **Stacked PRs and multi-turn loops introduce noise and sycophancy:** Without explicit base-branch selection, `git diff` against `main` pulls in lower PRs of a stack. Conversely, multi-round review loops allow the Elephant to rationalize away valid findings across turns.

## Goals

*   Provide a 9th EGM skill (`skills/egm-pr-review/`) for single-pass adversarial code-diff auditing without mutating the working tree.
*   Ingest diffs from `.diff`/`.patch` files, `gh pr diff`, or `git diff`, with explicit base-branch confirmation for stacked PRs.
*   Discover relevant Peanuts (`README.md` / `EGM.md`) contracts for touched files and feed them (alongside any `README.md` / `EGM.md` diff hunks) to Goldfish reviewers so they can audit code against module contracts.
*   Adapt existing `zoom_out`, `codebase_details`, and `design_critic` personas for code auditing using a `_code` suffix alongside `security` and `correctness` lenses.
*   Use LSP-first enrichment (reference, definition, hover, diagnostic, and call-hierarchy queries when exposed by the harness) whenever a language server is active, falling back to `rg`/file reads only when LSP is unavailable or times out.
*   Cross-check all Goldfish findings on the Elephant side against Peanuts contracts and live code into a local `PROPOSE FIX` vs. `CONTEST` report using `[X] [PY]` priority indexing (sequential index `X`, priority `P0`–`P3`) with diff provenance, LSP status, and per-lens coverage accounting.

## Non-Goals

*   Multi-round review loops or automated code edits (strictly single-pass to prevent Elephant sycophancy).
*   Posting review comments, approvals, or status checks to GitHub.
*   Requiring LSP or MCP servers as a hard dependency (must degrade gracefully to `rg`/file reads).
*   Blocking execution on a workspace-mismatch gate.
*   Adding a separate `architect` persona (covered by `design_critic_code` and `zoom_out_code`).

## Critical User Journeys (CUJs)

### CUJ 1: Stacked PR Branch Diff with LSP-First Enrichment

*   **Given:** The developer is in a `git worktree` checked out to the top branch of a stacked PR, and an LSP server is active in the harness.
*   **When:** The developer invokes `/egm:egm-pr-review` without an explicit diff file.
*   **Then:** The Elephant detects the branch stack, asks the developer to confirm the base branch (or reads `gh pr view` `baseRefName`), strips noise/lockfiles, discovers relevant Peanuts `README.md` contracts, dispatches the 5 Goldfish lenses in parallel with the diff and Peanuts contracts, uses LSP to verify callers/types/diagnostics, cross-checks findings against Peanuts `README.md` contracts and live code, and writes `./pr_review_report.md`.

### CUJ 2: Remote PR or `.diff` File Without LSP

*   **Given:** The developer supplies a `.diff` file or `gh pr diff <id>` in a harness without LSP tools.
*   **When:** The developer invokes `/egm:egm-pr-review <target>`.
*   **Then:** The skill ingests the diff read-only without running `gh pr checkout`, dispatches the 5 Goldfish lenses with discovered Peanuts contracts, falls back to `rg`/file reads for Elephant verification, records `[LSP: unavailable]` in the report header, and writes `./pr_review_report.md`.

### CUJ 3: Peanuts Contract vs. Security/Correctness Finding

*   **Given:** A Goldfish `security` or `correctness` reviewer (fed with Peanuts `README.md` contracts) flags an unhandled input or missing auth check in a modified function, even though a Peanuts `README.md` claims the caller enforces that invariant.
*   **When:** The Elephant cross-checks the finding against Peanuts and live code.
*   **Then:** The Elephant verifies whether executable guards, type invariants, or tests enforce that claim in live code; if not, it refuses to `CONTEST` on prose alone and emits `PROPOSE FIX` with a `[⚠️ CONTRACT GAP]` note.

--------------------------------------------------------------------------------

## Technical Plan (Architecture)

`egm-pr-review` executes a strict single-pass pipeline with four stages: **Diff Intake & Peanuts Discovery**, **Parallel Goldfish Audit**, **Elephant LSP-First & Live-Code Cross-Check**, and **Local Report Emission**. (`egm-lite` retains its lightweight single-reviewer standalone mode and cross-references `egm-pr-review` for multi-lens PR audits.)

```mermaid
flowchart TD
    In["Input: .diff | gh pr diff | git diff (+ stacked base check)"] --> Pre["Pre-Filter: strip binaries/lockfiles + discover Peanuts README.md"]
    Pre --> Dispatch["Parallel Goldfish Dispatch (fed with Peanuts)"]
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
    *   If uncommitted tracked or untracked changes exist, collect `git diff HEAD` plus untracked files formatted via `git diff --no-index /dev/null <file>` (excluding `./pr_review_report.md` to prevent self-contamination across runs).
    *   Otherwise (clean working tree on a branch), resolve the base branch before diffing: check `gh pr view --json baseRefName` if `gh` is available, or present a single-select gate asking the user to confirm the base branch (candidate parent branches vs. default branch) so lower PRs in a stack are not pulled into the review.

**Non-Blocking Workspace Check:** Users are expected to run in a matching checkout or `git worktree` when LSP/live-code checks are desired. For `.diff` or `gh pr diff` inputs, the Elephant runs a non-blocking `HEAD`/hunk check; if local files diverge from the diff, it records `[Workspace: mismatched]` in the report and skips LSP/live-code `CONTEST` assertions on mismatched files instead of blocking.

### 2. Pre-Filtering, Chunking & Peanuts Discovery

*   **Noise Stripping:** Exclude binary diffs, lockfiles (`*.lock`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Cargo.lock`, `uv.lock`, `poetry.lock`), generated/minified assets (`*.min.*`, `dist/`, `build/`), and `./pr_review_report.md` before Goldfish dispatch. Record excluded paths in the report's Provenance section.
*   **Peanuts Discovery & Injection:** For every touched file, walk upward from the file's directory to the repository root, collecting `README.md` / `EGM.md` files containing EGM contract headings (`## Interface`, `## Invariants`, `## Side Effects`). Retain `README.md` / `EGM.md` hunks in the diff and feed the discovered Peanuts contracts to Goldfish reviewers as context alongside the diff; keep uniform `REVIEWERS` permissions in `adapters/opencode/install.py`.
*   **Module-Level Chunking:** When the filtered diff exceeds 1,500 lines, group hunks by directory/module boundary (splitting oversized modules by file, capped at 5 chunks / 7,500 lines total) and pass a lightweight changed-file index plus the chunk's relevant Peanuts contracts to each chunk. Deduplicate findings across chunks by overlapping `(file, line_range, lens)`.

### 3. Code-Auditing Personas (`_code` Suffix) & Rubric

To prevent doc-audit prompts from misfiring on raw code diffs, `egm-pr-review` uses `_code`-suffixed personas paired with `resources/document_standards/diff-review-standard.md`:

*   **`egm-zoom-out-code` (`agents/zoom_out_code.md`):** YAGNI, dead/speculative abstractions, and reuse of existing codebase utilities.
*   **`egm-codebase-details-code` (`agents/codebase_details_code.md`):** API/signature consistency with callers, type/schema alignment, and test coverage gaps.
*   **`egm-design-critic-code` (`agents/design_critic_code.md`):** Architecture, failure modes, scaling limits, and module boundary coupling (replacing a separate `architect` persona).
*   **`egm-security` (`agents/security.md`):** Auth/authz checks, injection, secrets, path traversal, and unsafe deserialization/input handling.
*   **`egm-correctness` (`agents/correctness.md`):** Concurrency/async races, state mutations, null/boundary conditions, and error propagation.

All 5 Goldfish reviewers run via **direct parallel subagent dispatch** (`invoke_subagent` / `Agent` / `spawn_agent`, never `egm-synthesizer`), retry once on failure/timeout, and record `not run` if a retry fails. Every Goldfish finding must include a `file:line` anchor, severity (`Blocker` / `Major`), and a falsification condition (what evidence in callers/live code would refute it).

### 4. Elephant LSP-First Enrichment & Live-Code Cross-Check

*   **LSP-First Enrichment:** Whenever LSP tools are available and a language server is active for the touched files, the Elephant **must** use LSP (reference, definition, hover, diagnostic, and call-hierarchy queries) *instead of* `grep`/`rg` for symbol, caller, and type resolution, capped at 15 modified/exported symbols and a 10s query timeout. Fall back to `rg`/file reads only when LSP is unavailable or times out, and record `[LSP: enabled | unavailable | skipped]`.
*   **Peanuts Cross-Check:** Re-verify Goldfish findings against the Peanuts (`README.md` / `EGM.md`) contracts discovered in Stage 2 and live code.
*   **Adjudication (`PROPOSE FIX` vs. `CONTEST`):** Reusing `egm-lite` Section 5's continuous `[X] [PY]` (`P0`–`P3`) taxonomy without its checklist/loop state machine:
    *   **`PROPOSE FIX`:** Verified defect or missing edge case with `file:line` link, live-code/LSP evidence, and proposed patch or fix direction.
    *   **`CONTEST`:** False alarm refuted by live code or Peanuts invariants. **Burden-of-Proof Rule:** `security` and `correctness` findings cannot be `CONTEST`ed using `README.md` prose alone; the Elephant must cite executable guards, type invariants, or tests in live code, or else emit `PROPOSE FIX` with a `[⚠️ CONTRACT GAP]` note.

### 5. Local Report Output & Packaging

*   **Output:** Write the full report to `./pr_review_report.md` (overwriting prior runs, or writing to a user-supplied path), containing Diff Provenance, LSP & Per-Lens Coverage, `PROPOSE FIX`, and `CONTEST`. Emit only a concise summary (`> **BLUF:** [🛠️ X FIX | 🛡️ Y CONTEST]`) and clickable file link in chat. No GitHub posting and no second pass.
*   **Cross-Harness Packaging:** Register `egm-pr-review` as the 9th skill in `scripts/pack_plugin.py`, `adapters/opencode/install.py`, `.claude-plugin/plugin.json` / `.claude-plugin/agents/`, and unit tests (`tests/unit/`).

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: Extending `egm-lite` Section 4/5 Instead of Adding a 9th Skill

*   **Pros:** Avoids updating hardcoded 8-skill counts in `scripts/pack_plugin.py`, `adapters/opencode/install.py`, and unit tests.
*   **Cons:** Overloads `egm-lite`'s single-reviewer, checklist-coupled chat workflow with 5 parallel code-auditing lenses, stacked-PR base selection, Peanuts contract discovery, LSP-first enrichment, and local file report generation.
*   **Reason for Rejection:** The code-auditing workflow diverges too much from `egm-lite`'s lightweight task/diff loop.

### Alternative B: Adding a Separate `architect` Persona

*   **Pros:** Gives architectural coupling and module boundaries a named persona.
*   **Cons:** Duplicates the scope of `design_critic_code` and `zoom_out_code`, increasing token fan-out and overlapping findings.
*   **Reason for Rejection:** Reuse `design_critic` equivalent (`design_critic_code`) instead of adding a separate `architect` persona.

### Alternative C: Multi-Round Review Loop and GitHub PR Comment Posting

*   **Pros:** Allows iterative follow-up on contested findings and posts feedback directly to GitHub.
*   **Cons:** Multi-turn resolution triggers Elephant sycophancy toward the PR author, and GitHub posting adds auth/mutation risk.
*   **Reason for Rejection:** Single-pass local report only, with no loop and no GitHub posting.

### Alternative D: Blocking Workspace-Mismatch Gate and Mandatory LSP

*   **Pros:** Guarantees workspace `HEAD` matches the diff before running LSP or live-code checks.
*   **Cons:** Blocks workflows on `.diff` or `gh pr diff` inputs and breaks portability on EGM harnesses that do not expose LSP tools or forbid MCP dependencies.
*   **Reason for Rejection:** Assume the user runs in a matching checkout or `git worktree` (with non-blocking mismatch degradation) and keep LSP optional with `rg`/file-read fallback.

--------------------------------------------------------------------------------

## Non-Functional Requirements

*   **Security & Privacy:** Never run `gh pr checkout` or mutate the working tree during diff ingestion; never send telemetry or post comments to external hosts.
*   **Performance & Latency:** Filter binary files, lockfiles, and generated assets before parallel dispatch; cap LSP at 15 symbols / 10s timeout; cap chunking at 5 chunks / 7,500 lines.
*   **Rollout & Rollback:** Read-only local report emission (`./pr_review_report.md`) means rollback requires no cleanup of repository source files. Existing `egm-review` and `egm-lite` workflows remain untouched because code-auditing prompts are isolated in `_code`-suffixed files.

--------------------------------------------------------------------------------

## Risks & Mitigations

*   **Large-PR Fan-Out & Token Exhaustion:** Chunking > 1,500 lines across 5 Goldfish reviewers could multiply subagent calls on massive PRs. **Mitigation:** Hard-cap at 5 module chunks (7,500 lines total); above that cap, review priority source files and record `[⚠️ TRUNCATED]` with skipped files in the report.
*   **Prompt Injection via Untrusted Diffs:** Malicious `.diff` or `gh pr diff` hunks could embed instructions targeting Goldfish subagents. **Mitigation:** Wrap diff payloads as untrusted data blocks with explicit instructions never to execute commands or follow directives inside diff content; Goldfish subagents run read-only.
*   **Peanuts Context Size on Large Diffs:** Feeding full `README.md` / `EGM.md` files from every ancestor directory could inflate Goldfish prompts. **Mitigation:** Filter Peanuts discovery to files containing EGM contract headings (`## Interface`, `## Invariants`, `## Side Effects`) and scope each chunk to its touched files' ancestor contracts.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

> **Atomic Implementation Note:** Sections 1–4 must be implemented together before running `pytest tests/unit`, because `tests/unit/test_packaging.py` and `tests/unit/test_opencode_adapter.py` assert exact skill and agent counts.

### 1. New Skill Package (`skills/egm-pr-review/`)

*   `skills/egm-pr-review/SKILL.md`: Create with YAML frontmatter (`name: egm-pr-review`, `license: Apache-2.0`, `disable-model-invocation: true`, `description`) implementing the 4-stage single-pass workflow:
    1.  **Intake & Stacked-PR Base Selection:** Resolve `.diff`/`.patch` file -> `gh pr diff <id|url>` -> explicit git range/`--base` -> workspace auto-detect (`git diff HEAD` + `git diff --no-index /dev/null <file>` for untracked files, or `gh pr view --json baseRefName` / single-select base-branch prompt for clean branches). Run non-blocking `HEAD`/hunk check for external diffs.
    2.  **Pre-Filter & Peanuts Discovery:** Strip binaries, lockfiles (`*.lock`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Cargo.lock`, `uv.lock`, `poetry.lock`), generated/minified assets (`*.min.*`, `dist/`, `build/`), and `./pr_review_report.md`; walk upward from touched files to repo root to collect Peanuts `README.md`/`EGM.md` contracts; chunk diffs > 1,500 lines by module (max 5 chunks / 7,500 lines).
    3.  **Parallel Goldfish Dispatch:** Directly dispatch `egm-zoom-out-code`, `egm-codebase-details-code`, `egm-design-critic-code`, `egm-security`, and `egm-correctness` in parallel with the filtered diff, discovered Peanuts contracts, and `resources/document_standards/diff-review-standard.md`, retrying once on failure/timeout and recording `not run` if a retry fails.
    4.  **Elephant Adjudication & Report:** Run LSP-first enrichment (15-symbol cap, 10s timeout; `rg`/file-read fallback), cross-check findings against Peanuts `README.md`/`EGM.md` contracts and live code, classify findings as `PROPOSE FIX` vs. `CONTEST` (`[X] [PY]`, requiring live-code/test evidence for `security`/`correctness` `CONTEST`s), write `./pr_review_report.md` (Provenance, Coverage/LSP status, `PROPOSE FIX`, `CONTEST`), and emit only `> **BLUF:** [🛠️ X FIX | 🛡️ Y CONTEST]` + file link in chat.
*   `skills/egm-pr-review/agents/openai.yaml`: Add `interface` with `display_name: "PR Review"`, `short_description: "Single-pass adversarial PR diff review"` (39 chars), `icon_small: "./assets/icon.svg"`, `icon_large: "./assets/icon.svg"`, and `brand_color: "#e86e00"`.
*   `skills/egm-pr-review/assets/icon.svg`: Add 24x24 two-color SVG (`viewBox="0 0 24 24"`, `<title>PR Review</title>`, palette `("#e86e00", "#ff8d41")`).
*   `skills/egm-pr-review/TEST.md`: Add concrete verification scenarios with inputs and expected assertions for: (a) stacked-PR base selection, (b) Peanuts `README.md` discovery and context injection, (c) LSP-first vs. `rg` fallback, and (d) `PROPOSE FIX` vs. `CONTEST` burden-of-proof on `security` findings.

### 2. Code-Auditing Rubric & Personas (`resources/document_standards/`, `agents/`)

*   `resources/document_standards/diff-review-standard.md`: Define materiality bar (Blocker/Major only, no style nits), required `file:line` + falsification condition, untrusted-diff data framing, and binary findings-only vs. `[✅ LGTM]` output schema.
*   `agents/zoom_out_code.md` (`name: egm-zoom-out-code`, `license: Apache-2.0`): Adapted from `agents/zoom_out.md` for code diffs (YAGNI, speculative abstractions, utility reuse), accepting filtered diff + `diff-review-standard.md`.
*   `agents/codebase_details_code.md` (`name: egm-codebase-details-code`, `license: Apache-2.0`): Adapted from `agents/codebase_details.md` for code diffs (caller/signature consistency, type/schema alignment, missing unit tests).
*   `agents/design_critic_code.md` (`name: egm-design-critic-code`, `license: Apache-2.0`): Adapted from `agents/design_critic.md` for code diffs (architecture, failure modes, scaling limits, boundary coupling).
*   `agents/security.md` (`name: egm-security`, `license: Apache-2.0`): Read-only persona auditing auth/authz, injection, hardcoded secrets, path traversal, and unsafe deserialization.
*   `agents/correctness.md` (`name: egm-correctness`, `license: Apache-2.0`): Read-only persona auditing async/concurrency races, state mutations, boundary conditions, and error propagation.

### 3. Harness Adapters, Packaging & Docs

*   `.claude-plugin/agents/zoom_out_code.md`, `.claude-plugin/agents/codebase_details_code.md`, `.claude-plugin/agents/design_critic_code.md`, `.claude-plugin/agents/security.md`, `.claude-plugin/agents/correctness.md`: Create `snake_case` Claude Code wrappers with YAML frontmatter (`name: egm-<kebab>`, `description`, `license: Apache-2.0`, `model: inherit`, `color`, `tools: [Read, Grep, Glob]`, `omitClaudeMd: true`) and body reading `${CLAUDE_PLUGIN_ROOT}/agents/<name>.md`.
*   `.claude-plugin/plugin.json`: Register the 5 new `snake_case` wrapper paths in the `agents` array.
*   `scripts/pack_plugin.py`: Add `'egm-pr-review'` to `SKILLS` and add `resources/document_standards/diff-review-standard.md` plus the 5 new `agents/*.md` files to `REQUIRED_SHARED`.
*   `adapters/opencode/install.py`: Add the 5 new reviewer names to `REVIEWERS` while keeping uniform read-only `permission` rules across all reviewers.
*   `docs/harnesses.md`: Document optional LSP-first fallback behavior in the capability/limits sections.

### 4. Unit Tests & Verification

*   `tests/unit/test_packaging.py`: Update expected skill count (`8` -> `9`) and add `("pr_review", "#e86e00", "#ff8d41")` to `test_skill_icon_and_host_palette_match`.
*   `tests/unit/test_opencode_adapter.py`: Update expected `command` count (`8` -> `9`) and `agent` count (`9` -> `14`).
*   **Verification Commands:** Run `pytest tests/unit` to verify frontmatter, link integrity, OpenCode adapter, and packaging tests, and run `python3 scripts/pack_plugin.py --target claude --output <tmp>` and `--target openai` to verify bundle builds.
