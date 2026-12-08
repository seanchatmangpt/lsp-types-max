# lsp-types-max

`lsp-types-max` is a Rust library of serde types for talking to a language server. Its crate manifest
(`Cargo.toml` `[package]`, version 26.6.24, MIT) describes it as "Types for interaction with a language
server, using VSCode's Language Server Protocol". The crate root (`src/lib.rs`) says the types are
"Based on: https://microsoft.github.io/language-server-protocol/specification". The crate is the
`lsp-types-max` continuation of the gluon-lang `lsp-types` crate: the package name and the
`origin` remote are `seanchatmangpt/lsp-types-max`, while the manifest's `repository` and
`documentation` fields still point at `gluon-lang/lsp-types` and `docs.rs/lsp-types`.

This README is restated from the tree at HEAD. Where the older README disagreed with the tree, the tree won.

## What the crate covers

The crate groups its type surface into layers, all re-exported flat from the crate root
(`src/lib.rs` uses `pub use <module>::*` for every domain module, so consumers write
`use lsp_types_max::*;`):

- **Core types** in `src/types/` (`Position`, `Range`, `Location`, auxiliary types) and `src/uri.rs`
  (`Uri`, a newtype over `fluent_uri::Uri<String>`; the alias `pub type Url = Uri;` lives at
  `src/lib.rs:25`).
- **Base Protocol 0.9 envelopes** in `src/protocol/` (`RequestMessage`, `ResponseMessage`,
  `NotificationMessage`, `ResponseError`) and `src/base_spec.rs` (`BaseAny`, `BaseObject`,
  `BaseArray`, `URI`, `DocumentUri` aliases).
- **LSP feature modules**, one file per feature area: `completion.rs`, `hover.rs`, `code_action.rs`,
  `semantic_tokens.rs`, `inlay_hint.rs`, `inline_value.rs`, `notebook.rs`, `folding_range.rs`,
  `call_hierarchy.rs`, `type_hierarchy.rs`, `moniker.rs`, `document_diagnostic.rs`,
  `workspace_diagnostic.rs`, `rename.rs`, `references.rs`, and the rest.
- **LSP 3.18 feature modules** added during the 3.18 upgrade, named `src/agent1_inline.rs` through
  `src/agent10_misc_ext.rs` (inline completion, text document content, ranges formatting,
  folding range refresh, notebook sync, notebook cell diagnostics,
  `SnippetTextEdit` / `WorkspaceEditMetadata` in `src/agent8_snippet_edit.rs`,
  `CompletionListItemDefaults` in `src/agent9_completion_ext.rs`, and the `Agent10*` capability
  structs plus `DocumentFilterExt` for relative glob patterns in `src/agent10_misc_ext.rs`).
  `src/agent7_code_action_ext.rs` is an empty placeholder; the code action extensions
  (`CodeActionKind::RefactorMove`, `CodeActionTag::LLMGenerated`) live in `src/code_action.rs`.
  Doc comments in `src/lib.rs` carry `@since 3.16.0`, `@since 3.17.0` and `@since 3.18.0` markers on
  the types they were introduced in.
- **Open-set enums** in `src/open_set_types.rs`: `SemanticTokenTypes` and `SemanticTokenModifiers` are
  newtype wrappers around `String` with `const` known values, while `LanguageKind` is an `untagged`
  enum of `Known(LanguageKindEnum)` or `Custom(Cow<'static, str>)` with `const` known values, so
  unknown protocol values survive round trips.
- **LSIF 0.6.0** in `src/lsif.rs`: vertices, edges and range tags for Language Server Index Format dumps.
- **Request and notification dispatch** in `src/request.rs` and `src/notification.rs`: the `Request` /
  `Notification` traits plus the `lsp_request!("textDocument/hover")` and
  `lsp_notification!("...")` macros, which expand to types. The method name is read with
  `<T as Request>::METHOD`.

## Feature flag

