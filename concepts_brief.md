# Adversarial Pull Request Review Skill

* **Author:** SaasSquash
* **Date:** 2026-11-27

## Overview

A dedicated single-pass adversarial code-auditing skill (`egm-pr-review`) using the Elephant-Goldfish Model (EGM) to review pull requests and local diffs (`git diff`, `gh pr diff`, or `.diff` files). Fresh-context Goldfish reviewers audit code diffs across code-adapted lenses (`zoom_out_code`, `codebase_details_code`, `design_critic_code`, `security`, `correctness`) without seeing Peanuts (`README.md`) contracts, while the Elephant cross-checks findings against Peanuts contracts and live code (with optional LSP enrichment) to produce a local `PROPOSE FIX` vs. `CONTEST` report without posting to GitHub or running a multi-round loop.

## Analysis

Seven independent Goldfish brainstorm lenses surfaced five core design constraints and structural risks, resolved as follows:

1. **Dedicated 9th Skill vs. `egm-lite` (`zoom_out`, `codebase_details`, `structural`):**
   * `skills/egm-lite/SKILL.md` (Section 4/5) handles lightweight single-reviewer diff checks in chat. Because full adversarial code auditing requires a parallel multi-lens swarm, optional LSP enrichment, Peanuts blinding/cross-checking, and a local report artifact, this is a **dedicated 9th skill** rather than an overload of `egm-lite`.
   * Adding a 9th skill and code-auditing personas requires synchronized updates to `scripts/pack_plugin.py` (`SKILLS`, `REQUIRED_SHARED`), `adapters/opencode/install.py` (`REVIEWERS`), `.claude-plugin/plugin.json` / `.claude-plugin/agents/`, and unit tests (`tests/unit/test_packaging.py`, `tests/unit/test_opencode_adapter.py`).

2. **Code-Adapted Personas with `_code` Suffix (`codebase_details`, `zoom_out`, `structural`, `inventive_catalyst`):**
   * Existing `agents/zoom_out.md`, `agents/codebase_details.md`, and `agents/design_critic.md` target Markdown design documents and misfire on raw code diffs (e.g., flagging code as "weeds" or checking for missing doc sections).
   * **Resolution:** Remove the redundant `architect` lens and reuse `design_critic` as the architecture/design lens for code. Adapt existing personas for code auditing using an explicit **`_code` suffix** (`zoom_out_code`, `codebase_details_code`, `design_critic_code`) paired with `security` and `correctness` lenses and a code-diff standard (`resources/document_standards/diff-review-standard.md`), preventing misfires against existing doc-audit skills.

3. **Workspace / Worktree Assumption & LSP-First Enrichment (`design_critic`, `implementation_readiness`, `structural`):**
   * The skill assumes the active workspace matches the PR/diff under review (for example, the user checks out the PR in a `git worktree`), so LSP and live-code checks run directly without a blocking workspace-mismatch gate.
   * **LSP-First Enrichment:** Whenever LSP tools are available and a language server is active for the touched files, the Elephant **must** use LSP (`lsp_find_references`, `lsp_goto_definition`, `lsp_hover`, `lsp_diagnostics`, `lsp_call_hierarchy`) *instead of* `grep`/`rg` for symbol, caller, and type resolution (bounded by symbol cap and timeout). Fall back to `rg`/file reads only when LSP is unavailable or times out, and record `[LSP: enabled | unavailable | skipped]` in the local report.

4. **Peanuts Blinding vs. Authority Bias (`design_critic`, `inventive_catalyst`, `structural`, `comprehension`):**
   * Strip `README.md` hunks from Goldfish diff payloads and supply an isolated diff + caller-context packet.
   * Enforce strict **Burden-of-Proof Rules for `CONTEST`**: `security` and `correctness` findings cannot be `CONTEST`ed using `README.md` prose alone—the Elephant must cite executable guards, type invariants, or tests in live code, or emit `[⚠️ CONTRACT GAP]` / `PROPOSE FIX`.

