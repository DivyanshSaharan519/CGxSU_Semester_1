# Git & GitHub — Complete Practical Question Bank

This bank expands the repository's Git/GitHub course outline into revision questions, command drills and workflow scenarios. It is not an official question paper. Follow the latest faculty scope; advanced topics are clearly separated.

## A. Viva / short-answer questions

1. What is version control?
2. What is a Version Control System (VCS)?
3. Name local, centralized and distributed VCS types.
4. Why is Git called distributed?
5. What is Git? What is GitHub?
6. What is a repository?
7. What is the purpose of the hidden .git folder?
8. What is the working directory?
9. What is the staging area?
10. What is a commit?
11. What is HEAD?
12. What is a branch?
13. What is a merge?
14. What is a merge conflict?
15. What is a remote repository?
16. Why is origin commonly used?
17. Differentiate git init and git clone.
18. Differentiate git add and git commit.
19. Differentiate git status and git log.
20. What is the purpose of git diff?
21. What makes a good commit message?
22. Differentiate git branch and git switch.
23. What is the difference between checkout and switch?
24. What is Git stash?
25. Differentiate stash pop and stash apply.
26. What is a tag? Differentiate lightweight and annotated tags.
27. Differentiate git fetch and git pull.
28. What does git push do?
29. What is a fork? How is it different from clone?
30. What is a GitHub Issue?
31. What is a Pull Request?
32. What is a code review?
33. What is README.md?
34. What is .gitignore? Does it untrack files already committed?
35. What are GitHub Projects, Wiki and Pages?
36. What is GitHub Actions?
37. Define workflow, event, job, step, action and runner.
38. What is CI?
39. Differentiate Continuous Delivery and Continuous Deployment.
40. Why should secrets not be hard-coded in workflow files?

## B. Essential command drills

Run these in a test folder, not inside an important project.