`Cargo.toml` declares one non-default feature, `proposed`. It enables `src/inline_completion.rs`
(`InlineCompletionParams`, `InlineCompletionList`, and the client capability, options and
registration types) and the proposed `Params` / `Result` of `InlineCompletionRequest`, which is
defined in `src/request.rs` under both `cfg(feature = "proposed")` and its negation. The feature also
gates the proposed capability fields in `src/lib.rs`. The manifest states that no semver compatibility
is guaranteed for types enabled by this feature.

## Getting started

Dependencies are `bitflags`, `serde` (with `derive`), `serde_json`, `serde_repr` and `fluent-uri`
(`Cargo.toml` `[dependencies]`). There is no runtime and no binary; the crate is consumed as a library.
Add it to a consuming crate with a path dependency; append `features = ["proposed"]` to turn on the
proposed types:

```toml
[dependencies]
lsp-types-max = { path = "/path/to/lsp-types-max" }
```

Build, check and test commands, as defined in the `Justfile` (each name in the first column is a
`just` recipe):

| Just recipe | What it runs |
| --- | --- |
| `build` | workspace build via the Rust toolchain |
| `test` | workspace tests |
| `test-full` | workspace tests with `--include-ignored` |
| `polish` | `fmt --all`, then `clippy --workspace --all-targets -- -D warnings` |
| `ci` | `polish` then `test-full` |
| `clean` | remove build artifacts |
| `publish` | `polish`, `test-full`, then `publish` to the registry |
| `drift` | `sh scripts/tree_drift.sh . "$(HOME)/lsp-types-max"` (read-only two-tree drift report) |
| `drift-strict` | the same script with `--strict` |

The toolchain sub-command behind the first seven rows is spelled out in `Justfile`; read it there rather
than from this table, so the recipe stays the single source of truth. `CLAUDE.md` recommends the
toolchain's `check` sub-command as the day-to-day verification command and the `test` sub-command with
`--features proposed` for the gated types. `.github/workflows/rust.yml` runs build and test on stable and
nightly, with and without the `proposed` feature.

## Tests

Integration tests live in `tests/` and compare serde output against expected JSON in a
key-order-agnostic way (`assert_serde_roundtrip`, plus the `rt_test!` macro defined at
`tests/e2e_spec_3_18.rs:21`). Test functions per file, counted with
`git show HEAD:<file> | grep -cE '^\s*#\[test\]|rt_test!\('`:

| File | Test functions | Area |
| --- | --- | --- |
| `tests/e2e_spec_3_18.rs` | 52 | LSP 3.18 end-to-end scenarios (16 `#[test]` lines plus 36 `rt_test!(` lines) |
| `tests/jtbd_lsp_3_18.rs` | 53 | LSP 3.18 job-to-be-done scenarios |
| `tests/jtbd_all_requests.rs` | 124 | request and notification param and result types |
| `tests/base_spec_0_9.rs` | 10 | Base Protocol 0.9 JSON-RPC types |
| `tests/jtbd_lsif_0_6.rs` | 53 | LSIF 0.6.0 vertex and edge types |
| `tests/lsif.rs` | 1 | LSIF |
| `tests/tree_drift_script.rs` | 6 | `scripts/tree_drift.sh` |

`tests/tsc-unix.lsif` is a fixture used by the suites (`include_str!("tsc-unix.lsif")` at `tests/lsif.rs:6`).
`tests/fixtures/invalid/poisoned_payloads.json` is tracked but referenced by no file at HEAD
(`git grep -i poison` returns nothing). The per-file numbers quoted in `CLAUDE.md` do not match the
table above; the table is from HEAD.

## Project documents in the tree

These files describe the 3.18 upgrade effort and its verification; they are kept as written at HEAD.

- `PROJECT.md`: milestone table for the LSP 3.18.0 upgrade and the interface contracts (camelCase serde
  renaming, exact match to the official specification).
- `TEST_READY.md`, `TEST_INFRA.md`, `BASELINE.md`: test-track readiness, end-to-end test infrastructure,
  and the baseline integrity report.
