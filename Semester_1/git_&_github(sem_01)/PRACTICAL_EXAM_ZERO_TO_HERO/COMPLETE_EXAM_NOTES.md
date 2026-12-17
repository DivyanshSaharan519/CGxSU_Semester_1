<!-- Complete subject notes copied from the repository's existing end-semester preparation guide. Preserve source coverage; use faculty's latest scope as final authority. -->

# Git & GitHub — End-Semester Exam Preparation

> **Goal:** Exam-focused preparation with definitions, command syntax, workflows, important differences, practical command questions, output/MCQ practice, and a 50-mark model paper.
>
> **Syllabus source:** `00.syllabus.md` in this repository.
>
> **Scope note:** Your earlier class/test scope indicated that **rebase, merge-conflict resolution, and cherry-pick are not being assessed**. They are therefore excluded from the main exam-preparation questions below. The repository's general course outline mentions them, so confirm the final faculty notice in case the end-semester scope changes.

---

## 1. Version Control System (VCS)

**Version Control System:** A tool that records changes made to files over time so that earlier versions can be viewed or restored.

### Why use version control?
1. Tracks changes in files.
2. Helps recover previous versions.
3. Supports collaboration among developers.
4. Maintains project history.
5. Helps manage parallel development.
6. Makes it easier to identify when and by whom changes were made.

### Types of VCS
- **Local VCS:** Version history stored on one local computer.
- **Centralized VCS (CVCS):** A central server stores the version history; users connect to it.
- **Distributed VCS (DVCS):** Each user can have a complete repository history locally.

**Git is a distributed version control system.**

## 2. Git vs GitHub

| Git | GitHub |
|---|---|
| Version control software | Web-based platform for hosting Git repositories |
| Works locally | Provides online collaboration |
| Tracks code changes | Hosts repositories and collaboration tools |
| Developed by the Git project | A platform owned by Microsoft |
| Can work without internet for local operations | Online features require network access |

**Remember:** Git is the tool; GitHub is a platform that hosts Git repositories and adds collaboration features.

## 3. Installing and Configuring Git

After installing Git, verify installation:

```bash
git --version
```

Set identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

View configuration:

```bash
git config --list
git config user.name
git config user.email
```

- `--global`: applies configuration to all repositories for the current user.
- Local configuration: run `git config user.name "Name"` inside a repository to set it only for that repository.
- Git uses the configured name and email to identify the author/committer in commits.

## 4. Repository and Basic Terms

- **Repository (repo):** A project directory whose history is tracked by Git.
- **Working directory:** Files currently being edited.
- **Staging area (index):** Place where selected changes are prepared for the next commit.
- **Commit:** A saved snapshot of staged changes.
- **HEAD:** Reference to the currently checked-out commit (often the latest commit on the current branch).
- **Branch:** A movable pointer to a line of development.
- **Remote:** A named reference to another copy of a repository, commonly hosted online.
- **.git folder:** Hidden directory containing repository data and configuration.

## 5. Git Workflow

The basic Git workflow has three main areas:

