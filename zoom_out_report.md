# Stage 5: Initial Zoom Out Review Report

* **Target:** `docs/designs/pr_review.md`
* **Reviewers:** `egm-zoom-out`, `egm-inventive-catalyst`

---

## `egm-zoom-out` Findings

1. **Severity**: Major
   **Affected Scope**: `Technical Plan §3` (lines 100–110), `Detailed Implementation Plan §2–3` (lines 178–188)
   **Simplicity Rationale**: Proposes 5 brand-new `agents/*.md` files (`zoom_out_code`, `codebase_details_code`, `design_critic_code`, `security`, `correctness`) plus 5 `.claude-plugin/agents/*.md` wrappers and OpenCode registrations (`9 -> 14` agents). Existing personas (`agents/zoom_out.md`, `agents/codebase_details.md`, `agents/design_critic.md`) already dispatch on `Mode:` (`BRAINSTORM` vs. `REVIEW`). Duplicating three existing personas as `*_code.md` violates codebase reuse and creates parallel prompt maintenance. Moreover, running 5 separate subagents on every PR (with overlap across `codebase_details_code`, `design_critic_code`, and `correctness` on boundaries, error propagation, and failure modes) is heavy fan-out when `skills/egm-lite/SKILL.md` Section 4B already covers those dimensions in a compact 5-point rubric. Either add a `Mode: DIFF_REVIEW` branch to the existing 3 personas (and keep at most 1–2 genuinely distinct lenses like `security`/`correctness`), or consolidate into fewer code-auditing personas.

2. **Severity**: Major
   **Affected Scope**: `Technical Plan §2` (line 97), `Detailed Implementation Plan §3` (line 190)
   **Simplicity Rationale**: Proposes adding special-case tool-level `README.md` / `EGM.md` read-denial permissions in `adapters/opencode/install.py` specifically for the 5 new code-review subagents. Currently, `adapters/opencode/install.py` (lines 63–85) applies a single uniform `permission` dictionary across all `REVIEWERS`, and all other EGM Goldfish isolation (`egm-review`, `egm-review-loop`, `egm-brainstorm`) relies on prompt-level instructions plus controlled inputs. Adding per-reviewer read-deny rules for one experimental V1 adapter—while every primary harness (Claude Code, Codex, Antigravity) uses prompt-level blinding and diff-hunk stripping—is YAGNI and adds fragile glob-rule complexity to `install.py`.

3. **Severity**: Major
   **Affected Scope**: `Open Questions` (line 41), `Technical Plan §2` (line 98), `Non-Functional Requirements` (line 158), `Detailed Implementation Plan §1` (line 169)
   **Simplicity Rationale**: Introduces module-level diff chunking above `1,500 lines` with per-chunk parallel Goldfish passes (`5 × N` subagent invocations) and `(file, line_range, lens)` deduplication, while simultaneously leaving the chunking threshold open in Question 2. Per-chunk swarm fan-out is a premature optimization before single-pass diff review is tested on real PRs, multiplies token/latency cost, and uses a brittle deduplication key that fails whenever two chunks or lenses report slightly different line ranges for the same issue. Defer chunking until a proven context-limit failure occurs, or fall back to a simple warning/file-list cap.

4. **Severity**: Major
   **Affected Scope**: `The Problem` (line 18), `Open Questions` (line 42), `Technical Plan §4` (line 116), `Alternatives Considered` (lines 129–133)
   **Simplicity Rationale**: `skills/egm-lite/SKILL.md` (lines 48–50, 285–434) already implements standalone diff/PR review, untracked-file collection, the binary `[✅ LGTM]` vs. findings contract, `[X] [PY]` (`P0`–`P3`) indexing, `PROPOSE FIX` vs. `CONTEST` triage, and `> **BLUF:** [🛠️ X FIX | 🛡️ Y CONTEST]`. Leaving Open Question 3 unresolved creates two competing standalone diff-review entry points with duplicated output/triage specs. Either cross-reference/delegate standalone multi-lens PRs cleanly from `egm-lite` and share the triage format, or explicitly define why `egm-lite` retains standalone diff mode.

5. **Severity**: Nit
   **Affected Scope**: `Goals` (line 27), `Technical Plan §4` (line 114), `Detailed Implementation Plan §1` (line 171)
   **Simplicity Rationale**: Hardcodes specific MCP tool names (`lsp_find_references`, `lsp_goto_definition`, `lsp_hover`, `lsp_diagnostics`, `lsp_call_hierarchy`) in the portable skill architecture. Different harnesses expose different LSP tool names or none at all; specify the architectural capability (LSP reference, definition, hover, and diagnostic lookup when exposed by the harness) rather than tying the design doc to one LSP server's symbol names.

6. **Severity**: Nit
   **Affected Scope**: `Technical Plan §2` (line 96), `Detailed Implementation Plan §4` (lines 195–196)
   **Simplicity Rationale**: Drops into implementation-level weeds by enumerating specific lockfile filenames (`package-lock.json`, `yarn.lock`, etc.) and exact unit-test assertion counts (`8 -> 9`, `9 -> 14`) rather than keeping the design at the architectural/component level.

---

## `egm-inventive-catalyst` Findings

1. **Severity**: Major
   **Affected Scope**: `Alternatives Considered -> Alternative D: Blocking Workspace-Mismatch Gate and Mandatory LSP` and `Technical Plan -> 1. Diff Intake` / `4. Elephant LSP-First Enrichment & Peanuts Cross-Check` (also impacts `CUJ 2`)
   **False Compromise**: The design treats workspace-revision integrity and workflow flexibility as a binary choice: either enforce a blocking workspace-mismatch gate (which breaks `.diff` / `gh pr diff` workflows) or drop the check entirely and assume the user is in a matching checkout or `git worktree`. Without a mismatch check, running `egm-pr-review <pr-id>` or `egm-pr-review foo.diff` from a different branch (e.g., `main`) will silently run LSP and `rg`/file-read `CONTEST` checks against the wrong revision's code and Peanuts contracts.
   **Proposed Resolution**:
   * **Cheap Dispensables**: When reviewing a local git range or fetched PR commit that does not match `HEAD`, materialize an ephemeral, read-only detached `git worktree` (e.g., `git worktree add --detach`) for the target revision and remove it after the pass, avoiding both working-tree mutation (`gh pr checkout`) and user-blocking gates.
   * **Beforehand Cushioning**: When the target revision cannot be materialized locally (e.g., an arbitrary `.diff` file or unfetched remote PR), run a non-blocking hunk-context/OID check against `HEAD`. If a mismatch is detected, record `[Workspace: mismatched]` in the report header and cushion Elephant adjudication by disabling live-code/LSP `CONTEST`s on mismatched files (falling back to diff-only verification) instead of silently trusting stale workspace state.
