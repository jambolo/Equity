---
name: make-release
description: Cut a release — bump the workspace version on a release/N branch from develop, verify build/test/lint/fmt, merge into master, push. Run only when the user invokes /make-release.
disable-model-invocation: true
allowed-tools: Bash(git *), Bash(cargo *), Read, Edit
---

# make-release

Run steps in order. On any failure: report the failing command and its key output, then stop. Never force-push, never skip hooks, never bypass a check.

## 1. Clean tree

```bash
git status --porcelain
```

Non-empty output → list the files to the user and stop.

## 2. develop synced with origin

```bash
git checkout develop && git fetch origin --prune
git rev-list --left-right --count develop...origin/develop
```

Output other than `0	0` → report "develop is N ahead / M behind origin/develop" and stop.

## 3. Choose version

Version lives only in root `Cargo.toml` under `[workspace.package]` (`version = "X.Y.Z"`); member crates use `version.workspace = true`.

```bash
CUR=$(git show origin/master:Cargo.toml | sed -n 's/^version = "\(.*\)"/\1/p' | head -1)
BASE=$(git log -1 --format=%H -G'^version = ' origin/master -- Cargo.toml)
git log --oneline --no-merges "$BASE"..develop
git diff --stat "$BASE"..develop
```

If the log is empty → tell the user there is nothing to release and stop.

Inspect `git diff "$BASE"..develop -- 'libs/*/src' 'apps/*/src'` only as needed to judge public-API impact. Apply SemVer to `$CUR`:

- Breaking public API change (removed/renamed/changed signature of a `pub` item) → major; while major is `0`, bump minor instead.
- New public functionality, backward compatible → minor; while major is `0`, bump patch unless the addition is substantial.
- Fixes, docs, refactors, CI, tests only → patch.

Ask the user with AskUserQuestion: proposed version as the first option (label `X.Y.Z (Recommended)`, description = one-line justification), plus the next-most-plausible alternative. A typed "Other" answer is the user's version — validate it as `MAJOR.MINOR.PATCH` greater than `$CUR`. Call the result `N`.

## 4. Branch

```bash
git checkout -b release/N develop
```

## 5. Bump version

Edit root `Cargo.toml`: in `[workspace.package]`, set `version = "N"`. Change nothing else. Then:

```bash
git commit -am "Bump version to N"
```

## 6. Verify

Run sequentially; stop on first failure (leave the branch in place for the user to fix):

```bash
cargo build --workspace --all-targets
cargo test --workspace
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo fmt --all --check
```

## 7. Merge into master

Ask the user (AskUserQuestion, Yes/No): "Merge release/N into master and push to origin?" — include the commit count and the check results in the question. No → stop, leave `release/N` in place.

Yes:

```bash
git checkout master && git pull --ff-only origin master
git merge --no-ff release/N -m "Release N"
```

Merge conflict → `git merge --abort`, report conflicting files, stop.

## 8. Push

```bash
git push origin master
```

Pushing `Cargo.toml` triggers `.github/workflows/cd.yml`, which tags `vN` and merges master back into develop on origin. Do not tag or push develop manually.

## 9. Return to develop

```bash
git checkout develop
```

Report: released version `N`, master commit hash, and that `git pull` on develop will pick up CD's back-merge once the workflow finishes.