1. **Working Directory:** Create or modify files.
2. **Staging Area:** Select changes using `git add`.
3. **Local Repository:** Save staged changes using `git commit`.

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository (GitHub)
```

**Important:** `git add` does not create a commit. `git commit` saves the staged snapshot in local history. `git push` sends local commits to a remote repository.

## 6. Essential Git Commands

### Initialize a repository
```bash
git init
```
Creates a new local Git repository in the current directory.

### Check status
```bash
git status
```
Shows the current branch and the state of files (untracked, modified, staged, etc.).

### Add files to staging
```bash
git add filename
git add .
```
- First command stages one file.
- Second stages changes in the current directory and below (subject to ignore rules).

### Commit changes
```bash
git commit -m "Add homepage"
```
Creates a commit using staged changes and a message.

### View commit history
```bash
git log
git log --oneline
```
Displays commit history; the second form gives a compact one-line view.

### See unstaged differences
```bash
git diff
```
Shows differences in working-tree changes that have not been staged.

### See staged differences
```bash
git diff --staged
```
Shows changes currently in the staging area.

### Remove a file
```bash
git rm filename
```
Removes a tracked file and stages the deletion.

### Rename/move a tracked file
```bash
git mv oldname newname
```
Renames or moves a file and stages the change.

## 7. Creating and Cloning Repositories

### Create a local repository
```bash
mkdir my-project
cd my-project
git init
```

### Clone an existing repository
```bash
git clone https://github.com/username/repository.git
```
Creates a local copy of an existing remote repository, including its history.

**Difference:**
- `git init`: starts a new repository in an existing directory.
- `git clone`: copies an existing repository from a source.

## 8. Commits and Commit Messages

A commit is a saved snapshot of staged changes in the repository history.

A good commit message should:
- Be short but meaningful.
- Describe what changed.
- Use clear action words.
- Avoid vague messages such as "changes" or "stuff".

Examples:
```bash
git add index.html
git commit -m "Add landing page structure"
```

### Amend the most recent commit
```bash
git commit --amend -m "Updated commit message"
```
Amends the latest commit. It can replace the last commit message and/or include staged changes. Be careful when amending commits that have already been shared with others, because it changes commit history.

## 9. Viewing Commit History

Useful commands:

```bash
git log
git log --oneline
git log --graph --oneline
git show
git show commit-id
```

- `git log`: displays commit history.
- `--oneline`: compact commit display.
- `--graph`: shows a text graph of branch history.
- `git show`: displays details of a commit.
- Commit hash: unique identifier for a commit (commonly shown as a shortened hash).

## 10. Branching

A branch allows developers to work on a separate line of development without directly changing another branch.

### List branches
```bash
git branch
```

### Create a branch
```bash
git branch feature-login
```

### Switch branch
```bash
git checkout feature-login
```

### Create and switch in one command
```bash
git checkout -b feature-login
```

### Modern switch commands
```bash
git switch main
git switch -c feature-login
```

- `git branch`: lists, creates, or manages branches.
- `git checkout`: can switch branches and restore paths; older, multi-purpose command.
- `git switch`: specifically designed to switch branches.
- `-b` with checkout or `-c` with switch: create and switch to a new branch.

### Rename a branch
```bash
git branch -m old-name new-name
```

### Delete a branch
```bash
git branch -d feature-login
```
Deletes a local branch that Git considers safely merged. Use `-D` only when you intentionally want to force-delete a branch.

### Merge a branch
First switch to the branch that should receive the changes, then merge the source branch:

```bash
git switch main
git merge feature-login
```

This integrates the changes from `feature-login` into the current branch (`main`).

**Important:** The current branch is the destination of a merge.

## 11. Git Stash

**Git stash:** Temporarily stores changes that have not been committed, allowing the working directory to be cleaned so another task can be handled.

Common commands:

```bash
git stash
git stash list
git stash pop
git stash apply
git stash drop
git stash clear
```

- `git stash`: saves tracked working changes and resets the working tree to a clean state.
- `git stash list`: lists saved stashes.
- `git stash pop`: reapplies the latest stash and removes it from the stash list if successful.
- `git stash apply`: reapplies a stash but keeps it in the list.
- `git stash drop`: removes a selected stash.
- `git stash clear`: removes all stashes.

**Difference between pop and apply:** Both reapply saved changes; pop also removes the stash entry after successful application, while apply keeps it.

## 12. Tags

A tag gives a named reference to a particular commit, commonly used to mark releases such as v1.0.

```bash
git tag
git tag v1.0
git tag -a v1.0 -m "Version 1.0 release"
git show v1.0
git tag -d v1.0
```

- Lightweight tag: simple reference to a commit.
- Annotated tag: stores additional metadata such as tagger, date, and message.
- `git tag -d`: deletes a local tag.

Push a tag to remote:

```bash
git push origin v1.0
git push origin --tags
```

## 13. Remote Repositories

A remote is a named connection to another repository. The common remote name is `origin`.

### List remotes
```bash
git remote
git remote -v
```

### Add a remote
```bash
git remote add origin https://github.com/username/repository.git
```

### View remote details
```bash
git remote show origin
```

### Change remote URL
```bash
git remote set-url origin https://github.com/username/new-repository.git
```

### Remove a remote
```bash
git remote remove origin
```

## 14. Push, Fetch and Pull

### Push
```bash
git push origin main
```
Uploads local commits from the current local branch to the remote branch.

### Fetch
```bash
git fetch origin
```
Downloads new remote objects and updates remote-tracking references, but does not automatically merge them into the current local branch.

### Pull
```bash
git pull origin main
```
Fetches remote changes and integrates them into the current branch (typically by merge, depending on configuration/options).

| Command | Main purpose |
|---|---|
| `git push` | Send local commits to remote |
| `git fetch` | Download remote updates without integrating into current branch |
| `git pull` | Fetch and integrate remote updates |

### First push of a new branch
```bash
git push -u origin feature-login
``
The `-u` option sets the upstream tracking branch, so later pushes and pulls can often omit remote and branch names.

