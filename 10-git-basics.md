# Git Basics

A practical reference for everyday Git workflows — from setup to advanced undo operations.

---

## 1. Initial Setup

Configure your identity before making any commits. These values are embedded in every commit you create.

```bash
git config --global user.name "Jane Doe"
git config --global user.email "jane@example.com"

# Set default branch name to 'main'
git config --global init.defaultBranch main

# Set preferred editor (e.g. VS Code)
git config --global core.editor "code --wait"

# List all config values and their source files
git config --list --show-origin
```

| Scope      | Flag        | File location                  |
|------------|-------------|--------------------------------|
| System     | `--system`  | `/etc/gitconfig`               |
| User       | `--global`  | `~/.gitconfig`                 |
| Repository | `--local`   | `.git/config` (default)        |

---

## 2. Creating & Cloning Repos

```bash
# Initialize a new repo in the current directory
git init

# Initialize with an explicit branch name
git init -b main

# Clone a remote repo into a new directory
git clone https://github.com/user/repo.git

# Clone into a specific directory name
git clone https://github.com/user/repo.git my-project

# Clone a single branch (faster for large repos)
git clone --branch develop --single-branch https://github.com/user/repo.git

# Shallow clone — only the latest N commits
git clone --depth 1 https://github.com/user/repo.git
```

---

## 3. Basic Workflow

```bash
# Show working tree status
git status
git status -s          # Short format: M=modified, A=added, ??=untracked

# Stage files
git add file.txt       # Stage a specific file
git add src/           # Stage an entire directory
git add .              # Stage all changes in the current directory
git add -p             # Interactively stage hunks (patch mode)

# Commit staged changes
git commit -m "feat: add login endpoint"

# Stage all tracked files and commit in one step
git commit -am "fix: correct off-by-one error"

# Push to a remote branch
git push origin main

# Push and set upstream tracking (first push of a new branch)
git push -u origin feature/my-feature

# Pull latest changes (fetch + merge)
git pull origin main
```

---

## 4. Branching

```bash
# List local branches (* marks current)
git branch

# List all branches including remote-tracking
git branch -a

# Create a new branch
git branch feature/login

# Create and switch to a new branch (classic)
git checkout -b feature/login

# Create and switch to a new branch (modern, Git >= 2.23)
git switch -c feature/login

# Switch to an existing branch
git switch main
git checkout main      # classic equivalent

# Merge a branch into the current branch
git merge feature/login

# Merge without fast-forward (preserves branch history)
git merge --no-ff feature/login

# Delete a fully merged branch
git branch -d feature/login

# Force-delete an unmerged branch
git branch -D feature/login

# Delete a remote branch
git push origin --delete feature/login
```

---

## 5. Viewing History

```bash
# Compact one-line log
git log --oneline

# Graph view showing branch topology
git log --oneline --graph --all --decorate

# Show last N commits
git log -5

# Filter by author
git log --author="Jane"

# Filter by date range
git log --since="2024-01-01" --until="2024-06-30"

# Show changes introduced by each commit
git log -p

# Show diff between working tree and last commit
git diff

# Show diff between staging area and last commit
git diff --staged

# Show diff between two branches
git diff main..feature/login

# Show a specific commit (metadata + diff)
git show a1b2c3d

# Show only the files changed in a commit
git show --stat a1b2c3d
```

---

## 6. Undoing Changes

### Restore (safe — does not move HEAD)

```bash
# Discard unstaged changes in a file (restores from index)
git restore file.txt

# Unstage a file (keep working tree changes)
git restore --staged file.txt

# Restore a file from a specific commit
git restore --source=HEAD~2 file.txt
```

### Reset (moves HEAD, use with care on shared branches)

```bash
# Undo last commit, keep changes staged
git reset --soft HEAD~1

# Undo last commit, keep changes unstaged (default)
git reset --mixed HEAD~1

# Undo last commit, discard all changes permanently
git reset --hard HEAD~1

# Unstage a file without touching the working tree
git reset HEAD file.txt
```

| Mode      | HEAD moves | Index (staging) | Working tree |
|-----------|------------|-----------------|--------------|
| `--soft`  | Yes        | Unchanged        | Unchanged    |
| `--mixed` | Yes        | Reset            | Unchanged    |
| `--hard`  | Yes        | Reset            | Reset        |

### Revert (safe for shared history — creates a new commit)

```bash
# Create a new commit that undoes the given commit
git revert a1b2c3d

# Revert without opening the editor
git revert --no-edit a1b2c3d
```

### Stash (temporarily shelve work in progress)

```bash
# Stash current changes
git stash

# Stash with a descriptive message
git stash push -m "WIP: payment form validation"

# List all stashes
git stash list

# Apply most recent stash (keeps it in the list)
git stash apply

# Apply and remove most recent stash
git stash pop

# Apply a specific stash
git stash apply stash@{2}

# Drop a specific stash
git stash drop stash@{0}

# Clear all stashes
git stash clear
```

---

## 7. Remote Management

