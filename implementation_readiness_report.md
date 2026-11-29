# Stage 9: Implementation Readiness Report

* **Target:** `docs/designs/pr_review.md` (`DetailedRange: 163..197`)
* **Reviewers:** `egm-implementation-readiness`, `egm-codebase-details`, `egm-style`

---

## `egm-implementation-readiness` Findings

1. **Severity**: Blocker
   **Affected Scope**: Section 1 (`skills/egm-pr-review/SKILL.md`, Lines 167–171)
   **Finding & Guidance**: Multiple design and behavioral decisions are left to the implementer across all 4 workflow stages:
   - *Stage 1 (Line 168)*: Does not specify argument disambiguation rules (`.diff`/`.patch` vs. `<id|url>` vs. git range/`--base`), how untracked files are formatted into the diff (e.g., `git diff --no-index /dev/null <file>`) and whether they undergo pre-filtering, which candidate branches appear in the clean-branch single-select prompt, or non-interactive/unauthenticated `gh` fallback behavior.
   - *Stage 2 (Line 169)*: Does not provide the exact filename/glob list for "lockfiles" and "generated/minified assets", whether `README.md`/`EGM.md` matching is case-sensitive and includes nested subdirectories, or the exact chunking algorithm for diffs > 1,500 lines (including how to handle a single file/directory exceeding 1,500 lines and whether chunks spawn separate Goldfish invocations).
   - *Stage 3 (Line 170)*: Explicitly leaves the dispatch mechanism undecided (`"(via egm-synthesizer or direct subagent dispatch)"`), omits the exact input payload structure passed to each Goldfish, and does not define what constitutes a failure or timeout before retrying once.
   - *Stage 4 (Line 171)*: Omits the LSP timeout threshold for `rg` fallback, the upward-walk stopping boundary (e.g., repo root) and conflict handling for `README.md`/`EGM.md`, the exact meaning/syntax of `[X] [PY]`, the markdown schema and overwrite behavior for `./pr_review_report.md`, and the BLUF chat summary format.
   *Guidance*: Pre-determine and document these exact rules, globs, payload schemas, thresholds, and output templates in the plan.

2. **Severity**: Blocker
   **Affected Scope**: Section 2 (`resources/document_standards/diff-review-standard.md`, `agents/*.md`, Lines 178–183)
   **Finding & Guidance**:
   - *`diff-review-standard.md` (Line 178)*: Omits concrete materiality threshold definitions, severity tiers, the exact definition/format of "falsification anchors", and the required finding output schema.
   - *5 Persona Files (Lines 179–183)*: Provide only one-line topic summaries without specifying YAML frontmatter fields (`name`, `description`, `license`), input contract, or output format. In particular, `agents/security.md` and `agents/correctness.md` are net-new personas with no existing base persona to adapt from.
   *Guidance*: Specify the exact finding schema and severity tiers for `diff-review-standard.md`, plus the frontmatter, input contract, and output format for all 5 persona files.

3. **Severity**: Major
   **Affected Scope**: Section 3 (`adapters/opencode/install.py`, Line 190)
   **Finding & Guidance**: `"configure read-only subagent permissions (denying README.md/EGM.md reads for blinded code-review subagents where supported)"` leaves the implementation details unspecified. It does not name the exact dict/function in `adapters/opencode/install.py` to modify, the exact OpenCode permission keys and glob patterns for denying `README.md`/`EGM.md`, or the exact behavior when read-denial is not supported.
   *Guidance*: Specify the exact permission schema/keys and code changes required in `adapters/opencode/install.py`.

4. **Severity**: Major
   **Affected Scope**: Section 4 (`Unit Tests & Verification`, Lines 193–197) & `skills/egm-pr-review/TEST.md` (Line 174)
   **Finding & Guidance**: The Test Plan only updates existing count and icon assertions in `tests/unit/test_packaging.py` and `tests/unit/test_opencode_adapter.py`. It does not specify new unit test cases (happy path and edge cases) for the `adapters/opencode/install.py` read-only / `README.md`/`EGM.md` deny-rule generation, nor concrete expected pass/fail assertions for the scenarios in `skills/egm-pr-review/TEST.md`.
   *Guidance*: Add explicit unit test cases for the new OpenCode adapter permission logic and concrete assertions for `TEST.md`.

5. **Severity**: Major
   **Affected Scope**: Overall Structure (Lines 163–197, Phasing & Checkpoints)
   **Finding & Guidance**: Sections 1–4 do not leave the codebase in a stable, buildable, and testable state at each boundary. Section 1 (`SKILL.md`) references personas/standards created in Section 2, and Section 3 updates `SKILLS` and `REVIEWERS` while Section 4 updates the corresponding unit-test counts (`8` -> `9`, `9` -> `14`), meaning `pytest tests/unit` fails after Sections 1 and 3 until Section 4 is applied.
   *Guidance*: Either explicitly mark Sections 1–4 as a single atomic implementation phase or define incremental checkpoints where tests remain green after each phase.

6. **Severity**: Nit
   **Affected Scope**: Lines 172–173 (`openai.yaml`, `icon.svg`) & Line 191 (`docs/harnesses.md`)
   **Finding & Guidance**:
   - Lines 172–173 omit the exact `display_name`, 25–64 char `short_description` text, and SVG icon motif/colors.
   - Line 191 summarizes `docs/harnesses.md` updates without naming the target sections or table columns to modify.
   *Guidance*: Provide the exact metadata strings and target `docs/harnesses.md` section names.

---

## `egm-codebase-details` Findings