## 15. GitHub Introduction

**GitHub:** An online platform for hosting Git repositories and collaborating on software projects.

Important features:
- Repositories
- Issues
- Pull Requests
- Code Reviews
- Projects
- Wiki
- GitHub Pages
- GitHub Actions
- Releases

### Repository visibility
- **Public repository:** Anyone can view it.
- **Private repository:** Access is limited to permitted users.

### README
A `README.md` file explains a repository or project. It commonly contains:
- Project title and description.
- Features.
- Installation/setup steps.
- Usage instructions.
- Technologies used.
- Screenshots or demo links.
- Contributors and license information.

### .gitignore
A `.gitignore` file tells Git which untracked files or directories to ignore.

Example:
```text
node_modules/
.env
.DS_Store
*.log
```
Already tracked files are not automatically removed from Git tracking just because they are added to `.gitignore`.

## 16. Forking and Open-Source Contribution

**Fork:** A personal copy of another user's repository under your own GitHub account.

Typical contribution workflow:
1. Find an open-source repository.
2. Fork it to your account.
3. Clone your fork to your computer.
4. Create a branch for your change.
5. Make changes and commit them.
6. Push the branch to your fork.
7. Open a Pull Request to the original repository.
8. Respond to review feedback and update the PR if needed.

**Upstream:** Common name for the original repository from which a fork was created.

### Fork vs Clone

| Fork | Clone |
|---|---|
| Creates a GitHub-side copy under your account | Creates a local copy on your computer |
| Used often for contributing to someone else's project | Used to work locally on a repository |
| Done on GitHub | Done using Git |

## 17. Issues, Pull Requests and Code Reviews

### Issues
Issues are used to track:
- Bugs
- Feature requests
- Tasks
- Questions and discussions

A useful issue includes a clear title, problem description, steps to reproduce (for bugs), expected behaviour, actual behaviour, and relevant screenshots/logs.

### Pull Request (PR)
A Pull Request proposes changes from one branch or fork to another branch/repository so they can be reviewed and integrated.

Typical PR content:
- Title and description.
- What changed and why.
- Related issue.
- Screenshots or test evidence when useful.

### Code Review
A process in which other contributors inspect proposed code changes for correctness, readability, maintainability, and possible problems.

### Issue vs Pull Request

| Issue | Pull Request |
|---|---|
| Tracks a task, bug, or discussion | Proposes code changes |
| Describes what needs attention | Shows changes made |
| Does not itself merge code | Can be reviewed and merged |

## 18. GitHub Projects, Wiki and Pages

- **GitHub Projects:** Helps organize work using tables, boards, and roadmaps.
- **GitHub Wiki:** A place to maintain project documentation.
- **GitHub Pages:** Hosts static websites directly from a GitHub repository.
- **Release:** A published version of a project, often associated with tags and release notes.

## 19. GitHub Actions

**GitHub Actions:** A GitHub automation platform that runs workflows in response to events in a repository.

Uses:
- Run tests automatically.
- Build applications.
- Check code quality.
- Publish packages.
- Deploy websites or applications.
- Automate repository tasks.

### Important terms
- **Workflow:** Automated process defined in a YAML file.
- **Event/Trigger:** Activity that starts a workflow, such as a push or pull request.
- **Job:** A set of steps executed on a runner.
- **Step:** An individual task or command in a job.
- **Action:** A reusable unit of automation.
- **Runner:** The machine/environment that executes a workflow job.
- **YAML:** Human-readable data-serialization format used to configure workflows.

