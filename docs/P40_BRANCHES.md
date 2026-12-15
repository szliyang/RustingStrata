# Pascal / Tesla P40 Branch Topology & Upstream PR Workflow

## Remotes

| Remote | URL | Role |
| --- | --- | --- |
| `origin` | `git@github.com:szliyang/RustingStrata.git` | Personal fork holding upstream PR queue branches and private P40 mainline |
| `upstream` | `https://github.com/RustingStudio/RustingStrata.git` | Upstream repository (`git fetch upstream` read-only mirror) |

## Branches & Worktrees (`home33`)

| Branch | Tracking | `home33` Worktree | Base & Purpose | Status |
| --- | --- | --- | --- | --- |
| `upstream/main` | `upstream/main` | — | Read-only upstream release/dev mirror | Upstream (`v1.8.5`+ tagged) |
| `origin/main` | `origin/main` | — | Historical `v1.6.1` + PRs #1–#8 (`ec57bfa6`) archive | Frozen archive (untouched) |
| `upstream-pascal-sm61` | `origin/upstream-pascal-sm61` | `/opt/RustingStrata-upstream-pr` | Active PR #437 (`RustingStudio/RustingStrata#437`, `8bcf51ab`): base `sm_61` support, FP32 `mma16816` prefill, `32x16` `HD=256` tile | Open PR #437 (do not rename, delete, or mix private commits) |
| `pr/02-*` (future) | `origin/pr/02-*` | Temporary or `/opt/RustingStrata-upstream-pr` | Clean stacked PR branches cherry-picked from `p40-main` once ready for upstream review | Future queue after PR #437 |
| `p40-main` | `origin/p40-main` | `/opt/RustingStrata-p40` | Active P40 dev & deployment mainline: `v1.8.4` + PR #437 (`8bcf51ab`) + 8 Column C optimizations (`a804d291..b6e31b82`) | Active mainline |
| `colC-v1.8.3-p40` | `origin/colC-v1.8.3-p40` | `/opt/RustingStrata-colC` | Frozen `v1.8.3` Column C backup (`01fb95e3`) | Deployed binary backup (`/usr/local/bin/rustingstrata`, md5 `ec91b902`) |

> Note: Commit `3642d3ad` (8-key `HD=256` rotated-V fallback) from `colC-v1.8.3-p40` is intentionally omitted from `p40-main` because `8bcf51ab` uses the padded `32x16` / 64-thread `HD=256` tile, which fits both QSA `su[32]` and TurboKV `tro` inside Pascal's 48 KB limit.

## Standard Workflows

### 1. Syncing new upstream releases into `p40-main`
```bash
cd /opt/RustingStrata-p40
git fetch upstream
git rebase upstream/main   # or merge if keeping local merge history
```

### 2. Submitting an optimization from `p40-main` as a clean upstream PR (`pr/02-*`)
```bash
cd /opt/RustingStrata-upstream-pr
git fetch origin upstream
git checkout -b pr/02-pascal-decode-gemv origin/upstream-pascal-sm61
git cherry-pick <clean-commit-from-p40-main>
# Build & verify on P40, then push and open a stacked PR against PR #437 (or main once merged)
git push -u origin pr/02-pascal-decode-gemv
```

### 3. Updating stacked PRs after PR #437 merges into `upstream/main`
```bash
git fetch upstream
git rebase --onto upstream/main origin/upstream-pascal-sm61 pr/02-pascal-decode-gemv
git push --force-with-lease origin pr/02-pascal-decode-gemv
```
