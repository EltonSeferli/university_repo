# Git and GitHub Glossary

This glossary provides quick references and plain-language definitions for essential Git and GitHub terms used throughout this project.

---

### 1. Repository (Repo)
* **Definition:** A digital folder or storage space where your project's files and the entire history of their changes are kept.
* **Example:** The central project folder on GitHub hosting this teamwork assignment is a repository.

### 2. Fork
* **Definition:** A complete personal copy of someone else's repository created under your own GitHub account.
* **Example:** You fork the main team repository so you can freely experiment and make changes without breaking the original codebase.

### 3. Clone
* **Definition:** Downloading a copy of a remote repository from GitHub onto your local computer to work on it offline.
* **Example:** Running `git clone https://github.com/your-username/repo-name.git` copies the project files to your desktop.

### 4. Remote
* **Definition:** A version of your repository that is hosted on the internet or a network, usually on GitHub.
* **Example:** Your repository has two remotes configured: `origin` (your fork) and `upstream` (the main project).

### 5. Main (Branch)
* **Definition:** The default, primary branch in a repository that contains the official, stable, and production-ready code.
* **Example:** After a feature is fully completed and reviewed, its code is merged back into the `main` branch.

### 6. Commit
* **Definition:** A snapshot or saved state of your files at a specific point in time, recorded into the repository history.
* **Example:** Running `git commit -m "docs: add GLOSSARY.md"` saves your glossary changes with a descriptive message.

### 7. Staging Area (Index)
* **Definition:** An intermediate phase where you prepare and gather modified files before officially saving them into a commit.
* **Example:** Running `git add GLOSSARY.md` puts the file in the staging area, marking it ready to be committed.

### 8. Pull Request (PR)
* **Definition:** A submission on GitHub that proposes changes you made in a branch and requests a teammate to review and merge them into the main repository.
* **Example:** You open a PR titled `feat: add GLOSSARY.md` to ask your team to merge your new glossary file.

### 9. Upstream
* **Definition:** The short-name pointer referencing the original central repository from which you originally forked your project.
* **Example:** You fetch updates from `upstream` to get the latest code merged by your teammates.

### 10. Rebase
* **Definition:** A Git operation that reapplies commits from your current branch on top of another base tip, creating a clean and linear history.
* **Example:** Running `git rebase upstream/main` integrates the latest main changes into your feature branch seamlessly.
