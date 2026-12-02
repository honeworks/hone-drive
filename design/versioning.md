# Versioning and releases

This document says what a version number promises, how the next one is
chosen, and how a release reaches users. Part 1 is the same in every
project of this family; part 2 is this project's own.

## Part 1: the rules

### Semantic versioning

Versions follow [Semantic Versioning 2.0](https://semver.org):
`MAJOR.MINOR.PATCH`, for example `1.4.2`. The number is a promise about the
**public surface**, the things users rely on. Part 2 lists them for this
project. Anything not on that list can change in any release.

| Bump | When | Examples |
|---|---|---|
| **Major** (1.4.2 → 2.0.0) | Something on the public surface is removed, renamed or behaves differently, so a user may have to change their code, config, data or commands | an endpoint or flag removed, a default changed, a response field renamed, a file format the new version cannot read without help |
| **Minor** (1.4.2 → 1.5.0) | Something new is added and everything existing keeps working; or something is deprecated; or a minimum requirement goes up | a new endpoint, flag, option or function; a deprecation warning; Go, Node or Python minimum raised; a data migration that old versions cannot undo |
| **Patch** (1.4.2 → 1.4.3) | Nothing is added or changed on purpose: the code is brought back in line with its documentation | a bug fix, a security fix, a speed-up, a dependency update, a clearer error message |

When in doubt between two levels, take the higher one.

A few cases decided once, so they are not argued again:

- **A bug fix that changes documented behaviour** is a fix if the
  documentation was what we meant, and a breaking change if the bug was what
  we documented. Fixing behaviour to match the docs is a patch.
- **A security fix** is a patch even if it refuses something that used to
  work, when that something was the vulnerability. The changelog says so in
  bold.
- **Documentation only** needs no release: the documentation site publishes
  `main` as the `dev` version.
- **Tests, refactoring, CI and tooling** need no release on their own.

### Before 1.0

All projects start at `0.1.0`. While the major version is `0`, the levels
shift down by one (as Cargo and many others do):

- a breaking change bumps the **minor**: `0.4.2` → `0.5.0`;
- everything else, new features included, bumps the **patch**: `0.4.2` → `0.4.3`.

So `0.4.x` releases are always safe to take, and a new `0.y` means "read
the changelog first".

A project goes to `1.0.0` when its public surface is written down in part 2
and we are willing to keep it working for a while. That is a decision, not
a milestone in features.

### Deprecation

Nothing on the public surface disappears without warning. It is first
deprecated in a minor release (a patch before 1.0): it keeps working, the
documentation marks it, and using it logs or prints a warning naming its
replacement. It is removed no earlier than the next major (the next minor
before 1.0), and the changelog entry for the removal says what to use
instead.

### Prereleases

A version may carry a suffix: `2.0.0-rc.1` comes before `2.0.0`. Only
`-alpha.N`, `-beta.N` and `-rc.N` are used, because Python packages can
express exactly those (`2.0.0rc1`; `scripts/changelog.sh pep440` converts).
Prereleases are published but never become the default (`latest` on npm and
the image registries; pip skips them unless asked). Every major release
after 1.0 goes out as at least one release candidate first.

### The changelog decides

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Every pull request that changes what users get adds an entry under
`## [Unreleased]`, in one of six sections. CI checks this; a change nobody
can notice gets the `no-changelog` label instead.

| Section | Meaning | Bump (from 1.0) | Bump (before 1.0) |
|---|---|---|---|
| Removed | something on the public surface is gone | major | minor |
| Changed | existing behaviour differs; mark breaking entries **Breaking:** | major if any entry is breaking, otherwise minor | minor if breaking, otherwise patch |
| Added | something new | minor | patch |
| Deprecated | still works, will go | minor | patch |
| Fixed | behaviour brought back to what is documented | patch | patch |
| Security | a vulnerability closed | patch | patch |

The next version is the highest bump any entry asks for. Entries are
written for users: what they can now do or must now change, not which file
moved.

### How a release happens

The tag is the release, and nobody pushes it by hand:

1. **Choose.** The `/release` skill compares `main` with the latest tag:
   the `[Unreleased]` entries, the changes to the public surface it can see
   in the code, the commits. It proposes a version and the reasons for it,
   and flags anything that disagrees (say, only "Fixed" entries but a
   removed flag).
2. **Release pull request.** After the maintainer agrees, it opens a pull
   request that only renames `## [Unreleased]` to `## [X.Y.Z] - <date>`,
   starts a new empty `[Unreleased]`, updates the comparison links, and
   bumps the version in any file that holds one. Its title is
   `Release vX.Y.Z`. The maintainer reviews it and merges it. Closing it
   releases nothing.
3. **Tag.** On `main`, `.github/workflows/tag.yml` sees a merged
   `Release vX.Y.Z` commit, checks that the changelog's newest version is
   `X.Y.Z`, untagged and newer than every tag, and that every file holding
   the version agrees, then tags the merge commit `vX.Y.Z` and starts the
   release workflow. Any other commit to `main` releases nothing, even one
   that edits the changelog's version headings.
   Where a ruleset protects `v*` tags, the GitHub Actions app needs a
   bypass for creating them, or `tag.yml` is refused.
4. **Publish.** `.github/workflows/release.yml` runs all of CI on the tag,
   then publishes every artefact (part 2) and a GitHub release whose notes
   are that version's changelog section.
5. **Documentation.** The documentation site reads the tags: a new minor
   gets its own documentation version, a patch updates the docs of its
   minor.

A published version is never changed or reused. A broken release is fixed
by the next patch; a dangerous one is also yanked or deprecated on the
registries.

## Part 2: hone-drive

### What is released

One Python package, `hone-drive`, on PyPI, mainly a command-line tool and a local dashboard
(`pipx install hone-drive` or `uvx hone-drive`; `pip install hone-drive` for the Python API). It has no
extras (the CLI uses `argparse`, decision D-002). A GitHub release carries the same files and the
changelog section. The version is written in one place, `__version__` in `src/hone_drive/__init__.py`;
`pyproject.toml` reads it.

### The public surface

1. **The command line** (design §11): `hone-drive` and its commands (`dashboard`, `scan`, `bench`,
   `advise`, `runs`, `show`, `compare`, `report`, `shelf` and its subcommands), flags, defaults, exit
   codes and the `--json` output; `python -m hone_drive` is the same command.
2. **The dashboard** (design §10): `hone-drive` with no arguments serves it on `127.0.0.1`; its screens
   and what each lets the user do, the screen addresses (`#drives`) and `?still`. Its local-only rules
   (guarantee 14: a local `Host`, the `X-Hone-Drive-Token` header for changes) are never loosened.
3. **The Python API** (design §12): the names in `hone_drive.__all__`, the functions of
   `hone_drive.shelf` (`check`, `plan`, `move`, `contents`, `restore`, `remove`, `verify`), the data
   model's fields (design §2: `Run`, `Store`, `Item`, ...) and the error classes in `hone_drive.errors`
   with what they mean.
4. **Runs** (design §9): the run JSON, its `format` (`RUN_FORMAT`), the data folder (`HONE_DRIVE_HOME`
   and the per-OS defaults) and `compare()`. A new version reads runs written by every earlier version of
   the same major; a new optional field is minor.
5. **The shelf on the drive** (design §17): `<drive>/hone-drive/drive.json`, the catalog `shelf.json`
   with its `format`, the `files/<tool>/<folder id>/` layout, the copy in
   `<data folder>/shelves/<drive id>.json` and model keys (`<store id>:<name>`). A new version lists,
   brings back and adds to shelves written by every earlier version of the same major, so a drive filled
   by one version still gives its models back with the next; a format a newer version wrote is refused
   with `UnsupportedFormat`, never overwritten.
6. **The guarantees** (design §15, acceptance cases 1 to 26), above all the shelf's (17 to 26): when a
   file is removed from the computer, what an interruption leaves, what is refused. Weakening one is
   breaking.
7. **Reports** (design §13): the Markdown and JSON formats, and what is removed unless `--keep-private`
   is given. Removing less by default is breaking.
8. **Advice** (design §8): the rule ids (`A01` to `A10`) and the fields of an `Advice`. A new rule is
   minor; a changed threshold changes what users are told, so it is minor and its changelog entry says
   so.
9. The supported systems (Linux, macOS, Windows) and Python versions in `pyproject.toml`.

Not on the public surface: modules starting with `_`, names not exported, the JSON API under `/api/`
that the dashboard's own page uses (they ship together), the page's layout and wording, log wording
and tests. `hone_drive.testing` is public, for other packages' tests and recorded machines.

### Where to check a change

| Surface | Look at |
|---|---|
| Command line | `src/hone_drive/cli.py`, `src/hone_drive/cli_shelf.py`, design §11 |
| Dashboard | `src/hone_drive/dashboard.py`, `src/hone_drive/dashboard_page/`, design §10 |
| Python API | `src/hone_drive/__init__.py`, `src/hone_drive/errors.py`, design §12 |
| Data model | `src/hone_drive/model.py`, design §2 |
| Runs | `src/hone_drive/runs.py`, `RUN_FORMAT` in `src/hone_drive/model.py`, design §9 |
| Shelf, catalog | `src/hone_drive/shelf.py`, `src/hone_drive/shelf_catalog.py`, design §17 |
| Guarantees | design §15, `tests/` |
| Reports, advice | `src/hone_drive/report.py`, `src/hone_drive/advice.py`, design §8 and §13 |
| Systems, Python versions | `pyproject.toml` |
