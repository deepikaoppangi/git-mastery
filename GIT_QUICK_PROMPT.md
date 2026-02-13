# Git Quick Reference Prompt

Use this as a prompt or quick reference for Git commands.

## 🚀 First Time Setup (New Project → GitHub)

```bash
# 1. Initialize repository
git init

# 2. Add files
git add .

# 3. First commit
git commit -m "Initial commit"

# 4. Rename to main
git branch -M main

# 5. Add remote (after creating repo on GitHub)
git remote add origin https://github.com/USERNAME/REPO.git

# 6. Push to GitHub
git push -u origin main
```

## 📝 Daily Workflow

```bash
git status              # Check what changed
git add .               # Stage changes
git commit -m "msg"     # Commit
git push                # Push to GitHub
git pull                # Pull latest changes
```

## 🌿 Branch Management

```bash
# Create & switch to new branch
git checkout -b feature/new-feature

# Switch branch
git checkout branch-name

# List branches
git branch

# Delete branch
git branch -d branch-name
```

## 🔄 Pull Changes from Main to Your Branch

```bash
# Method 1: Merge (creates merge commit)
git checkout your-branch
git pull origin main

# Method 2: Rebase (cleaner, no merge commit)
git checkout your-branch
git rebase origin/main
```

## 🔀 Create New Branch from Latest Main

```bash
git checkout main
git pull origin main
git checkout -b new-branch
```

## 📤 Push to Different Branch

```bash
# Push current branch
git push

# Push specific branch
git push origin branch-name

# Push and set upstream
git push -u origin branch-name
```

## 🔧 Common Fixes

```bash
# Undo uncommitted changes
git restore file-name

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Save changes temporarily
git stash
git stash pop

# See history
git log --oneline
```

---

**Full Guide**: See `GIT_COMPLETE_GUIDE.md` for comprehensive documentation.