Workflow files are stored in:

```text
.github/workflows/
```

Example workflow:

```yaml
name: Basic CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Show message
        run: echo "Workflow is running"
```

This example starts on pushes and pull requests targeting `main`, checks out the repository, and runs a simple command.

## 20. CI/CD

- **CI (Continuous Integration):** Developers frequently integrate code changes, with automated checks such as builds and tests.
- **CD (Continuous Delivery):** Code is kept ready for release/deployment, often with a manual approval step.
- **Continuous Deployment:** Every qualifying change that passes the pipeline is automatically deployed to production.

### Basic CI/CD pipeline

```text
Code Change
    |
    v
Push / Pull Request
    |
    v
Build
    |
    v
Automated Tests
    |
    v
Deploy / Release
```

**Benefits:** Faster feedback, fewer manual errors, repeatable processes, and more reliable releases.

## 21. GitHub Actions Deployment

A deployment workflow can automate publishing an application after code is pushed or merged.

General steps:
1. Store workflow YAML in `.github/workflows/`.
2. Define the trigger event.
3. Choose a runner.
4. Check out the repository.
5. Install required dependencies.
6. Build and test the project.
7. Configure deployment credentials securely using repository secrets.
8. Run the deployment action or command.

**Secrets:** Sensitive values such as API keys and deployment tokens should be stored as GitHub Actions secrets rather than hard-coded in workflow files.

---

# Important Command Cheat Sheet

| Task | Command |
|---|---|
| Check Git version | `git --version` |
| Set name | `git config --global user.name "Name"` |
| Set email | `git config --global user.email "email"` |
| Initialize repo | `git init` |
| Clone repo | `git clone URL` |
| Check status | `git status` |
| Stage one file | `git add file` |
| Stage changes | `git add .` |
| Commit | `git commit -m "message"` |
| View history | `git log` |
| Compact history | `git log --oneline` |
| Create branch | `git branch branch-name` |
| Switch branch | `git switch branch-name` |
| Create and switch | `git switch -c branch-name` |
| List branches | `git branch` |
| Rename branch | `git branch -m old new` |
| Delete branch | `git branch -d branch-name` |
| Stash changes | `git stash` |
| List stashes | `git stash list` |
| Reapply and remove stash | `git stash pop` |
| Reapply and keep stash | `git stash apply` |
| Create tag | `git tag v1.0` |
| List remotes | `git remote -v` |
| Add remote | `git remote add origin URL` |
| Upload commits | `git push origin main` |
| Download remote updates | `git fetch origin` |
| Fetch and integrate | `git pull origin main` |
| Push all tags | `git push origin --tags` |

---

# Important Differences — Quick Revision

| Concept A | Concept B | Main difference |
|---|---|---|
| Git | GitHub | Version control tool vs hosting/collaboration platform |
| Local VCS | Distributed VCS | One local history store vs complete repository copies |
| `git init` | `git clone` | Create new repo vs copy existing repo |
| Working directory | Staging area | Current edits vs selected changes for next commit |
| `git add` | `git commit` | Stage changes vs save staged snapshot |
| `git status` | `git log` | Current file/branch state vs commit history |
| `git fetch` | `git pull` | Download remote updates vs download and integrate |
| `git push` | `git pull` | Send local commits vs retrieve and integrate remote commits |
| Branch | Tag | Movable pointer vs fixed named reference to a commit |
| Lightweight tag | Annotated tag | Simple reference vs reference with metadata/message |
| `git stash pop` | `git stash apply` | Reapply and remove entry vs reapply and keep entry |
| Fork | Clone | GitHub-side copy vs local copy |
| Issue | Pull Request | Tracks work/problem vs proposes code changes |
| Git | GitHub Actions | Version control system vs automation platform |
| CI | CD | Integrate and test changes vs prepare/deploy releases |
| Continuous Delivery | Continuous Deployment | Release-ready with possible approval vs automatic production deployment |

---

# Important Short-Answer Questions (2–3 Marks)