1. **Severity**: Blocker
   **Affected Scope**: `docs/designs/pr_review.md:187`, `.claude-plugin/plugin.json:18-29`, `.claude-plugin/agents/codebase_details.md:1-17`
   **Discrepancy Description & Rationale**: Line 187 specifies creating `.claude-plugin/agents/egm-zoom-out-code.md`, `egm-codebase-details-code.md`, `egm-design-critic-code.md`, `egm-security.md`, and `egm-correctness.md`. Every existing wrapper in `.claude-plugin/agents/` (registered in `.claude-plugin/plugin.json:18-29`) uses `snake_case` without the `egm-` prefix, matching `agents/<name>.md` (e.g., `.claude-plugin/agents/codebase_details.md`, `zoom_out.md`, `design_critic.md`), while setting `name: egm-<kebab-case>` in YAML frontmatter. Line 187 also omits required wrapper frontmatter (`name`, `description`, `license: Apache-2.0`, `model: inherit`, `color`) and the body contract instructing the agent to read `${CLAUDE_PLUGIN_ROOT}/agents/<name>.md`.

2. **Severity**: Major
   **Affected Scope**: `docs/designs/pr_review.md:190,196`, `adapters/opencode/install.py:63-79`, `tests/unit/test_opencode_adapter.py:52-70,163-183`
   **Discrepancy Description & Rationale**: Line 190 plans to deny `README.md`/`EGM.md` reads for blinded code-review subagents in `adapters/opencode/install.py`, while line 196 only plans to update `command` (`8 -> 9`) and `agent` (`9 -> 14`) counts in `tests/unit/test_opencode_adapter.py`. However, `test_install_preserves_resources_and_native_contract` (`tests/unit/test_opencode_adapter.py:52-70`) loops over all `ADAPTER["REVIEWERS"]` and asserts exact equality on `agent["permission"]` and `list(agent["permission"]["read"].items())`. Adding `README.md`/`EGM.md` deny rules without updating those assertions (and verifying `test_required_reads_pass_env_rules` at lines 163–183) will break the test suite. Additionally, line 190 leaves the exact OpenCode `read` glob patterns (where `*` spans `/` per `v1_match` at line 149) unspecified, violating the Zero-Decision Rule.

3. **Severity**: Major
   **Affected Scope**: `docs/designs/pr_review.md:172-173,195`, `tests/unit/test_packaging.py:102-125`, `skills/egm-review/agents/openai.yaml:1-6`
   **Discrepancy Description & Rationale**:
   1. Line 195 says to add `egm-pr-review` to `test_skill_icon_and_host_palette_match`, but the parametrized list in `tests/unit/test_packaging.py:102-111` takes `snake_case` names without the `egm-` prefix (`"pr_review"`, since line 113 constructs `f"egm-{skill.replace('_', '-')}"`) along with explicit `(base, facet)` hex colors.
   2. Lines 172–173 and 195 do not specify which palette (`("#e86e00", "#ff8d41")` vs. `("#1b6ef3", "#7cacf8")` vs. `("#1b6ef3", "#e86e00")`) `egm-pr-review` uses, and line 172 omits `interface.brand_color` (and exact `icon_small`/`icon_large` paths `./assets/icon.svg`) from `openai.yaml`, which `test_skill_icon_and_host_palette_match` asserts at line 115.

4. **Severity**: Major
   **Affected Scope**: `docs/designs/pr_review.md:170-171`, `agents/synthesizer.md:36-66`
   **Discrepancy Description & Rationale**: Line 170 allows dispatching the 5 code-review Goldfish "via `egm-synthesizer` or direct subagent dispatch", and `agents/synthesizer.md` is not listed in the files to modify. In `Mode: REVIEW`, `agents/synthesizer.md:42-66` aggregates findings into `goldfish_review_report.md` and returns only severity counts and a file link—not the raw findings with `file:line` and falsification anchors required by Stage 4 Elephant adjudication (`PROPOSE FIX` vs. `CONTEST` and LSP enrichment in line 171). Either `egm-synthesizer` must be excluded from `egm-pr-review` (direct dispatch only) or `agents/synthesizer.md` must be added to the Target Scope with an explicit raw-return mode.

5. **Severity**: Major
   **Affected Scope**: `docs/designs/pr_review.md:167-174,195-197`, `resources/document_standards/implementation-readiness-standard.md:12-37`
   **Discrepancy Description & Rationale**: Under the Zero-Decision Rule and Actionable Steps / Test Plan requirements of `implementation-readiness-standard.md`:
   * Line 171 (and line 158) requires bounded LSP queries per symbol and a timeout, but `DetailedRange` never specifies the numeric per-symbol query cap or timeout threshold.
   * Line 171 does not specify the exact section structure/format of `./pr_review_report.md`.
   * Line 167 omits required `SKILL.md` frontmatter (`disable-model-invocation: true`, `name: egm-pr-review`, `description`, `license: Apache-2.0` checked by `tests/unit/test_frontmatter.py`).
   * Line 174 describes `skills/egm-pr-review/TEST.md` at a high level without concrete test cases (inputs, expected outputs, and edge cases).

---

## `egm-style` Findings

1. **Severity**: Nit
   **Affected Scope**: Section `### 1. New Skill Package (skills/egm-pr-review/)`, Line 171
   **Style Rationale**: "BLUF summary" contains acronym redundancy ("Bottom Line Up Front summary") and uses an unexpanded acronym. Replace with "summary" or "Bottom-Line-Up-Front (BLUF) summary" / "concise summary".

2. **Severity**: Nit
   **Affected Scope**: Section `### 4. Unit Tests & Verification`, Line 197
   **Style Rationale**: Uncalibrated verification claim (`CALIBRATE`). Running `python3 scripts/pack_plugin.py --target claude --output <tmp>` and `--target openai` once per target verifies that the bundle builds succeed, not that they are *deterministic* (which requires comparing outputs or hashes across repeated runs). Narrow to "verify bundle builds" or specify a two-run comparison if determinism is tested.