5. **Diff Intake, Stacked PR Base Selection, and Noise Filtering (`design_critic`, `implementation_readiness`, `comprehension`):**
   * **Input Precedence:** (1) Explicit `.diff`/`.patch` file; (2) Explicit PR ID/URL via `gh pr diff <id|url>`; (3) Explicit git range or `--base <branch>`; (4) Auto-detect on current workspace: if uncommitted changes exist, diff working tree + untracked files; otherwise diff current branch against a base branch.
   * **Stacked PR Base Selection:** When diffing a branch without an explicit base/PR, auto-detecting `main` alone pulls in lower PRs of a stack. The skill should check for an open PR's `baseRefName` (if `gh` is available) or prompt the user to confirm/select the base branch (e.g., parent branch in a stack vs. default branch) before computing `git diff <base>...HEAD`.
   * **Noise & Blinding Pre-Filter:** Strip binary files, lockfiles, and generated/minified assets before Goldfish dispatch (recording skipped paths in the report), and strip `README.md` hunks from Goldfish payloads for Peanuts blinding.
   * **Token Fan-Out & Coverage Accounting:** Apply module-level chunking above a line/byte threshold, require falsification anchors per Goldfish finding, and record diff source/base ref and per-lens status (`completed` vs. `not run`) in the local report.

## Goals vs. Non-Goals

* **In-Scope Goals:**
  * Dedicated 9th EGM skill (`egm-pr-review`) for single-pass adversarial code-diff auditing.
  * Ingest code diffs from `git diff`, `gh pr diff`, or `.diff` files without mutating the working tree.
  * Run parallel Goldfish lenses (`zoom_out_code`, `codebase_details_code`, `design_critic_code`, `security`, `correctness`) blinded to Peanuts (`README.md`) contracts.
  * Cross-check Goldfish findings on the Elephant side against Peanuts (`README.md`) contracts and live code (with optional LSP enrichment).
  * Output a local `PROPOSE FIX` vs. `CONTEST` report (using `[X] [PY]` priority indexing) with diff provenance, LSP status, and per-lens coverage accounting.
* **Out-of-Scope Non-Goals:**
  * Multi-round review loops or automated code edits (strictly single-pass to prevent Elephant sycophancy).
  * Posting review comments or statuses to GitHub.
  * Requiring LSP or MCP servers as a hard dependency.
  * Blocking on a workspace-mismatch gate (users are expected to run in a matching checkout/worktree when LSP/live-code checks are desired).

## Alternatives Weighed

* **Extending `egm-lite` instead of adding a 9th skill:** Rejected by author: the code-auditing workflow (multi-lens swarm, `_code` personas, optional LSP, Peanuts cross-checking, local report) diverges too much from `egm-lite`.
* **Adding a separate `architect` persona:** Rejected by author: reuse `design_critic` equivalent (`design_critic_code`) instead.
* **Blocking workspace-mismatch gate:** Rejected by author: assume the user runs in a matching workspace/worktree so LSP and live-code checks remain possible without extra gating.
* **Multi-round loop (`egm-review-loop` style) & GitHub posting:** Rejected by author: single-pass local report only.

## Key Decisions & Staging for Next Steps

* **Skill & Packaging:** New 9th skill (`skills/egm-pr-review/`), updating `scripts/pack_plugin.py`, `adapters/opencode/install.py`, `.claude-plugin/`, and `tests/unit/`.
* **Diff Intake:** Explicit `.diff` / `gh pr diff` / git range, or workspace auto-detect with explicit base-branch confirmation for stacked PRs; pre-filter lockfiles/binaries and strip `README.md` hunks from Goldfish payloads.
* **Personas:** `_code`-suffixed adaptations (`zoom_out_code`, `codebase_details_code`, `design_critic_code`) plus `security` and `correctness` to avoid misfiring doc-audit prompts.
* **Execution:** Single-pass parallel Goldfish dispatch (blinded to `README.md`) -> Elephant cross-check against Peanuts & live code (+ optional LSP) -> local `PROPOSE FIX` vs. `CONTEST` report.
