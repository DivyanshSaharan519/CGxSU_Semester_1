# Git & GitHub Practical Exam Guide

Use a disposable practice folder. Do not experiment with destructive commands in important projects.

## 1. Verify and configure
```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
```

## 2. Initialize and commit
```bash
mkdir git-practice
cd git-practice
git init
echo "# Practice" > README.md
git status
git add README.md
git status
git commit -m "Add README"
git log --oneline
```

## 3. Inspect changes
```bash
git diff
git add README.md
git diff --staged
git status
```

## 4. Branch workflow
```bash
git branch
git switch -c feature-about
echo "About page" > about.txt
git add about.txt
git commit -m "Add about page"
git switch main
git merge feature-about
```
If your default branch is master, use that branch name.

## 5. Connect and push
Create an empty GitHub repository and use its actual URL:
```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote -v
git push -u origin main
```

## 6. Clone, fetch and pull
```bash
git clone https://github.com/USERNAME/REPOSITORY.git
git fetch origin
git pull origin main
```

## 7. .gitignore
Example:
```gitignore
node_modules/
.env
*.log
```
It ignores matching untracked files; it does not automatically untrack already committed files.

## 8. Tags and stash — if included
```bash
git stash
git stash list
git stash pop
git tag -a v1.0 -m "First version"
git show v1.0
```

## GitHub website tasks
1. Create a repository and explain public/private visibility.
2. Edit README and describe its purpose.
3. Create an Issue for a bug/task.
4. Create a branch and open a Pull Request.
5. Review a Pull Request.
6. Explain fork vs clone.
7. Explain Projects, Wiki and Pages.
8. Locate .github/workflows and explain a workflow if Actions is in scope.

## Practical checklist
- [ ] Initialize a repo and make commits.
- [ ] Show status and diff.
- [ ] Create, switch and merge a branch.
- [ ] Add remote and push.
- [ ] Clone a repository.
- [ ] Explain fetch vs pull.
- [ ] Create .gitignore.
- [ ] Explain Issues and Pull Requests.

Avoid reset --hard and force push unless explicitly required and you understand their effect. Confirm rebase, cherry-pick and merge-conflict scope with faculty.