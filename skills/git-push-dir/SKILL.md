---
name: git-push-dir
description: >
  Push a local directory to a GitHub repository using `gh` CLI. Two modes:
  (A) Push directory contents as the repo root — for new or existing repos.
  (B) Push directory into a subdirectory of an existing repo — e.g. push a skill folder into repo's skills/ path.
  Handles repo creation, auth check, commit, and push automatically.
  Triggers: "push to github", "push directory to repo", "push folder to github",
  "add to repo", "upload to github", "put this in my repo", "push to skills/".
---

# Git Push Directory to GitHub

Push a local directory to a GitHub repo. Supports pushing as repo root or into a subdirectory of an existing repo.

## Prerequisites

Run before any operation:

```bash
gh auth status
```

**If authenticated** → proceed.

**If not authenticated** → stop and tell the user:

> Run `gh auth login` in your terminal and follow the browser prompts. Let me know when done.

Do NOT run `gh auth login` programmatically. Wait for user confirmation, then verify with `gh auth status`.

## Gather Info

Ask the user:
1. **Source**: Local directory path to push
2. **Mode**: Push as repo root (A) or into a subdirectory of existing repo (B)?
3. **Repo**: `{USER}/{REPO}` — new or existing?
4. **Target path** (mode B only): Destination path in repo, e.g. `skills/my-skill`
5. **Commit message**: Or use default

Get current GitHub username:

```bash
GH_USER=$(gh api user -q '.login')
```

---

## Mode A: Push Directory as Repo Root

Entire directory becomes the repo contents.

### A1: New repo (create + push)

```bash
cd /path/to/source-dir
git init
git add .
git commit -m "{COMMIT_MSG:-Add files}"
gh repo create {REPO} --public --source=. --remote=origin --push
```

### A2: Existing empty repo

```bash
cd /path/to/source-dir
git init
git add .
git commit -m "{COMMIT_MSG:-Add files}"
git branch -M main
git remote add origin https://github.com/{USER}/{REPO}.git
git push -u origin main
```

### A3: Overwrite existing repo contents

```bash
# Clone, replace contents, push
WORK=$(mktemp -d)
gh repo clone {USER}/{REPO} "$WORK"
cd "$WORK"

# Remove old contents (keep .git)
find . -maxdepth 1 ! -name '.git' ! -name '.' -exec rm -rf {} +

# Copy new contents
cp -a /path/to/source-dir/. .
git add -A
git commit -m "{COMMIT_MSG:-Update files}"
git push
cd - && rm -rf "$WORK"
```

---

## Mode B: Push Directory into Repo Subdirectory

Push source directory into a specific path inside an existing repo.

Example: push local `ghpages-deploy/` into repo's `skills/ghpages-deploy/`.

```bash
# Clone the repo
WORK=$(mktemp -d)
gh repo clone {USER}/{REPO} "$WORK"
cd "$WORK"

# Create target path and copy
mkdir -p {TARGET_PATH}
cp -a /path/to/source-dir/. {TARGET_PATH}/

git add -A
git commit -m "{COMMIT_MSG:-Add {TARGET_PATH}}"
git push
cd - && rm -rf "$WORK"
```

### Variant: Update existing subdirectory (clean replace)

```bash
WORK=$(mktemp -d)
gh repo clone {USER}/{REPO} "$WORK"
cd "$WORK"

# Remove old, copy new
rm -rf {TARGET_PATH}
mkdir -p {TARGET_PATH}
cp -a /path/to/source-dir/. {TARGET_PATH}/

git add -A
git commit -m "{COMMIT_MSG:-Update {TARGET_PATH}}"
git push
cd - && rm -rf "$WORK"
```

---

## Post-Push Verification

```bash
# Check latest commit
gh api repos/{USER}/{REPO}/commits/main -q '.sha[:7] + " " + .commit.message'

# List files at target path (mode B)
gh api repos/{USER}/{REPO}/contents/{TARGET_PATH} -q '.[].name'

# Open repo in browser
gh browse --repo {USER}/{REPO}
```

## Error Handling

| Error | Cause | Fix |
|-------|-------|-----|
| `repository not found` | Repo doesn't exist | Use mode A1 to create, or check repo name |
| `permission denied` | No write access | Check `gh auth status`, verify repo ownership |
| `non-fast-forward` | Remote has newer commits | Add `git pull --rebase` before push |
| `nothing to commit` | Source same as existing | Verify source path is correct |
| `repository already exists` | `gh repo create` on existing name | Use A2/A3 instead of A1 |

## Quick Reference

```bash
# Get current user
gh api user -q '.login'

# Create repo + push (new repo, from source dir)
gh repo create {REPO} --public --source=. --remote=origin --push

# Clone existing repo to temp dir
WORK=$(mktemp -d) && gh repo clone {USER}/{REPO} "$WORK"

# List repo contents at path
gh api repos/{USER}/{REPO}/contents/{PATH} -q '.[].name'

# Check if repo exists
gh repo view {USER}/{REPO} --json name -q '.name' 2>/dev/null && echo "exists" || echo "not found"
```