- `CONFORMANCE_MATRIX.md`: per-spec-section conformance table for Base Protocol 0.9, LSP 3.18, LSIF 0.6.0.
- `TYPE_AUTHORITY_REPORT.md`: assessment of whether the crate should be the canonical spec-type crate.
- `ORIGINAL_REQUEST.md`: the dated request that started the upgrade.
- `CHANGELOG.md`: release history carried over from upstream `lsp-types` (latest entry v0.97.0).
- `docs/jira/`: per-release notes under `v26.9.19`, `v26.11.16` and `v26.11.17` (branch land-or-delete
  decisions, a migration plan, code alignment).
- `CLAUDE.md`: architecture notes, module layout, serde conventions and known serialization gotchas.
  Its test table and its attribution of `rt_test!` to `tests/jtbd_all_requests.rs` are both stale
  against HEAD.
- `.chatmangpt/namespace.toml`: namespace and repository registry metadata.

## Upstream and provenance

The crate began as `gluon-lang/lsp-types` (authors Markus Westerlind and Bruno Medeiros, per
`Cargo.toml` `[package] authors`; MIT license in `LICENSE`). A second remote `upstream` still points at
`https://github.com/gluon-lang/lsp-types`. The README at HEAD before this restatement was still the
upstream one: it named the crate `lsp-types`, stated support for LSP 3.16.0, and carried Travis CI and
`docs.rs/lsp-types` badges that do not correspond to this repository's CI
(`.github/workflows/rust.yml` runs on GitHub Actions). The upgrade to LSP 3.18.0 is described in
`ORIGINAL_REQUEST.md` and `PROJECT.md`.

The older contributing note still applies: when a change adds, removes or modifies LSP API surface, link
to the specification section that describes it, so reviewers can check the change against the spec.

Specification references:

- LSP specification: <https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/>
- LSIF 0.6.0 specification: the exact URL is cited in the module doc at the top of `src/lsif.rs`
  (it lives under the same `specifications/` tree as the LSP link above).

## Repository status

| Item | Value | How it was derived |
| --- | --- | --- |
| As-of commit | `54d1bc5` (`54d1bc57a674e6c0a4b4bbb673740264ed4bc4b7`) | `git -C /Users/sac/lsp-types-max rev-parse HEAD` |
| Branch | `master` | `git -C /Users/sac/lsp-types-max branch --show-current` |
| Remote | `https://github.com/seanchatmangpt/lsp-types-max.git` | `git -C /Users/sac/lsp-types-max remote -v` |
| Primary language | Rust (`.rs`) | `git ls-files '*.rs' \| xargs wc -l` gives 18496; `.sh` 273, `.toml` 79, `.yml` 40 |
| Active source lines | 18496 `.rs` lines | `git ls-files '*.rs' \| xargs wc -l` (of which `tests/*.rs` is 6201) |
| Tracked files | 97 | `git ls-tree -r --name-only HEAD \| wc -l` |
| Last commit | 2026-12-05T22:25:37-08:00, "chore: preserve in-flight work (sweep 2026-12-05)" | `git -C /Users/sac/lsp-types-max log -1 --format='%h %cI %s'` |
| README last changed before this restatement | 2023-11-22 | `git -C /Users/sac/lsp-types-max log -1 --format=%cI -- README.md` |
| Status | active | last commit is three days before 2026-12-08, inside the 30-day window |

Evidence for the status word: `git log -1` reports 2026-12-05. Recent history is snapshot preservation and
merges (2026-11-16 "preserve(v26.11.16): migration snapshot", 2026-09-29 a merge of `origin/master`,
2026-09-16 the `exp/drift-characterization` and `exp/completion-item-defaults-resolve` merges), so the
activity is real but is in-flight-work preservation rather than a release. `scripts/tree_drift.sh` describes
a "dormant copy (PRIMARY) and its actively-worked sibling (SECONDARY)"; note that the `drift` recipe
compares `.` with `"$(HOME)/lsp-types-max"`, which is this repository's own path when run from here.
The status word reflects the commit date only.
