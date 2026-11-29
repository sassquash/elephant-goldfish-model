# OpenCode Adapter (`adapters/opencode`)

## Overview
Builds a self-contained OpenCode V1 bundle installation from the repository's skills, agents, resources, and docs, generating OpenCode configuration (`opencode.json`) and a SHA-256 installation manifest (`installation.json`).

## Interface
- `[install.py:ROOT]`: Module constant `Path(__file__).resolve().parents[2]` pointing to the repository root.
- `[install.py:HOST_VERSION]`: Module constant string `"1.18.29"`.
- `[install.py:REVIEWERS]`: Module constant tuple of 8 reviewer persona names (`"codebase_details"`, `"comprehension"`, `"design_critic"`, `"implementation_readiness"`, `"inventive_catalyst"`, `"structural"`, `"style"`, `"zoom_out"`).
- `[install.py:name]`: Function `name(path: Path) -> str` that extracts the canonical `egm-[a-z-]+` name from a file's YAML frontmatter.
- `[install.py:install]`: Function `install(destination: Path) -> Path` that creates a new OpenCode V1 bundle installation at `destination` and returns the path to `opencode.json`.
- `[install.py:destination]`: CLI `__main__` positional argument (`type=Path`) parsed via `argparse.ArgumentParser` and passed to `install()`.

## Invariants
- `[install.py:name]`: Requires frontmatter delimited by `"---"` containing a line matching `^name: (egm-[a-z-]+)$`; raises `ValueError` if missing.
- `[install.py:install]`: Refuses to overwrite an existing path or symlink at the expanded destination (raises `FileExistsError`).
- `[install.py:install]`: Rejects resolved destination paths containing `"\\"` or any character in `"*?[]{}!@`$\n\r"` with `ValueError`.
- `[install.py:install]`: Rejects resolved destination paths containing `".env."` (case-insensitive) with `ValueError`.
- `[install.py:install]`: Requires the resolved destination to be outside `ROOT` (raises `ValueError` if `destination.is_relative_to(ROOT)`).
- `[install.py:install]`: Configures each reviewer in `REVIEWERS` as a read-only `"subagent"` with `"*": "deny"`, `"grep": "deny"`, `"mcp:*": "deny"`, `"*.env"`/`"*.env.*": "deny"`, `"*.env.example": "allow"`, and `"external_directory"` limited to `"{bundle}/**"`.
- `[install.py:install]`: Configures the `"egm"` primary agent with `"*": "ask"`, `"skill"` limited to `"egm-*"`, `"task"` limited to the registered reviewer agent keys, `"*.env"`/`"*.env.*": "ask"`, `"*.env.example": "allow"`, and `"external_directory"` allowing `"{bundle}/**"`.

## Side Effects
- `[install.py:install]`: Creates `destination` (with parents), `destination/bundle`, and `destination/skills` directories on disk.
- `[install.py:install]`: Copies `skills`, `agents`, `resources`, and `docs` directories from `ROOT` into `destination/bundle` via `shutil.copytree`, and copies `plugin.json`, `LICENSE`, `README.md`, and `TESTING.md` via `shutil.copy2`.
- `[install.py:install]`: Creates directory symlinks at `destination/skills/<skill_name>` pointing to each `bundle/skills/*/` directory.
- `[install.py:install]`: Writes OpenCode configuration JSON to `destination/opencode.json`.
- `[install.py:install]`: Writes installation manifest JSON (including SHA-256 hashes of all files in `bundle`) to `destination/installation.json`.
- `[install.py:destination]`: CLI `__main__` block prints the returned `opencode.json` path to stdout.

## Verification
- Run: `pytest`
