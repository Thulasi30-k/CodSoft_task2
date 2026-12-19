A simple Git & GitHub workflow project.
### This project practices:
- Creating a Git repository and connecting it to GitHub
- Commits and branches
- Merge conflict resolution
- Pull requests and code review
- Branch protection

GitHub: https://github.com/Thulasi30-k/CodSoft_task2

## Branches

| Branch | Purpose |
|--------|---------|
| master | Main branch (protected) |
| dev | Development branch |
| test | Testing branch |
| feature/* | Feature branches |

## Workflow

feature/*  -->  dev  -->  test  -->  master

1. Create a feature branch from dev
2. Make changes and commit
3. Push the branch
4. Open a Pull Request to dev
5. Review and merge
6. Merge dev into test, then test into master
## Commands Used
# Setup
git init
git remote add origin https://github.com/Thulasi30-k/CodSoft_task2.git
git branch -M master
git push -u origin master
# Branches
git checkout -b dev
git checkout -b test
git checkout -b feature/add-login
# Commit
git add .
git commit -m "feat: add login feature"
git push -u origin feature/add-login
# Merge
git checkout feature/add-login
git merge dev
# Clean up
git branch -d feature/add-login
git push origin --delete feature/add-login
## Branch Protection
master branch is protected:
- Pull request required before merging
- At least 1 approval required
- No direct pushes
- No force pushes
- No deletions
