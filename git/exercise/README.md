# Git Exercises — Version Control with Git

> Personal exercise notes for **TechWorld with Nana — DevOps Bootcamp: Version Control with Git**.

This README documents the ten Git exercises, key commands, how to use them, and important precautions. Exercises are adapted from the supplied course notes; the checklist at the bottom is for recording my own completed work.

> **Safety:** `rm -rf .git`, `git reset --hard`, and `git branch -D` can discard history or work. Use them only when you understand the consequences. GitHub uses **pull requests**; GitLab uses **merge requests**. The examples use `main` for the default branch: substitute `master` if your repository uses it.

## Exercises at a glance

| # | Exercise | Concepts |
|---|---|---|
| 1 | Clone and create a repository | `clone`, `init`, `remote`, `push` |
| 2 | `.gitignore` | ignore rules, stop tracking cached files |
| 3 | Feature branch | branch, edit, review, commit, push |
| 4 | Bugfix branch | isolate a fix |
| 5 | Merge request / pull request | review and merge changes |
| 6 | Merge conflict | conflict markers, resolve, complete merge |
| 7 | Revert commit | safely undo a published change |
| 8 | Reset commit | change local history |
| 9 | Merge | integrate a bugfix branch |
| 10 | Delete branches | remote and local cleanup |

## Preparation

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git branch --show-current
git remote -v
ssh -T git@github.com
```

- `git config`: Set the author information used for commits.
- `git branch --show-current`: Identify your current branch.
- `git remote -v`: Display the linked remote repository URLs.
- `ssh -T git@github.com`: Check GitHub SSH authentication. GitHub account passwords do not work for HTTPS Git pushes.

## Exercise 1 — Clone and create a new repository

**Objective:** Copy the training code, initialise a separate repository and publish it to your GitHub account.

```bash
# Clone and enter the training project
git clone git@gitlab.com:twn-devops-bootcamp/latest/03-git/git-exercises.git
cd git-exercises

# Only in a disposable training copy: remove the existing Git metadata/history
rm -rf .git

git init
git branch -M main
git add .
git commit -m "Initial commit"

# First create an empty repository on GitHub and replace these placeholders
git remote add origin git@github.com:OWNER/REPO.git
git push -u origin main
```

**What the commands do:**

| Command | Function |
|---|---|
| `git clone URL` | Copies a repository and its history to your machine. |
| `rm -rf .git` | Removes the training repository's Git history and configuration. **Destructive.** |
| `git init` | Creates new Git metadata in the current folder. |
| `git branch -M main` | Renames the current branch to `main`. |
| `git add .` | Stages changes. |
| `git commit -m "..."` | Records a commit locally. |
| `git remote add origin URL` | Adds the remote named `origin`. |
| `git push -u origin main` | Publishes `main` and sets upstream tracking. |

If `origin` already exists, use `git remote set-url origin URL` instead of `git remote add origin URL`.

## Exercise 2 — Create `.gitignore`

**Objective:** Prevent generated files, build folders and editor settings from being committed.

Create `.gitignore` at the repository root:

```gitignore
.idea/
.DS_Store
out/
build/
```

If these paths were **already tracked** by Git, untrack only those that exist:

```bash
git rm --cached .DS_Store
git rm -r --cached .idea out build
git add .gitignore
git commit -m "chore: ignore generated and editor files"
git push
```

`git rm --cached` stops tracking a path but preserves the local file. It may report a pathspec error for a path that was never tracked. `git check-ignore -v PATH` shows the ignore rule matching a file.

## Exercise 3 — Feature branch

**Objective:** Make a change in its own branch without modifying the default branch directly.

```bash
git switch -c feature/changes
```

1. In `build.gradle`, change the `logstash-logback-encoder` version from `5.2` to `7.3`.
2. In `src/main/webapp/index.html`, add an image appropriate for the demo. Only use images you are permitted to reproduce.

The course's legacy Gradle example is:

```groovy
compile group: 'net.logstash.logback', name: 'logstash-logback-encoder', version: '7.3'
```

Modern Gradle projects often use `implementation` rather than `compile`; follow the actual build's configuration.

```bash
git diff
git status
git add build.gradle src/main/webapp/index.html
git commit -m "feat: update logging dependency and team image"
git push -u origin feature/changes
```

`git switch -c` creates and checks out a branch; `git diff` previews unstaged edits; `git push -u` publishes the new branch and tracks its remote.

## Exercise 4 — Bugfix branch

**Objective:** Create an independent branch for a small bug fix.

```bash
git switch main
git pull --ff-only
git switch -c bugfix/changes
```

In the exercise's `Application.java`, fix the logging message:

```java
log.info("Java app started");
```

```bash
git diff
git add .
git commit -m "fix: correct application startup message"
git push -u origin bugfix/changes
```

> If the default branch is `master`, replace `main` with `master`.

## Exercise 5 — Merge request / pull request

**Objective:** Review and merge the feature branch.

**Recommended GitHub procedure:**

1. Open the repository's **Pull requests** page.
2. Select **New pull request**.
3. Set **base** to `main` (or `master`) and **compare** to `feature/changes`.
4. Review changes and checks, then merge when ready.

**Local CLI alternative** (no review request is created):

```bash
git switch main
git pull --ff-only
git merge feature/changes
git push origin main
```

A pull request is a hosting-platform review workflow; `git merge` is a local Git operation.

## Exercise 6 — Fix a merge conflict

**Objective:** Create conflicting edits and resolve them safely.

```bash
git switch bugfix/changes
```

Change `logstash-logback-encoder` in `build.gradle` to `7.2`:

```groovy
compile group: 'net.logstash.logback', name: 'logstash-logback-encoder', version: '7.2'
```

```bash
git add build.gradle
git commit -m "fix: adjust logging library version"
git fetch origin
git merge origin/main
```

If `main` has the version `7.3` change from Exercise 3, Git may display:

```text
<<<<<<< HEAD
... version: '7.2'
=======
... version: '7.3'
>>>>>>> origin/main
```

1. Edit the file, choose the correct version, and remove all conflict markers.
2. Check and complete the merge:

```bash
git status
git add build.gradle
git commit
git push origin bugfix/changes
```

`git merge --abort` cancels a merge that you do not want to complete. A conflict is possible, not guaranteed.

## Exercise 7 — Revert a commit

**Objective:** Undo the latest commit by creating a new commit that reverses it.

On `bugfix/changes`, fix the spelling in `src/main/webapp/index.html`:

```html
<li>Sarah - Full stack developer</li>
```

```bash
git add src/main/webapp/index.html
git commit -m "fix: correct role spelling"
```

Next, modify the example image in the HTML file and commit that separately:

```bash
git add src/main/webapp/index.html
git commit -m "docs: update team image"
git push
```

Revert only that last commit:

```bash
git revert HEAD
git push
```

`git revert` preserves the commit history and adds an undo commit. It is usually preferable for shared/published commits.

## Exercise 8 — Reset a commit

**Objective:** Observe how resetting changes local Git history.

Edit the HTML file to include:

```html
<li>Bruno - DevOps engineer</li>
```

```bash
git add src/main/webapp/index.html
git commit -m "docs: adjust employee role description"
git log --oneline -3

