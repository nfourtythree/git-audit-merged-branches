# git-audit-merged-branches

A Bash script that audits local Git branches to identify which ones have been merged into a default branch and whether they are included in any version tags. Useful for cleaning up stale branches after a release cycle.

## What It Does

For each local branch, the script:

1. Checks if the branch's latest commit is an ancestor of the default branch (i.e., has been merged).
2. If merged, checks whether any version tags on the default branch contain that commit.
3. Groups and reports results in three sections with colour-coded output:
   - ✅ **Merged & Tagged** — Branch is merged and covered by one or more version tags (shows tag range).
   - ⚠️ **Merged but Untagged** — Branch is merged but not included in any version tag.
   - ❌ **Not Merged** — Branch has not been merged into the default branch at all.

Each branch entry also shows:
- The **last commit date** (relative, e.g. `3 months ago`)
- The **last commit author**
- A **`[local only]` marker** when no remote tracking branch is configured

A **summary line** is printed at the end with totals for each group.

## Usage

```bash
./git-audit-merged-branches [-b default_branch] [-t tag_pattern] [-e branch] [--no-fetch] [--plain]
```

### Options

| Flag | Description | Default |
|------|-------------|---------|
| `-b <branch>` | The default/release branch to check against | `5.x` |
| `-t <pattern>` | Glob pattern for version tags to consider | `5.*` |
| `-e <branch>` | Exclude a branch from the check (can be repeated) | — |
| `--no-fetch` | Skip `git fetch --tags` (faster for local-only runs) | off |
| `--plain` | Strip colour and emoji for use in CI or scripts | off |
| `-h`, `--help` | Show help message | — |

### Examples

Run with defaults:
```bash
./git-audit-merged-branches
```

Check against a different branch and tag pattern:
```bash
./git-audit-merged-branches -b main -t "v2.*"
```

Skip fetching remote tags:
```bash
./git-audit-merged-branches --no-fetch
```

Plain output for use in CI:
```bash
./git-audit-merged-branches --plain
```

Exclude specific branches:
```bash
./git-audit-merged-branches -e develop -e staging
```

## Example Output

```
Fetching tags...

Repository: my-project
Default branch: 5.x  Tag pattern: 5.*

── Merged & Tagged (2) ──────────────────────────────────────────
✓ bugfix/header        5.1.0 … 5.3.2
  3 months ago by Alice
✓ feature/login        5.2.0
  5 months ago by Bob [local only]

── Merged but Untagged (1) ──────────────────────────────────────
✗ experiment/dark-mode  Not included in any version tag
  6 months ago by Alice

── Not Merged (1) ───────────────────────────────────────────────
✗ wip/refactor          Not merged into 5.x
  2 weeks ago by Charlie

Summary: 4 branches — 2 merged & tagged, 1 merged but untagged, 1 not merged
```

## Requirements

- **Git** must be installed and available in your `PATH`.
- The script must be run from within a Git repository.
- Remote tags are fetched automatically via `git fetch --tags` at the start (use `--no-fetch` to skip).

## Installation

```bash
# Clone or copy the script, then make it executable
chmod +x git-audit-merged-branches

# Optionally move it somewhere on your PATH
mv git-audit-merged-branches /usr/local/bin/
```

## License

MIT License
