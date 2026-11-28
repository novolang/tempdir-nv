# Changelog

All notable changes to tempdir-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-11-27

The README program calls `fs.write` without a binding; the read that follows checks the file.  No signature of the package changed.

The manifest declares `host_only = true`: the package creates and deletes files and directories of the host, so a project at the embedded tier does not hold it.  No signature of the package changed.

## 0.1.0 — 2026-10-11

The bodies. Every function under `src/` is implemented over `std.fs`,
`std.env` and `std.rand`, `stability` is `experimental`, and the
manifest's `novo` floor is raised from `>= 0.8.9` to `>= 0.20.2` — the
compiler this implementation was built and verified against. The six
suites under `tests/` (84 tests) pass, the whole directory run and each
`--isolate` run, twice in a row.

### Added

- `tests/tempdir_nv_edge_tests.nv` — 25 tests over the edges the five
  module suites do not reach; two of them are pins.
  - The **containment refusal**, built on a real filesystem: a scratch
    tree from `fs.temp_dir()`, a second scratch tree as the outside, and
    a symbolic link between them, so `<tree>/link/victim.txt` is a path
    SPELLED inside the root that RESOLVES outside it. Planning it is
    refused; a hand-built plan naming it is refused by the performing
    half with nothing removed and the outside file still on disk; and
    the walk that meets a link records it as `TmpEntrySymlink` without
    entering it.
  - The **callback shape around an error**: a `with_temp_dir` body that
    answers `Err` still has its directory removed before the call
    answers, asserted from the path the body named.
  - The file **cleans up after itself**: every scratch root comes from
    `fs.temp_dir()` and is removed through `tmpclean.remove_tree`, so
    the suite is repeatable rather than one-shot.
  - The **coverage pass**: the branches a green run never takes are
    exercised here — an empty parent and a parent that already ends in a
    separator, a run of trailing separators, the filesystem root as a
    root, `TMPDIR` naming a directory and naming something that is not
    one, `root_make` making a path and refusing one under a file, the
    child makers (`make_child_dir`, `make_child_path`), the refusing
    half of `replace_atomically` (a non-empty directory as destination,
    a destination directory that is not there, a relative destination),
    every refusal variant through `error_text` and `error_path`, and the
    faults a path that is not a writable file produces.

### Changed

- **The removal asks two questions, and the second one needs the
  filesystem.** The first implementation contained a plan with
  `tmproot.contains` alone, which is a lexical comparison — and a plan
  entry like `<root>/link/victim.txt`, where `link` is a symlink out of
  the tree, passes it while `fs.delete` follows the link. `plan_removal`
  now also resolves the entry's parent and refuses when that is outside
  the resolved root, and `remove_planned` runs the same check per entry
  so a plan built by hand cannot make it delete outside. Found while
  implementing `tests/tempdir_nv_edge_tests.nv`; no published version
  ever performed the deletion, because 0.0.x shipped signatures only.
- `with_temp_dir`'s documentation no longer claims the tree is removed
  "whether the function returned or panicked"; the truth is recorded
  under `### Known`.
- The 24 `redundant-bool` sites in the oracle suites — `test.assert(x
  == false)` — are written `test.assert(not x)`, which the linter
  suggests and which cannot change a predicate. All 24 are pre-existing
  (12 in `tmpname_tests.nv`, 8 in `tmproot_tests.nv`, 2 each in
  `tmpfile_tests.nv` and `tmpdir_tests.nv`); none is in a new file.
- **Eleven lines under `src/` are excused with `cov: skip`, each with
  its reason beside it**, because no test on a host can reach them: the
  arms that need a machine with no temporary root at all
  (`tmproot.system_root`'s `/var/tmp` and final branches,
  `tmproot.system_root_or`, `tmpdir.create_dir`, `tmpfile.create_file`),
  the fallback maker `tmproot.root_or_make` those arms reach, the
  failing `chmod` branch of `tmpfile.create_at`, and the two faults
  inside `finish_replace` (a write that failed, and the fault returned
  instead of cleaned up for) — a write to a file this process created
  moments earlier fails only on a full or read-only filesystem.

### Known

- **`TmpAlreadyClosed` is never produced by this package.** A closed
  `TmpDir` and one that never existed are the same value, so `close`
  cannot tell them apart: a second close plans an absent path, gets the
  empty plan, and reports zero. The variant stays on the surface, with
  its documentation saying so, for a caller keeping lifetimes of its
  own.
- **A panic inside a `with_temp_dir` body leaves the tree behind.** The
  removal runs when the call ANSWERS — a value or an error — and a panic
  is the one exit this language runs no code on the way out of. The
  scoped shapes therefore cover every exit a caller can observe, and not
  the one that stops the process.
