# Scripts

## Overview
Build and release-packaging utilities for EGM host runtimes (`claude` and `openai`). `pack_plugin.py` collects, validates, and deterministically packages runtime directories and ZIP archives, while `prepare_release.py` verifies release tag/manifest versions and assembles signed-checksum release candidate bundles.

## Interface
- `[pack_plugin.py:SHARED]` Tuple of shared glob patterns included in runtime packages
- `[pack_plugin.py:HOST]` Mapping of target host (`'claude'`, `'openai'`) to host-specific glob patterns
- `[pack_plugin.py:SKILLS]` Tuple of 8 required skill directory names
- `[pack_plugin.py:REQUIRED_SHARED]` Tuple of required relative file paths that must exist in every built runtime
- `[pack_plugin.py:build]` `build(root: Path, target: str, output: Path) -> tuple[Path, Path]`
- `[pack_plugin.py:--target]` Required CLI flag selecting target from `HOST` keys (`'claude'` or `'openai'`)
- `[pack_plugin.py:--output]` Required CLI flag (`Path`) specifying output directory
- `[prepare_release.py:HOST_MANIFESTS]` Tuple of 5 manifest paths (`'plugin.json'`, `'.claude-plugin/plugin.json'`, `'.codex-plugin/plugin.json'`, `'.cursor-plugin/plugin.json'`, `'.plugin/plugin.json'`)
- `[prepare_release.py:version_for_tag]` `version_for_tag(root: Path, tag: str) -> str`
- `[prepare_release.py:prepare]` `prepare(root: Path, tag: str, output: Path, commit: str) -> None`
- `[prepare_release.py:--tag]` Required CLI flag for release tag
- `[prepare_release.py:--commit]` Required CLI flag for 40-char lowercase hex source commit SHA
- `[prepare_release.py:--output]` Required CLI flag (`Path`) for new release candidate output directory

## Invariants
- `[pack_plugin.py:build]` Output folder (`output.resolve() / f'egm-{target}'`) and ZIP (`folder.with_suffix('.zip')`) must not already exist or be symlinks
- `[pack_plugin.py:build]` Output folder must not equal or contain `root` (`folder == root or root.is_relative_to(folder)`)
- `[pack_plugin.py:build]` No component of any matched runtime path may be a symlink, and `path.resolve()` must remain relative to `root`
- `[pack_plugin.py:build]` Every path in `REQUIRED_SHARED` and `HOST[target][0]` must be present in collected files
- `[pack_plugin.py:build]` Host manifest, portable `plugin.json`, and `extensions['com.openai']` must not define `'hooks'`, `'mcpServers'`, `'mcp'`, or `'apps'`
- `[pack_plugin.py:build]` `manifest.get('agents', [])` must be a `str` or `list`; for `target == 'openai'`, `manifest.get('skills', './skills/')` must be a non-empty `str` and both host `interface` and `extensions['com.openai']['interface']` (if present) must provide truthy `'composerIcon'` and `'logo'`
- `[pack_plugin.py:build]` Every referenced path (`agents`, OpenAI skills `SKILL.md`, `composerIcon`, `logo`, or Claude `icon`) must be a relative `str` without `'..'` parts and exist in collected files
- `[pack_plugin.py:build]` ZIP entries are written in sorted path order with fixed timestamp `(1980, 1, 1, 0, 0, 0)`, `create_system=3`, `external_attr=0o100644 << 16`, and `ZIP_DEFLATED` compression
- `[prepare_release.py:version_for_tag]` `tag` must match `r'v(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)'` (no leading zeroes)
- `[prepare_release.py:version_for_tag]` Every manifest in `HOST_MANIFESTS` must have `version == tag[1:]`
- `[prepare_release.py:prepare]` `commit` must be exactly 40 lowercase hexadecimal characters (`'0123456789abcdef'`); not verified against git checkout
- `[prepare_release.py:prepare]` `output` directory must not already exist (`mkdir` with `exist_ok=False`)
- `[prepare_release.py:prepare]` On any `Exception` after `output` creation, `output` directory is removed via `shutil.rmtree(output, ignore_errors=True)` before re-raising

## Side Effects
- `[pack_plugin.py:build]` Creates `output` directory (`parents=True, exist_ok=True`) and `egm-{target}` runtime directory
- `[pack_plugin.py:build]` Copies collected runtime files into `egm-{target}` and sets permissions to `0o644` via `chmod`
- `[pack_plugin.py:build]` Creates a temporary `.egm-*` directory in `output`, writes staged ZIP with mode `'x'`, and hardlinks it to `egm-{target}.zip`
- `[pack_plugin.py:__main__]` Prints `'Runtime: <path>\nZIP: <path>'` to stdout
- `[prepare_release.py:prepare]` Creates `output` directory (`parents=True, exist_ok=False`)
- `[prepare_release.py:prepare]` Calls `pack_plugin.build` for `'claude'` and `'openai'` into `output / 'build'` and renames the resulting ZIPs to `output / f'egm-{target}-{version}.zip'`
- `[prepare_release.py:prepare]` Writes SHA-256 checksums to `output / 'SHA256SUMS'`
- `[prepare_release.py:prepare]` Writes draft release notes to `output / 'RELEASE_NOTES.md'`
- `[prepare_release.py:prepare]` Deletes `output` directory recursively on exception

## Verification
- Run: `pytest`
