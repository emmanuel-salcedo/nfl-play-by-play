# Git Repository Setup Guide

This guide will help you initialize the git repository and set up version control for the NFL Play-by-Play Overlay System.

## Prerequisites

1. **Install Git** (if not already installed):
   - Download from: https://git-scm.com/download/win
   - Or use: `winget install Git.Git` (Windows Package Manager)

2. **Verify Installation**:
   ```powershell
   git --version
   ```

## Initial Setup

### 1. Initialize Repository

```powershell
cd nfl-play-by-play-app
git init
```

### 2. Configure Git (if first time)

```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 3. Create Initial Commit

```powershell
# Stage all files
git add .

# Create initial commit
git commit -m "chore: Initial project setup with PRD and implementation plan"
```

### 4. Set Up Branch Structure

```powershell
# Create and switch to develop branch
git checkout -b develop

# Create initial commit on develop
git commit --allow-empty -m "chore: Initialize develop branch"
```

### 5. Create First Feature Branch (Optional)

```powershell
# Switch back to develop
git checkout develop

# Create feature branch for Phase 1
git checkout -b feature/phase-1-foundation
```

## Branch Structure

- **`main`** - Production-ready code
- **`develop`** - Integration branch
- **`feature/<name>`** - Feature branches
- **`hotfix/<issue>`** - Critical fixes
- **`release/v<version>`** - Release preparation

## Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Examples:**
```powershell
git commit -m "feat(poller): Add Sportradar API client with rate limiting"
git commit -m "fix(tokenizer): Correct player name extraction regex"
git commit -m "docs(README): Add Docker deployment instructions"
```

## Version Tagging

When ready to tag a release:

```powershell
# Tag current commit
git tag -a v0.1.0 -m "Release v0.1.0: Initial project setup"

# Push tags (when remote is set up)
git push origin --tags
```

## Remote Repository (Optional)

If you want to push to GitHub/GitLab:

```powershell
# Add remote
git remote add origin <repository-url>

# Push main branch
git checkout main
git push -u origin main

# Push develop branch
git checkout develop
git push -u origin develop
```

## Quick Reference

```powershell
# Check status
git status

# View commit history
git log --oneline

# View branches
git branch -a

# Switch branches
git checkout <branch-name>

# Merge feature branch
git checkout develop
git merge feature/phase-1-foundation

# View changes
git diff
```

## Next Steps

1. Initialize the repository using the commands above
2. Start working on Phase 1 features
3. Commit changes frequently with descriptive messages
4. Update CHANGELOG.md when making releases
5. Tag releases with version numbers