```bash
# Show remote URLs
git remote -v

# Add a new remote
git remote add origin https://github.com/user/repo.git

# Add a second remote (e.g. upstream for a fork)
git remote add upstream https://github.com/original/repo.git

# Change a remote's URL
git remote set-url origin git@github.com:user/repo.git

# Remove a remote
git remote remove upstream

# Fetch all remotes without merging
git fetch --all

# Fetch a specific remote
git fetch origin

# Pull with rebase instead of merge (cleaner linear history)
git pull --rebase origin main

# Set rebase as the default pull strategy
git config --global pull.rebase true
```

---

## 8. Tags

```bash
# List all tags
git tag

# Create a lightweight tag at HEAD
git tag v1.0.0

# Create an annotated tag (includes tagger, date, message)
git tag -a v1.0.0 -m "Release version 1.0.0"

# Tag a specific past commit
git tag -a v0.9.0 a1b2c3d -m "Beta release"

# Show tag details and the tagged commit
git show v1.0.0

# Push a single tag to remote
git push origin v1.0.0

# Push all local tags to remote
git push --tags

# Delete a local tag
git tag -d v1.0.0

# Delete a remote tag
git push origin --delete v1.0.0
```

---

## 9. .gitignore

### Syntax

| Pattern          | Meaning                                        |
|------------------|------------------------------------------------|
| `*.log`          | Ignore all `.log` files anywhere               |
| `build/`         | Ignore the entire `build` directory            |
| `!important.log` | Un-ignore a previously ignored file            |
| `doc/**/*.pdf`   | Ignore `.pdf` files anywhere under `doc/`      |
| `**/temp`        | Ignore `temp` files/dirs at any depth          |
| `/TODO`          | Ignore only `TODO` in the repo root            |

### Example `.gitignore`

```
# Dependencies
node_modules/
vendor/

# Build output
dist/
build/
*.o
*.class

# Secrets
.env
.env.local
*.pem
*.key

# OS files
.DS_Store
Thumbs.db

# Editor directories
.idea/
.vscode/
*.swp
```

### Untrack an already-tracked file

If a file was committed before being added to `.gitignore`, Git still tracks it. Remove it from the index without deleting it from disk:

```bash
# Untrack a single file
git rm --cached secrets.env

# Untrack an entire directory recursively
git rm -r --cached node_modules/

# Then commit the removal
git commit -m "chore: untrack node_modules"
```

---

## 10. Useful One-Liners

```bash
# Amend the last commit message (before pushing)
git commit --amend -m "fix: correct typo in commit message"

# Add forgotten files to the last commit without changing the message
git add forgotten.txt && git commit --amend --no-edit

# Delete a remote branch
git push origin --delete feature/old-feature

# Show who last changed each line of a file
git blame -L 10,20 src/main.py       # lines 10–20 only
git blame --follow src/main.py       # follow file renames

# Cherry-pick a specific commit onto the current branch
git cherry-pick a1b2c3d

# Cherry-pick a range of commits
git cherry-pick a1b2c3d..f6e5d4c

# Find which commit introduced a bug (binary search)
git bisect start
git bisect bad                       # current commit is bad
git bisect good v1.0.0               # last known good tag
# Git checks out midpoints; mark each as good/bad until found
git bisect reset                     # exit bisect mode

# Show all commits that changed a specific file
git log --follow -- path/to/file.txt

# Count commits per author
git shortlog -sn --all

# Clean untracked files (dry run first!)
git clean -nd                        # dry run: show what would be deleted
git clean -fd                        # delete untracked files and directories
```

---

## 11. Common Gotchas

### Pushing to the wrong branch
Always verify your current branch before pushing:
```bash
git branch            # confirm current branch
git push origin HEAD  # push current branch without hard-coding its name
```

### Merge conflicts
When `git merge` or `git pull` reports conflicts:
```bash
# 1. Open conflicted files and resolve the <<<<<<<, =======, >>>>>>> markers
# 2. Stage resolved files
git add resolved-file.txt
# 3. Complete the merge
git commit
# Or abort and return to pre-merge state
git merge --abort
```

### Detached HEAD state
Occurs when you check out a specific commit, tag, or remote branch directly instead of a local branch:
```bash
git checkout a1b2c3d        # → detached HEAD

# Any commits made here are not reachable from any branch.
# To save your work, create a branch immediately:
git switch -c rescue/my-work
```

### Force push dangers
`git push --force` rewrites remote history and destroys other contributors' work. Prefer the safer alternative:
```bash
# Fails if anyone else has pushed since your last pull
git push --force-with-lease origin feature/my-branch
```
Never force-push to `main` or `master` on shared repositories.

### LF/CRLF line ending issues
Mixed line endings cause spurious diffs and break scripts on some platforms.
```bash
# Windows: convert to LF on commit, CRLF on checkout
git config --global core.autocrlf true

# macOS/Linux: convert to LF on commit, leave alone on checkout
git config --global core.autocrlf input

# Disable conversion entirely (handle via .editorconfig instead)
git config --global core.autocrlf false
```
Commit a `.gitattributes` file at the repo root to enforce consistent behavior across all contributors:
```
* text=auto
*.sh text eol=lf
*.bat text eol=crlf
*.png binary
```

### Accidentally committed sensitive data
Removing a secret from history requires rewriting it — `git rm` alone is not enough:
```bash
# Modern approach (requires git-filter-repo, install via pip)
pip install git-filter-repo
git filter-repo --path secrets.env --invert-paths

# Then force-push all branches and rotate the exposed credentials immediately
```