1. Define Version Control System.
2. State any four benefits of version control.
3. Name the three types of VCS.
4. Why is Git called a distributed version control system?
5. Differentiate Git and GitHub.
6. What is a repository?
7. What is the purpose of the `.git` folder?
8. What is the working directory?
9. What is the staging area?
10. What is a commit?
11. What is the purpose of `git init`?
12. Explain `git clone`.
13. What is the use of `git status`?
14. What does `git add` do?
15. What is the purpose of `git commit -m`?
16. How can commit history be viewed?
17. What is a branch and why is it useful?
18. Differentiate `git branch` and `git switch`.
19. What is the purpose of `git merge`?
20. How can a branch be renamed or deleted?
21. What is Git stash?
22. Differentiate `git stash pop` and `git stash apply`.
23. What is a Git tag?
24. Differentiate lightweight and annotated tags.
25. What is a remote repository?
26. What is the purpose of `origin`?
27. Differentiate `git push`, `git fetch`, and `git pull`.
28. What is the purpose of `git remote -v`?
29. What is a fork?
30. Differentiate fork and clone.
31. What is an open-source contribution?
32. What is a GitHub Issue?
33. What is a Pull Request?
34. What is code review?
35. What is the purpose of README.md?
36. What is the purpose of .gitignore?
37. What are GitHub Projects?
38. What is GitHub Wiki?
39. What is GitHub Pages?
40. What is GitHub Actions?
41. Define workflow, job, step, action, and runner.
42. What is CI/CD?
43. Differentiate Continuous Delivery and Continuous Deployment.
44. What are GitHub Actions secrets and why are they used?

# Long-Answer Questions (5 Marks)

1. Explain Version Control Systems and their types.
2. Explain Git architecture and the three areas of the Git workflow with a diagram.
3. Explain the commands `init`, `status`, `add`, `commit`, and `log` with examples.
4. Explain how to create and clone a repository.
5. Explain commits and good commit-message practices.
6. Explain Git branching and demonstrate branch creation, switching, merging, renaming, and deletion.
7. Explain Git stash and its important commands.
8. Explain Git tags and differentiate lightweight and annotated tags.
9. Explain remote repositories and the commands push, fetch, and pull.
10. Explain the process of forking and contributing to an open-source project.
11. Explain GitHub Issues, Pull Requests, and Code Reviews.
12. Explain GitHub Projects, Wiki, Pages, and Releases.
13. Explain GitHub Actions and its main components.
14. Explain CI/CD and draw a basic CI/CD pipeline.
15. Explain how GitHub Actions can automate testing and deployment.

# Practical Command-Based Questions

1. Write commands to check the installed Git version.
2. Configure your Git username and email globally.
3. Create a directory and initialize it as a Git repository.
4. Check the status of a repository.
5. Create a file and stage it.
6. Commit staged changes with a meaningful message.
7. Display commit history in normal and one-line formats.
8. Clone a repository from GitHub.
9. Create a branch named `feature-home`.
10. Switch to the `feature-home` branch.
11. Create and switch to a new branch in one command.
12. Merge `feature-home` into `main`.
13. Rename a branch.
14. Delete a local branch safely.
15. Temporarily save uncommitted work using stash.
16. List saved stashes and reapply the latest one.
17. Create and inspect a tag named `v1.0`.
18. Add a remote named `origin`.
19. Push the main branch to GitHub.
20. Fetch remote updates without integrating them.
21. Pull updates from the remote main branch.
22. Create a `.gitignore` file to ignore `node_modules` and `.env`.
23. Explain the steps to fork a repository and open a Pull Request.
24. Identify the location and purpose of a GitHub Actions workflow file.

# Output / Scenario-Based Questions — Solve First, Then Check

### Q1
```bash
git init
git status
```
Question: What is the purpose of these two commands?
Answer: `git init` initializes a repository; `git status` displays the current repository and file state.

### Q2
```bash
git add index.html
git commit -m "Add homepage"
```
Question: What happens?
Answer: The changes in `index.html` are staged and then saved in a commit.

### Q3
```bash
git branch
```
Question: What does the command display?
Answer: The list of local branches; the current branch is marked with an asterisk.

### Q4
```bash
git switch -c feature
```
Question: What happens?
Answer: A new branch named `feature` is created and checked out.