- **Every constructor that takes a root or a naming policy is best
  effort, not atomic.** `std.fs` has no exclusive create: the creation
  is `fs.exists` then `fs.open_write` then `fs.set_file_mode`, so there
  is a window between the two calls, a symbolic link placed in that
  window is followed rather than refused, and the mode is applied after
  the file exists. One standard-library function closes all three —
  `fs.open_exclusive(path, mode)` — and until it exists this is recorded
  rather than hidden. Atomic against a second `novo` process; against an
  adversary, only in intention.
- **There is no separate error variant for a failed open, read or
  write.** `tmpfile.write_str`, `write_bytes`, `read_str`, `open_read`
  and `open_write` report `TmpCreateFailed(path)` and their
  documentation says which call it was.
- **`plan_complete` answers false for a tree whose deepest entry really
  is an empty directory.** The plan cannot say which of the two it was —
  a branch cut off by the depth limit, or a genuinely empty directory —
  so it answers only what the plan proves. Documented on the function.
- **No workaround survives unnoticed.** `tmpclean.first_failure_tail` is
  a loop where a `match` arm would have been the natural shape: a `+`
  join written inside a match arm leaks a cell whether or not the arm
  runs, filed as
  `language/a-join-in-a-match-arm-is-leaked-even-when-the-arm-is-not-taken`,
  and sighted on that filing for this package.

This release requires novo 0.23.0 or later.

## 0.0.2 — 2026-09-16

README rewritten to the package README style guide
(docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `tmproot` — `TmpRoot`, the directory this package created and may
  therefore delete; `system_root` (the one environment read),
  `root_at`, `root_make`, `root_unchecked`; `contains`, `normalise`,
  `child_path` and the path arithmetic they are built from; `TmpError`
  with a path in every variant, and `impl Error for TmpError`.
- `tmpname` — `TmpNaming` as a value, `candidate` pure over one token,
  `draw_token` as the only `[rand]` function, `encode_token`,
  `alphabet`, `name_space`, `component_ok` and `looks_generated`.
- `tmpdir` — `TmpDisposition` and `TmpDir`; `create_dir`,
  `create_dir_in`, `create_sub_dir`, `make_child_dir`,
  `make_child_path`; `child`, `child_at`; `persist`, `persist_to`,
  `close`, `close_ok`, `exists`; and the three callback shapes
  `with_temp_dir`, `with_temp_dir_io`, `with_temp_dir_in` plus
  `with_temp_dir_kept_on_failure`.
- `tmpfile` — `TmpOpen` and the exclusive-create flags as a value;
  `TmpFile`; the four constructors; `write_str`, `write_bytes`,
  `read_str`, `open_read`, `open_write`; `persist`, `persist_as`,
  `close`, `exists`; `with_temp_file` and `with_temp_file_io`; and
  `replace_atomically`, the write-and-rename idiom written once.
- `tmpclean` — `TmpEntryKind`, `TmpEntry`, `TmpRemoveReport`,
  `TmpFailure`; `plan_removal`, `plan_removal_to_depth`,
  `plan_complete`, `remove_planned`, `remove_tree`, `empty_tree`;
  the report readers; `render_plan`; and `leaked_under`, the first half
  of a sweeper.

### Known

- **`TmpDir` carries its own disposition, and `close` is total.** The
  language has no destructors, so `persist` cannot be "cancel the
  drop" — it answers a new value — and `close` answers a report rather
  than raising, because a teardown that raises replaces a real failure
  with its own.
- **Both shapes are published.** `create_dir` + `close` is the
  primitive, because a fixture can outlive one function;
  `with_temp_dir(naming, named_fn)` is the shape that cannot be
  forgotten. Neither is sufficient alone.
- **The callback family is finite and the reason is the language.** A
  function-typed parameter cannot bind an effect parameter (SPEC § 5.6
  gives them to traits), so the rows are concrete: `[fs]` and
  `[fs, io]`. A body needing anything else uses the primitive.
- **The removal is a plan before it is an action**, and a symbolic link
  is its own entry kind that the walk never enters.
- **There is no `unique_name`.** A name is a promise about the past;
  the package publishes a candidate and an attempt count instead.
- **The root check is textual and says so.** `contains` normalises and
  compares; it does not resolve symbolic links, and `/tmp` is a symlink
  on macOS. The link handling lives in the walk, which has the
  directory open anyway.
- **`std.fs` has no exclusive create**, so every constructor taking a
  root or a naming policy needs `fs.open_exclusive(path, mode)` and
  `fs.mkdir_exclusive(path, mode)`, which do not exist yet. Recorded
  here rather than worked around.
- **No dependencies**, and no device claim: this package is `[fs]` by
  its nature and has nothing to say at `@tier(embedded)`.