### Setup
\`\`\`bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list
\`\`\`

### Create and save a repository
\`\`\`bash
mkdir git-practice
cd git-practice
git init
git status
\`\`\`

Create a file, then:
\`\`\`bash
git add README.md
git status
git commit -m "Add project readme"
git log --oneline
\`\`\`

### Inspect changes
\`\`\`bash
git diff
git diff --staged
git show
\`\`\`

### Branch workflow
\`\`\`bash
git branch
git branch feature-home
git switch feature-home
git switch -c feature-about
git switch main
git merge feature-home
git branch -m old-name new-name
git branch -d feature-about
\`\`\`

### Remote workflow
\`\`\`bash
git remote -v
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
git fetch origin
git pull origin main
\`\`\`

### Stash and tags (if included)
\`\`\`bash
git stash
git stash list
git stash apply
git stash pop
git tag
git tag -a v1.0 -m "First version"
git show v1.0
\`\`\`

## C. Practical exam tasks

1. Check whether Git is installed and display its version.
2. Configure your name and email globally.
3. Create a folder and initialize a Git repository.
4. Create README.md and check repository status.
5. Stage only README.md and explain what changed in status.
6. Commit the staged file with a meaningful message.
7. Create a second file, stage it and commit it.
8. Display full and compact commit history.
9. Show the changes made to a modified file using git diff.
10. Clone an existing GitHub repository.
11. Create a branch named feature-profile.
12. Switch between main and feature-profile.
13. Create and switch to a new branch in one command.
14. Make a change on a feature branch and merge it into main.
15. Rename a branch and explain the command.
16. Delete a safely merged local branch.
17. Add a remote named origin.
18. Push the main branch to GitHub and set upstream tracking.
19. Fetch remote updates and explain why fetch does not itself merge them.
20. Pull remote changes into the current branch.
21. Create a .gitignore file for node_modules, .env and log files.
22. Create a tag named v1.0 and inspect it.
23. Temporarily stash working changes and restore them.
24. Create a public/private repository on GitHub and explain the difference.
25. Add a README describing project purpose, features and setup.
26. Create a GitHub Issue for a bug or feature request.
27. Create a Pull Request from a feature branch.
28. Review a teammate's Pull Request and leave a useful comment.
29. Organise tasks using GitHub Projects.
30. Explain how GitHub Pages can host a static website.
31. Identify the workflow file location for GitHub Actions.
32. Explain a simple CI workflow triggered by push or pull_request.

## D. Scenario-based questions

### Scenario 1
You created a project folder and want Git to start tracking its history. Which command should you run first?
**Expected:** \`git init\`.

### Scenario 2
You modified three files but want to include only one in the next commit. What should you do?
**Expected:** Stage the required file by name with \`git add filename\`, then commit.

### Scenario 3
Your teammate asks you to work on a new feature without changing main directly. What workflow should you use?
**Expected:** Create a feature branch, switch to it, make changes, commit, then merge through the agreed workflow.

### Scenario 4
You want to see which files are modified, staged or untracked. Which command?
**Expected:** \`git status\`.

### Scenario 5
You need to inspect the saved commit history. Which command?
**Expected:** \`git log\` or \`git log --oneline\`.

### Scenario 6
You want to download remote updates but inspect them before integrating. Which command?
**Expected:** \`git fetch\`.

### Scenario 7
You want to download and integrate changes from the remote main branch. Which command?
**Expected:** \`git pull origin main\`.

### Scenario 8
You want to publish local commits to GitHub. Which command?
**Expected:** \`git push origin main\` (or the appropriate current branch).

### Scenario 9
You accidentally included a local environment file in your project. What should .gitignore do, and what limitation should you remember?
**Expected:** Add the filename/pattern to .gitignore before tracking; .gitignore does not automatically untrack a file already committed.

### Scenario 10
A contributor wants to suggest changes to a project they do not own. Explain fork → clone → branch → commit → push → Pull Request.

## E. Important differences

| Pair | Difference |
|---|---|
| Git / GitHub | Version-control tool / hosting and collaboration platform |
| init / clone | Start a new local repository / copy an existing repository |
| working directory / staging area | Current edits / selected changes for next commit |
| add / commit | Stage changes / save staged snapshot |
| status / log | Current file state / commit history |
| branch / tag | Movable development pointer / named reference to a commit |
| fetch / pull | Download remote updates / download and integrate |
| push / pull | Upload local commits / retrieve and integrate remote commits |
| fork / clone | GitHub-side copy / local copy |
| Issue / Pull Request | Track a task or problem / propose code changes |
| pop / apply | Reapply and remove stash entry after success / reapply but keep stash entry |

## F. Advanced / faculty-confirmation section

The repository course outline contains merge-conflict resolution, rebase, interactive rebase and cherry-pick. Earlier class guidance indicated some of these may be excluded from the current test. Do not silently skip or assume they are included: ask faculty which of these are examinable.

If confirmed, prepare:
- What causes a merge conflict?
- How do you identify and resolve conflict markers?
- What does git stash solve?
- What is rebase and how does it differ from merge?
- What does interactive rebase allow?
- What does cherry-pick do?
- What is the difference between a merge commit and a fast-forward merge?

## G. Model mini-test

1. Write the command to initialize a repository.
2. Write the command to stage all changes in the current directory.
3. Write a commit command with message "Create homepage".
4. Which command shows the current state of files?
5. Which command displays commit history?
6. Which command creates and switches to a branch?
7. Which command uploads commits to GitHub?
8. Which command downloads updates without integrating them?
9. Explain the purpose of a Pull Request.
10. Name the folder where GitHub Actions workflow YAML files are stored.

**Answer key:** 1. \`git init\`; 2. \`git add .\`; 3. \`git commit -m "Create homepage"\`; 4. \`git status\`; 5. \`git log\`; 6. \`git switch -c branch-name\`; 7. \`git push\`; 8. \`git fetch\`; 9. A proposal to review and merge code changes; 10. \`.github/workflows/\`.

## H. Final completion checklist

- [ ] Practise all assignment sheets in the Git folder.
- [ ] Run the essential commands in a disposable practice repository.
- [ ] Explain the Git workflow without looking at notes.
- [ ] Demonstrate branch creation, switching and merging.
- [ ] Demonstrate remote add, push, fetch and pull.
- [ ] Explain Issues, Pull Requests and code reviews.
- [ ] Revise GitHub Actions and CI/CD if included by faculty.
- [ ] Confirm the advanced-topic scope before the exam.