### Q5
```bash
git switch main
git merge feature
```
Question: Which branch receives the changes?
Answer: `main`, because it is the currently checked-out branch.

### Q6
```bash
git stash
git stash list
git stash pop
```
Question: Explain the sequence.
Answer: Save working changes, display saved stashes, then reapply the latest stash and remove its stash entry after successful application.

### Q7
```bash
git push origin main
```
Question: What is origin?
Answer: A common name for the configured remote repository.

### Q8
```bash
git fetch origin
```
Question: Are remote changes automatically merged into the current branch?
Answer: No. Fetch downloads remote updates but does not automatically integrate them into the current branch.

### Q9
```bash
git pull origin main
```
Question: What does pull do?
Answer: It fetches remote changes and integrates them into the current branch.

### Q10
A developer wants to save a named release version such as v1.0.
Answer: Use a Git tag, for example `git tag -a v1.0 -m "Version 1.0"`.

---

# Model Practice Paper — 50 Marks

> This is a self-practice paper based on the repository course outline and your previously stated exclusions. It is not an official university paper or a prediction of exact exam questions.

## Section A — Very Short Answers (10 × 1 = 10)

1. Git is which type of version control system?
2. Which command initializes a new repository?
3. Which command stages a file?
4. Which command creates a commit?
5. Which command displays commit history?
6. Which command creates and switches to a new branch?
7. What is the default common name of a remote?
8. Which command downloads remote updates without integrating them?
9. What does PR stand for?
10. In which folder are GitHub Actions workflow files stored?

## Section B — Short Answers (5 × 3 = 15)

1. Differentiate Git and GitHub.
2. Explain the working directory, staging area, and local repository.
3. Differentiate `git fetch`, `git pull`, and `git push`.
4. Explain fork, clone, and Pull Request.
5. Explain Git stash and the difference between pop and apply.

## Section C — Long Answers (5 × 5 = 25)

1. Explain the Git workflow with a diagram and suitable commands.
2. Explain branch creation, switching, merging, renaming, and deletion with commands.
3. Explain remote repositories and demonstrate how to connect a local repository to GitHub and push commits.
4. Explain GitHub Issues, Pull Requests, and Code Reviews with a collaboration workflow.
5. Explain GitHub Actions, CI/CD, and the main components of a workflow.

### Section A Answer Key

1. Distributed VCS (DVCS)
2. `git init`
3. `git add`
4. `git commit`
5. `git log`
6. `git switch -c branch-name`
7. `origin`
8. `git fetch`
9. Pull Request
10. `.github/workflows/`

---

# Final Revision Checklist

- [ ] Learn VCS definition, types, and benefits.
- [ ] Understand Git vs GitHub.
- [ ] Memorize installation and configuration commands.
- [ ] Understand working directory, staging area, and repository.
- [ ] Practise init, clone, status, add, commit, and log.
- [ ] Practise creating, switching, merging, renaming, and deleting branches.
- [ ] Revise stash, tags, and remote commands.
- [ ] Understand push, fetch, and pull clearly.
- [ ] Revise fork, Issues, Pull Requests, and Code Reviews.
- [ ] Learn README, .gitignore, Projects, Wiki, and Pages.
- [ ] Revise GitHub Actions, workflow components, CI/CD, and deployment.
- [ ] Solve the model paper without looking at the answer key.

**Exam tip:** For command-based answers, write the command and one-line purpose. For 5-mark theory questions, include a definition, 4–5 clear points, a workflow/diagram where relevant, and a practical example.

**Scope reminder:** Rebase, interactive rebase, cherry-pick, and merge-conflict resolution are intentionally not included in the main question bank based on your previously stated class/test scope. Check with your faculty before the final exam.


---

## How to use this guide

1. Read each concept and definition.
2. Type every code/command example yourself and check its output.
3. Attempt every question before checking notes.
4. Practise the relevant assignment files in the parent subject folder; do not skip teacher-assigned work.
5. Ask for a viva round after finishing each unit.

**Scope reminder:** This guide reflects the repository's current preparation document. Where it differs from the latest faculty instructions, follow the faculty's confirmed exam scope. Topics explicitly excluded by your teacher should be treated as out of scope for that exam.
