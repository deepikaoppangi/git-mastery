# Complete Git Guide: From Beginner to Expert

## Table of Contents
1. [Initial Setup](#initial-setup)
2. [Basic Workflow (First Time)](#basic-workflow-first-time)
3. [Daily Workflow](#daily-workflow)
4. [Branch Management](#branch-management)
5. [Merging & Pulling Changes](#merging--pulling-changes)
6. [Advanced Commands](#advanced-commands)
7. [Common Scenarios](#common-scenarios)
8. [Troubleshooting](#troubleshooting)
9. [Expert-Level Commands](#expert-level-commands)

---

## Initial Setup

### 1. Install Git (if not installed)
```bash
# Check if Git is installed
git --version

# If not installed, download from: https://git-scm.com/downloads
```

### 2. Configure Git (First Time Only)
```bash
# Set your name
git config --global user.name "Your Name"

# Set your email
git config --global user.email "your.email@example.com"

# Set default branch name to 'main'
git config --global init.defaultBranch main

# Set default editor (optional)
git config --global core.editor "code --wait"  # VS Code
# or
git config --global core.editor "notepad"  # Notepad (Windows)
```

### 3. Check Configuration
```bash
git config --list
```

---

## Basic Workflow (First Time)

### Scenario: You just created a new codebase and want to push to GitHub

#### Step 1: Initialize Git Repository
```bash
# Navigate to your project folder
cd C:\Users\deepi\Downloads\featureagent

# Initialize Git repository
git init
```

#### Step 2: Create .gitignore (if not exists)
```bash
# Create .gitignore file to exclude unnecessary files
# (Usually already created, but if not, create it manually)
```

#### Step 3: Add All Files
```bash
# Add all files to staging area
git add .

# Or add specific files
git add file1.py file2.py

# Or add all files in a directory
git add app/
```

#### Step 4: Check Status
```bash
# See what files are staged/unstaged
git status
```

#### Step 5: Create First Commit
```bash
# Commit with message
git commit -m "Initial commit: Project description"

# Or with detailed message
git commit -m "Initial commit

- Added FastAPI application
- Added LLM service integration
- Added Confluence service
- Added documentation"
```

#### Step 6: Rename Branch to Main (if needed)
```bash
# Check current branch name
git branch

# Rename to main (if on master)
git branch -M main
```

#### Step 7: Create GitHub Repository
1. Go to https://github.com/new
2. Repository name: `your-repo-name`
3. Visibility: Private/Public
4. **DO NOT** initialize with README, .gitignore, or license
5. Click "Create repository"

#### Step 8: Connect Local Repository to GitHub
```bash
# Add remote repository (replace YOUR_USERNAME and REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Verify remote was added
git remote -v
```

#### Step 9: Push to GitHub
```bash
# Push to main branch
git push -u origin main

# After first push, you can use just:
git push
```

---

## Daily Workflow

### Making Changes and Pushing

#### 1. Check Current Status
```bash
git status
```

#### 2. See What Changed
```bash
# See changes in files
git diff

# See changes in staged files
git diff --staged

# See brief summary
git status -s
```

#### 3. Add Changes
```bash
# Add all changes
git add .

# Add specific file
git add app/main.py

# Add all files of a type
git add *.py

# Add interactively (choose what to add)
git add -i
```

#### 4. Commit Changes
```bash
# Simple commit
git commit -m "Fix bug in authentication"

# Commit with detailed message
git commit -m "Fix authentication bug

- Fixed token validation issue
- Added error handling
- Updated tests"

# Add and commit in one step (only for tracked files)
git commit -am "Quick fix"
```

#### 5. Push to GitHub
```bash
# Push to current branch
git push

# Push to specific branch
git push origin branch-name

# Push and set upstream
git push -u origin branch-name
```

#### 6. Pull Latest Changes (Before Pushing)
```bash
# Pull latest changes from remote
git pull

# Pull from specific branch
git pull origin main

# Pull with rebase (cleaner history)
git pull --rebase
```

---

## Branch Management

### Creating Branches

#### Create and Switch to New Branch
```bash
# Create new branch and switch to it
git checkout -b feature/new-feature

# Or using newer command
git switch -c feature/new-feature

# Create branch from specific commit
git checkout -b new-branch commit-hash
```

#### Create Branch Without Switching
```bash
# Create branch but stay on current branch
git branch feature/new-feature

# Then switch to it later
git checkout feature/new-feature
# or
git switch feature/new-feature
```

### Switching Branches

```bash
# Switch to existing branch
git checkout branch-name

# Or using newer command
git switch branch-name

# Switch to previous branch
git checkout -
```

### Listing Branches

```bash
# List local branches
git branch

# List all branches (local + remote)
git branch -a

# List remote branches
git branch -r

# List branches with last commit info
git branch -v

# List branches merged into current branch
git branch --merged

# List branches not merged into current branch
git branch --no-merged
```

### Deleting Branches

```bash
# Delete local branch (must be on different branch)
git branch -d branch-name

# Force delete local branch
git branch -D branch-name

# Delete remote branch
git push origin --delete branch-name
```

### Renaming Branches

```bash
# Rename current branch
git branch -m new-branch-name

# Rename different branch
git branch -m old-name new-name

# Rename remote branch (3 steps)
git branch -m old-name new-name
git push origin -u new-name
git push origin --delete old-name
```

---

## Merging & Pulling Changes

### Pulling Changes from Main to Your Branch

#### Scenario 1: You're on a feature branch and want latest main changes

```bash
# Method 1: Merge (creates merge commit)
# Step 1: Switch to your branch
git checkout feature/your-branch

# Step 2: Fetch latest changes
git fetch origin

# Step 3: Merge main into your branch
git merge origin/main

# Or in one command
git pull origin main
```

```bash
# Method 2: Rebase (cleaner history, no merge commit)
# Step 1: Switch to your branch
git checkout feature/your-branch

# Step 2: Rebase onto main
git rebase origin/main

# If conflicts occur, resolve them then:
git add .
git rebase --continue

# To abort rebase
git rebase --abort
```

#### Scenario 2: Create New Branch from Latest Main

```bash
# Step 1: Switch to main
git checkout main

# Step 2: Pull latest changes
git pull origin main

# Step 3: Create new branch from updated main
git checkout -b feature/new-branch
```

#### Scenario 3: Pull Changes from Another Branch

```bash
# Pull changes from branch-name into current branch
git pull origin branch-name

# Or merge specific branch
git merge branch-name
```

### Merging Branches

#### Merge Feature Branch into Main

```bash
# Step 1: Switch to main
git checkout main

# Step 2: Pull latest main
git pull origin main

# Step 3: Merge feature branch
git merge feature/your-branch

# Step 4: Push to GitHub
git push origin main
```

#### Merge with No Fast-Forward (Creates Merge Commit)

```bash
git merge --no-ff feature/your-branch -m "Merge feature branch"
```

#### Squash Merge (Combine All Commits into One)

```bash
git merge --squash feature/your-branch
git commit -m "Add feature from feature/your-branch"
```

---

## Advanced Commands

### Stashing Changes

```bash
# Save current changes temporarily
git stash

# Save with message
git stash save "Work in progress"

# List stashes
git stash list

# Apply most recent stash
git stash apply

# Apply specific stash
git stash apply stash@{0}

# Apply and remove from stash
git stash pop

# Delete stash
git stash drop stash@{0}

# Delete all stashes
git stash clear

# See what's in stash
git stash show

# See detailed diff
git stash show -p
```

### Viewing History

```bash
# View commit history
git log

# One line per commit
git log --oneline

# Graph view
git log --graph --oneline --all

# Last N commits
git log -5

# Search in commit messages
git log --grep="bug fix"

# Search by author
git log --author="John"

# Search by date
git log --since="2024-01-01" --until="2024-12-31"

# See what changed in a commit
git show commit-hash

# See file history
git log --follow app/main.py
```

### Undoing Changes

#### Undo Uncommitted Changes

```bash
# Discard changes in working directory (DANGEROUS - loses changes)
git checkout -- file-name

# Or using newer command
git restore file-name

# Discard all uncommitted changes
git checkout -- .

# Unstage file (keep changes)
git reset HEAD file-name

# Or using newer command
git restore --staged file-name
```

#### Undo Commits

```bash
# Undo last commit, keep changes staged
git reset --soft HEAD~1

# Undo last commit, keep changes unstaged
git reset --mixed HEAD~1
# or
git reset HEAD~1

# Undo last commit, discard all changes (DANGEROUS)
git reset --hard HEAD~1

# Undo last N commits
git reset --soft HEAD~N
```

#### Amend Last Commit

```bash
# Add more changes to last commit
git add .
git commit --amend

# Change commit message only
git commit --amend -m "New message"

# Don't change commit message
git commit --amend --no-edit
```

### Comparing Changes

```bash
# Compare working directory with last commit
git diff

# Compare staged changes with last commit
git diff --staged

# Compare two commits
git diff commit1 commit2

# Compare two branches
git diff branch1 branch2

# Compare specific file
git diff branch1 branch2 -- file-name
```

### Remote Repository Management

```bash
# List remotes
git remote -v

# Add remote
git remote add origin https://github.com/user/repo.git

# Remove remote
git remote remove origin

# Rename remote
git remote rename old-name new-name

# Update remote URL
git remote set-url origin https://github.com/user/new-repo.git

# Fetch from remote (doesn't merge)
git fetch origin

# Fetch all remotes
git fetch --all

# See remote branches
git branch -r

# Track remote branch locally
git checkout -b local-branch origin/remote-branch
```

---

## Common Scenarios

### Scenario 1: You Made Changes on Wrong Branch

```bash
# Method 1: Stash, switch, apply
git stash
git checkout correct-branch
git stash pop

# Method 2: Create new branch from current changes
git checkout -b correct-branch
git add .
git commit -m "Changes"
```

### Scenario 2: You Committed to Wrong Branch

```bash
# Step 1: Note the commit hash
git log --oneline

# Step 2: Switch to correct branch
git checkout correct-branch

# Step 3: Cherry-pick the commit
git cherry-pick commit-hash

# Step 4: Go back and remove from wrong branch
git checkout wrong-branch
git reset --hard HEAD~1
```

### Scenario 3: You Want to Update Fork from Original Repo

```bash
# Add original repo as upstream
git remote add upstream https://github.com/original-owner/repo.git

# Fetch upstream changes
git fetch upstream

# Merge upstream main into your main
git checkout main
git merge upstream/main

# Push to your fork
git push origin main
```

### Scenario 4: Resolve Merge Conflicts

```bash
# When conflict occurs during merge
# Step 1: See conflicted files
git status

# Step 2: Open files and resolve conflicts
# Look for <<<<<<< HEAD, =======, >>>>>>> branch-name

# Step 3: After resolving, mark as resolved
git add resolved-file.py

# Step 4: Complete merge
git commit

# Or abort merge
git merge --abort
```

### Scenario 5: You Pushed Wrong Changes

```bash
# If you haven't pushed yet, just reset
git reset --hard HEAD~1

# If already pushed, create new commit to fix
# Make changes, then:
git add .
git commit -m "Fix previous mistake"
git push

# Or revert the commit (creates new commit undoing changes)
git revert commit-hash
git push
```

### Scenario 6: You Want to Move Uncommitted Changes to New Branch

```bash
# Create new branch with current changes
git checkout -b new-branch

# Changes come with you automatically
git add .
git commit -m "Changes"
```

---

## Troubleshooting

### Common Issues

#### Issue: "Your branch is ahead of 'origin/main' by X commits"

```bash
# Just push your commits
git push origin main
```

#### Issue: "Your branch is behind 'origin/main' by X commits"

```bash
# Pull latest changes
git pull origin main
```

#### Issue: "Updates were rejected because the remote contains work"

```bash
# Pull first, then push
git pull origin main
# Resolve conflicts if any
git push origin main

# Or force push (DANGEROUS - only if you're sure)
git push --force origin main
```

#### Issue: "fatal: refusing to merge unrelated histories"

```bash
# When merging branches with different histories
git pull origin main --allow-unrelated-histories
```

#### Issue: Accidentally Deleted Branch

```bash
# Find the commit hash
git reflog

# Recreate branch from commit
git checkout -b branch-name commit-hash
```

#### Issue: Want to Start Fresh but Keep Some Files

```bash
# Remove all files from Git but keep locally
git rm -r --cached .

# Re-add files you want
git add file1.py file2.py
git commit -m "Clean up repository"
```

---

## Expert-Level Commands

### Interactive Rebase

```bash
# Rebase last N commits interactively
git rebase -i HEAD~N

# Commands in rebase:
# pick - use commit as-is
# reword - change commit message
# edit - modify commit
# squash - combine with previous commit
# drop - remove commit
```

### Cherry-Picking

```bash
# Apply specific commit to current branch
git cherry-pick commit-hash

# Apply multiple commits
git cherry-pick commit1 commit2 commit3

# Apply range of commits
git cherry-pick commit1^..commit3

# Apply without committing
git cherry-pick -n commit-hash
```

### Reflog (Recovery Tool)

```bash
# See all Git operations history
git reflog

# Recover deleted branch
git checkout -b recovered-branch HEAD@{5}

# Reset to specific reflog entry
git reset --hard HEAD@{2}
```

### Submodules

```bash
# Add submodule
git submodule add https://github.com/user/repo.git path/to/submodule

# Initialize submodules
git submodule init
git submodule update

# Or both at once
git submodule update --init --recursive

# Update submodule to latest
cd path/to/submodule
git pull origin main
cd ..
git add path/to/submodule
git commit -m "Update submodule"
```

### Hooks

```bash
# Pre-commit hook example (create .git/hooks/pre-commit)
#!/bin/sh
# Run tests before commit
npm test

# Make executable
chmod +x .git/hooks/pre-commit
```

### Bisect (Find Bug)

```bash
# Start bisect
git bisect start

# Mark current commit as bad
git bisect bad

# Mark a known good commit
git bisect good commit-hash

# Git will checkout commits, you test and mark good/bad
git bisect good  # or git bisect bad

# When found, reset
git bisect reset
```

### Worktree (Multiple Working Directories)

```bash
# Create new worktree (checkout branch in different folder)
git worktree add ../feature-branch feature-branch

# List worktrees
git worktree list

# Remove worktree
git worktree remove ../feature-branch
```

### Advanced Logging

```bash
# Show commits that changed specific lines
git log -L 10,20:file.py

# Show file at specific commit
git show commit-hash:file.py

# Show who changed what line
git blame file.py

# Show statistics
git log --stat
git log --shortstat
```

### Tags

```bash
# Create lightweight tag
git tag v1.0.0

# Create annotated tag
git tag -a v1.0.0 -m "Release version 1.0.0"

# List tags
git tag

# Push tags
git push origin v1.0.0

# Push all tags
git push origin --tags

# Delete tag
git tag -d v1.0.0
git push origin --delete v1.0.0
```

### Aliases (Shortcuts)

```bash
# Create alias
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual '!gitk'

# Use alias
git st  # instead of git status
```

### Partial Staging

```bash
# Stage specific lines in a file
git add -p file.py

# Interactive staging (choose what to stage)
git add -i
```

### Archive Repository

```bash
# Create zip archive
git archive --format=zip --output=repo.zip main

# Create tar archive
git archive --format=tar --output=repo.tar main
```

---

## Quick Reference Cheat Sheet

### Most Common Commands
```bash
git status              # Check status
git add .               # Stage all changes
git commit -m "msg"     # Commit changes
git push                # Push to remote
git pull                # Pull from remote
git log --oneline       # View history
git branch              # List branches
git checkout -b name    # Create & switch branch
git merge branch        # Merge branch
```

### Emergency Commands
```bash
git stash               # Save changes temporarily
git reset --hard HEAD   # Discard all changes (DANGEROUS)
git reflog              # Recovery tool
git cherry-pick hash    # Apply specific commit
```

---

## Best Practices

1. **Commit Often**: Small, logical commits
2. **Write Good Messages**: Clear, descriptive commit messages
3. **Pull Before Push**: Always pull before pushing
4. **Use Branches**: Don't work directly on main
5. **Review Changes**: Use `git diff` before committing
6. **Don't Force Push**: Avoid `--force` on shared branches
7. **Keep Main Clean**: Only merge tested code to main
8. **Use .gitignore**: Exclude unnecessary files

---

## Common Workflows

### Feature Branch Workflow
```bash
git checkout main
git pull origin main
git checkout -b feature/new-feature
# Make changes
git add .
git commit -m "Add new feature"
git push -u origin feature/new-feature
# Create PR on GitHub, then:
git checkout main
git pull origin main
git merge feature/new-feature
git push origin main
```

### Hotfix Workflow
```bash
git checkout main
git pull origin main
git checkout -b hotfix/critical-bug
# Fix bug
git add .
git commit -m "Fix critical bug"
git push -u origin hotfix/critical-bug
# Merge to main and release branch
```

---

**Remember**: When in doubt, use `git status` to see what's happening!