# WARNING: discard the most recent LOCAL commit AND its tracked changes
git reset --hard HEAD~1
```

**Differences:**

| Command | Effect |
|---|---|
| `git reset --soft HEAD~1` | Move back one commit, keep changes staged. |
| `git reset HEAD~1` | Move back one commit, keep changes unstaged. |
| `git reset --hard HEAD~1` | Move back and discard changes to tracked files. **Destructive.** |
| `git revert HEAD` | Add a new commit that reverses a previous commit. |

Avoid resetting or force-pushing shared branch history.

## Exercise 9 — Merge branches

**Objective:** Integrate the completed bugfix branch into your default branch.

A GitHub pull request is preferred; the equivalent local merge is:

```bash
git switch main
git pull --ff-only
git merge bugfix/changes
git push origin main

git log --oneline --graph --decorate --all -12
git status
```

## Exercise 10 — Delete branches

**Objective:** Clean up after successful merges.

Delete remote branches, if they still exist and are no longer needed:

```bash
git push origin --delete feature/changes
git push origin --delete bugfix/changes
```

Delete merged branches locally:

```bash
git switch main
git branch -d feature/changes
git branch -d bugfix/changes
git fetch --prune
```

`git branch -d` is the safe deletion option; `git branch -D` force-deletes a local branch even if it contains unmerged commits. Use `-D` only after checking that the work can be discarded.

---

## Git command cheat sheet

| Command | Function |
|---|---|
| `git init` | Create a local repository. |
| `git clone URL` | Copy a remote repository. |
| `git remote -v` | List remote URLs. |
| `git remote add origin URL` | Add a remote. |
| `git remote set-url origin URL` | Update the remote URL. |
| `git status` | Show staged, modified and untracked files. |
| `git diff` | Show unstaged changes. |
| `git diff --staged` | Show staged changes. |
| `git add FILE` | Stage changes. |
| `git commit -m "MSG"` | Record a commit. |
| `git push -u origin BRANCH` | Publish branch and set upstream. |
| `git pull --ff-only` | Fetch and fast-forward when possible. |
| `git fetch origin` | Fetch remote changes without merging. |
| `git switch BRANCH` | Change branches. |
| `git switch -c BRANCH` | Create and switch to a branch. |
| `git branch -a` | List local and remote-tracking branches. |
| `git merge BRANCH` | Merge a branch into the current branch. |
| `git merge --abort` | Cancel an unresolved merge. |
| `git log --oneline --graph --all` | Show compact commit history. |
| `git revert HEAD` | Add a commit undoing the latest commit. |
| `git reset --soft HEAD~1` | Remove local commit, retain staged changes. |
| `git reset --hard HEAD~1` | Discard latest local commit and tracked changes. |
| `git rm --cached FILE` | Stop tracking a file without deleting it locally. |
| `git branch -d BRANCH` | Delete a merged local branch. |
| `git push origin --delete BRANCH` | Delete a remote branch. |

## My practice checklist

- [ ] Created an independent repository and configured SSH authentication.
- [ ] Added a `.gitignore` and checked its effect.
- [ ] Created and pushed a feature branch.
- [ ] Created and pushed a bugfix branch.
- [ ] Reviewed and merged a pull request.
- [ ] Resolved a merge conflict.
- [ ] Reverted a commit.
- [ ] Tested reset in a disposable branch.
- [ ] Merged and deleted branches.
- [ ] Added GitHub links or screenshots showing completed exercises.

## Why Git matters for DevOps

Git versions not only application source code but also **Infrastructure as Code, server configuration, automation scripts and CI/CD pipeline definitions**. Branches and pull requests make engineering changes reviewable and traceable.

## References and attribution

- Exercise topics adapted from **TechWorld with Nana — DevOps Bootcamp, Version Control with Git**, supplied for personal study.
- [Official Git documentation](https://git-scm.com/docs)
- [GitHub pull request documentation](https://docs.github.com/en/pull-requests)
- [Atlassian Git tutorials](https://www.atlassian.com/git/tutorials)
