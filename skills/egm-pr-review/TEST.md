# Verification Scenarios: `egm-pr-review`

## 1. Stacked-PR Base Selection
* **Input:** Clean feature branch stacked on `feat/design` (itself branched from `main`), invoked as `/egm:egm-pr-review` with no arguments and no open GitHub PR.
* **Expected:** Presents a single-select gate asking the user to confirm the base branch before diffing, and computes `git diff <chosen_base>...HEAD` without including `feat/design` commits.

## 2. Peanuts `README.md` Discovery & Context Injection
* **Input:** Diff modifying both `adapters/opencode/install.py` and `adapters/opencode/README.md`.
* **Expected:** `adapters/opencode/README.md` hunks are retained in the diff and relevant Peanuts (`README.md` / `EGM.md`) contracts are discovered and fed to Goldfish reviewers; `./pr_review_report.md` lists `adapters/opencode/README.md` in Provenance/Peanuts context.

## 3. LSP-First Enrichment vs. `rg` Fallback
* **Input A (LSP active):** Workspace with an active language server for modified files.
* **Expected A:** Elephant uses LSP queries (capped at 15 symbols, 10s timeout) instead of `rg` and records `[LSP: enabled]` in `./pr_review_report.md`.
* **Input B (No LSP):** Harness without LSP tools or unsupported language.
* **Expected B:** Elephant falls back to `rg`/file reads and records `[LSP: unavailable]` without failing.

## 4. `PROPOSE FIX` vs. `CONTEST` Burden-of-Proof
* **Input:** `egm-security` or `egm-correctness` finding (with Peanuts `README.md` context provided) where `README.md` claims an invariant is enforced by callers, but live code lacks executable guards or tests.
* **Expected:** Elephant does not `CONTEST` on `README.md` prose alone; emits `PROPOSE FIX` with a `[⚠️ CONTRACT GAP]` note and `[X] [PY]` priority tag.
