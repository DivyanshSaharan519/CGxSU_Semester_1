# Git & GitHub Practical Exam — Zero to Hero

**Goal:** Understand version control and confidently perform the basic Git-to-GitHub workflow in a terminal.

## 1. Understand the difference
- Git is a version control system that tracks changes in files.
- GitHub is an online platform for hosting Git repositories and collaborating.
- Repository (repo) = project files plus their version history.
- Working directory = files you are editing.
- Staging area = changes selected for the next commit.
- Commit = saved snapshot in project history.

## 2. Installation and first-time configuration
Check installation:
```bash
git --version
```
Set your identity (use your own GitHub details):
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list
```

## 3. Create a local repository
```bash
mkdir git-practice
cd git-practice
git init
git status
```
- `git init` starts a repository in the current folder.
- `git status` shows changed, staged and untracked files.

## 4. Add and commit files
```bash
git add filename.txt
git add .
git status
git commit -m "Add first practice file"
git log --oneline
```
Remember the flow: edit → add (stage) → commit (save snapshot).

## 5. Branch basics
```bash
git branch
git branch feature
git switch feature
git switch main
git branch -d feature
```
A branch lets you work on a separate line of development. If your Git version does not support `switch`, your teacher may demonstrate `checkout`.

## 6. GitHub remote workflow
Create an empty repository on GitHub, then connect your local repo:
```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote -v
git branch -M main
git push -u origin main
```
For later updates:
```bash
git add .
git commit -m "Update project"
git push
```

## 7. Clone and pull
```bash
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
git pull
```
- clone downloads a repository and its history.
- pull fetches remote changes and integrates them into the current branch.

## 8. GitHub collaboration concepts
- Repository visibility: public/private.
- README explains a project.
- Issues track tasks and bugs.
- Pull Request proposes changes for review.
- Fork creates your own GitHub copy of another user's repository.
- GitHub Actions automates workflows (conceptual overview unless a practical task requires it).

## Commands to memorise
| Command | Purpose |
|---|---|
| `git --version` | Check Git installation |
| `git config` | Configure Git |
| `git init` | Create local repository |
| `git clone URL` | Copy remote repository |
| `git status` | Check working tree |
| `git add .` | Stage changes |
| `git commit -m "message"` | Save staged changes |
| `git log --oneline` | View commit history |
| `git branch` | List branches |
| `git switch name` | Switch branch |
| `git merge name` | Merge a branch |
| `git remote -v` | View remotes |
| `git push` | Send commits to remote |
| `git pull` | Get and integrate remote changes |

## Practical tasks to rehearse
1. Check Git version and configure name/email.
2. Create a folder and initialise Git.
3. Create a file, check status, stage and commit it.
4. View commit history.
5. Create and switch to a branch.
6. Return to main and delete the practice branch.
7. Create a GitHub repository and connect it as origin.
8. Push local commits to GitHub.
9. Clone a repository into a new folder.
10. Pull the latest remote changes.

## Viva quick questions
- What is version control? A system for tracking file changes over time.
- What is Git? A distributed version control system.
- What is GitHub? A platform for hosting Git repositories and collaboration.
- What is a repository? A project directory tracked by Git, including its history.
- What is staging? Selecting changes to include in the next commit.
- What is a commit? A recorded snapshot of staged changes.
- What is a branch? An independent line of development.
- What is origin? A commonly used name for a remote repository.
- Difference between push and pull? Push sends local commits; pull brings remote changes and integrates them.
- What does clone do? Copies a remote repository to the local machine.
- What is a Pull Request? A request to review and merge proposed changes.
- What is an Issue? A place to track a task, bug or discussion.

## Exam-scope note
Prior preparation notes identify rebase, merge-conflict resolution and cherry-pick as outside your current practical syllabus. Focus first on the basic commands and workflow above; only study additional commands if your teacher confirms them.

## Self-test checklist
- [ ] I can explain Git vs GitHub.
- [ ] I can initialise a repository and check status.
- [ ] I can add, commit and view history.
- [ ] I can create and switch branches.
- [ ] I can connect a remote and push.
- [ ] I can clone and pull.
