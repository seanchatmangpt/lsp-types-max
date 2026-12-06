# code-alignment — lsp-types-max v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/lsp-types-max`
- Branch at generation: master
- HEAD: 0e878b75f8b0f7469d57e2ecb71b7a0f7c682c92
- Tracked files: 96
- Tracked docs markdown: 7

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `Justfile`
- `CLAUDE.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 17
- `.chatmangpt`: 1
- `.claude`: 4
- `.github`: 1
- `docs`: 7
- `scripts`: 1
- `src`: 56
- `tests`: 9

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/lsp-types-max
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
