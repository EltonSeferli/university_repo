# Contributing Guide

Welcome to the project! Follow these simple steps and rules to contribute efficiently to our repository.

---

## 1. Getting Started
1. **Fork** the central repository to your personal GitHub account.
2. **Clone** your fork locally:  
   `git clone https://github.com/YOUR_USERNAME/REPO_NAME.git`
3. Add the central repository as your `upstream` remote:  
   `git remote add upstream https://github.com/ORIGINAL_OWNER/REPO_NAME.git`

## 2. Branching Rules
Always create a new branch from an updated `main` branch before starting any task:
```bash
git checkout main
git pull upstream main
git checkout -b type/short-description
Use the following branch naming patterns: feat/, fix/, docs/, refactor/, or chore/.

## 3. Commit Rules
We strictly follow the Conventional Commits format. Write messages in lowercase, present tense, and without a period:

Pattern: type(scope): short description

Example: feat(readme): add common mistakes section

## 4. Pull Request (PR) & Review Process
1. Push your branch to your origin fork: git push -u origin branch-name

2. Open a Pull Request targeting the main branch of the original upstream repository.

3. Use the provided template to explain What you changed and Why.

4. Link your related Issue by writing Closes #ISSUE_NUMBER in the description.

5. Assign at least one teammate as a Reviewer.

6. Do not merge your own PR. Wait for a team member to review and approve it.
