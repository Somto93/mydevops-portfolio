# Version Control with Git — DevOps Bootcamp Notes

> **Learning portfolio | TechWorld with Nana — Version Control with Git module**
>
> A practical command reference covering repository setup, everyday Git workflows, branches, pull/merge requests, rebasing, conflicts, `.gitignore`, stashing, history and undo operations.

## Learning objectives

- Understand **version control**, local versus remote repositories, and the Git workflow.
- Create and configure repositories; authenticate with GitHub/GitLab using SSH.
- Track changes with `add`, `commit`, `push`, `fetch` and `pull`.
- Work safely with feature branches, code reviews and merge conflicts.
- Inspect history and undo changes using the appropriate command.
- Apply Git to Infrastructure as Code, automation scripts and CI/CD pipelines.

**Source:** TechWorld with Nana's *Version Control with Git* module videos, checklist and handout. Command explanations and safety notes below are my own supplementary study notes, not a verbatim transcript. Commands use `main` as the default branch; some older course examples use `master`.

---

## 1. Git concepts and terminology

| Term | Meaning |
| --- | --- |
| Version control | Tracks changes to files over time so teams can collaborate and recover earlier versions. |
| Repository (repo) | A project and its tracked history. |
| Working directory | Files you're currently editing. |
| Staging area (index) | Changes selected for the next commit. |
| Commit | A saved snapshot of staged changes, identified by a hash. |
| Local repository | Repository and history on your computer. |
| Remote repository | Hosted copy, such as GitHub or GitLab. |
| Branch | A movable pointer to a line of development. |
| `HEAD` | The commit or branch currently checked out. |
| Pull request (PR) / merge request (MR) | A proposal to review and merge one branch into another. |
| Merge conflict | A change Git cannot automatically reconcile. |

**Typical workflow:** Edit → `git status` → `git add` → `git commit` → `git push` → open PR → review → merge.

```text
Working directory --git add--> Staging area --git commit--> Local history
                                                             |
                                                       git push
                                                             v
                                                       Remote repository
```

## 2. Install, configure and inspect Git

| Command | Function / when to use it |
| --- | --- |
| `git --version` | Check installed Git version. |
| `git config --global user.name "Your Name"` | Set commit author name for your user account. |
| `git config --global user.email "you@example.com"` | Set the email attached to commits. |
| `git config --list` | Review active Git configuration. |
| `git config --global --list` | Review your user-level configuration. |
| `git help <command>` | Open documentation for a Git command, e.g. `git help rebase`. |

### SSH authentication for GitHub or GitLab

```bash
ssh-keygen -t ed25519 -C "you@example.com"  # Generate a new SSH key pair
cat ~/.ssh/id_ed25519.pub                     # Display the PUBLIC key only
ssh -T git@github.com                         # Test GitHub SSH authentication
```

Add the **public** key to your Git hosting account's SSH key settings. **Never upload or commit the private key** (`~/.ssh/id_ed25519`). If you already have a working SSH key, you don't need to generate another.

## 3. Create and connect repositories

| Command | Function / when to use it |
| --- | --- |
| `git clone git@github.com:OWNER/REPO.git` | Download an existing remote repository and its history. |
| `git init` | Turn the current folder into a new local Git repository. |
| `git branch -M main` | Rename the current branch to `main`. |
| `git remote add origin git@github.com:OWNER/REPO.git` | Connect a local repo to a remote named `origin`. |
| `git remote -v` | Display configured remote names and URLs. |
| `git remote set-url origin <URL>` | Change the URL of an existing remote. |
| `git push -u origin main` | Push `main` and configure its upstream tracking branch. |

**For a project you already cloned**, don't run `git init` or add `origin` again. Check `git remote -v` first. Replace `OWNER/REPO` with your actual repository path.

## 4. Everyday Git commands

| Command | Function / when to use it |
| --- | --- |
| `git status` | Display modified, staged and untracked files; also shows branch status. |
| `git status --short` | Compact overview of changes. |
| `git add README.md` | Stage one file for the next commit. |
| `git add .` | Stage changes under the current directory; inspect first. |
| `git add -A` | Stage all additions, modifications and deletions in the repository. |
| `git diff` | Inspect **unstaged** changes. |
| `git diff --staged` | Inspect **staged** changes before committing. |
| `git commit -m "docs: add Git study notes"` | Record staged changes in local history. |
| `git push origin main` | Send local commits on `main` to the remote. |
| `git fetch origin` | Download remote history without merging it into your branch. |
| `git pull --ff-only origin main` | Update local `main` only if it can fast-forward safely. |

### Example: add study notes to an existing portfolio

```bash
cd /mnt/c/Users/somto/mydevops-portfolio
git status
git add git/README.md          # Adjust path if your Git folder has a different name
git diff --staged
git commit -m "docs: add Git version control command reference"
git push origin main
```

> Check your current branch with `git branch --show-current` before pushing. The `git/README.md` example assumes the Git module folder is named `git`.

## 5. Branches and collaboration

The course recommends using a separate branch for each feature or bug fix to keep the main branch stable.

| Command | Function / when to use it |
| --- | --- |
| `git branch` | List local branches; marks the current branch with `*`. |
| `git branch -a` | List local and remote-tracking branches. |
| `git switch -c feature/portfolio-notes` | Create and switch to a new feature branch. |
| `git switch main` | Switch back to the `main` branch. |
| `git push -u origin feature/portfolio-notes` | Publish a new branch and set its upstream. |
| `git merge feature/portfolio-notes` | Merge that branch into the currently checked-out branch. |
| `git branch -d feature/portfolio-notes` | Delete a local branch after it is fully merged. |
| `git push origin --delete feature/portfolio-notes` | Delete a branch from the remote. |
| `git branch -D feature/portfolio-notes` | **Force-delete** a local branch, including unmerged work; use with care. |

### Feature branch + pull request workflow

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/git-notes
# Edit files...
git add git/README.md
git commit -m "docs: expand Git notes"
git push -u origin feature/git-notes
```

Then open a **pull request** on GitHub (or **merge request** on GitLab) targeting `main`. Request a review, complete checks, and merge using the repository's preferred strategy.

## 6. Merge, rebase and merge conflicts

| Command | Function / when to use it |
| --- | --- |
| `git merge feature/branch` | Integrate another branch's history into the current branch. |
| `git rebase main` | Replay current branch commits on top of `main` to create a linear history. |
| `git rebase --continue` | Resume rebase after resolving conflicts and staging fixes. |
| `git rebase --abort` | Cancel an in-progress rebase and return to its starting state. |
| `git merge --abort` | Cancel an in-progress merge when possible. |
| `git status` | Identify conflicted files during merging or rebasing. |

**Safe rebase example (only on your own feature branch):**

```bash
git fetch origin
git switch feature/portfolio-notes
git rebase origin/main
```

**If you encounter a conflict:**

1. Run `git status` to identify conflicting files.
2. Open each file and resolve `<<<<<<<`, `=======` and `>>>>>>>` conflict markers.
3. Stage the resolved file: `git add <file>`.
4. Finish with `git rebase --continue` **or** complete the merge with `git commit`, depending on the operation.

> Rebase rewrites commit history. Avoid rebasing branches other people are actively using. Never routinely force-push shared `main` branches.

## 7. `.gitignore` — exclude generated or private files

A `.gitignore` file tells Git which **untracked** files to ignore.

Example `.gitignore` for a Node.js learning project:

```gitignore
node_modules/
dist/
.env
.env.*
!.env.example
*.log
.DS_Store
.vscode/
```

| Command | Function / when to use it |
| --- | --- |
| `git status --ignored` | Show ignored files as well as ordinary status. |
| `git check-ignore -v node_modules/example` | Identify which ignore rule matches a path. |
| `git rm --cached <file>` | Stop tracking a previously committed file **without removing the working copy**. |

**Important:** `.gitignore` does not retroactively untrack committed files. Never commit passwords, tokens, SSH private keys or production `.env` files. If a secret was already committed, rotate it; simply removing the file from the latest commit is insufficient.

## 8. Stash — save unfinished work temporarily

| Command | Function / when to use it |
| --- | --- |
| `git stash push -m "WIP: navbar"` | Temporarily save tracked working changes. |
| `git stash push -u -m "WIP: navbar"` | Include untracked files as well. |
| `git stash list` | List saved stashes. |
| `git stash show -p stash@{0}` | Inspect changes saved in a stash. |
| `git stash apply stash@{0}` | Restore changes but keep the stash entry. |
| `git stash pop` | Restore the most recent stash and drop it if successful. |
| `git stash drop stash@{0}` | Delete a specific stash entry. |

Stash is useful before switching tasks or pulling changes, but it is not a substitute for committing important work.

## 9. Inspect history and previous versions

| Command | Function / when to use it |
| --- | --- |
| `git log` | Show commit history. |
| `git log --oneline --graph --decorate --all` | Display a compact branch and commit graph. |
| `git show <commit>` | Display one commit and its changes. |
| `git diff <commit1> <commit2>` | Compare two commits. |
| `git diff --name-only <commit1> <commit2>` | List files changed between commits. |
| `git rev-parse HEAD` | Print the current commit hash (useful in CI/CD). |
| `git switch --detach <commit>` | Inspect a historical snapshot without moving a branch pointer. |
| `git switch main` | Return to normal development after detached-HEAD inspection. |

Older tutorials may use `git checkout <commit>` to inspect history. `git switch --detach` makes that intention more explicit.

## 10. Undo changes and commits — choose carefully

| Command | Function / when to use it |
| --- | --- |
| `git restore <file>` | Discard **unstaged** edits to a tracked file. Destructive for those edits. |
| `git restore --staged <file>` | Unstage changes while leaving your working file intact. |
| `git commit --amend` | Replace the most recent local commit (e.g., fix its message). Rewrites history. |
| `git reset --soft HEAD~1` | Move the branch back one commit, keeping changes staged. |
| `git reset --mixed HEAD~1` | Move back one commit, keeping changes in the working tree but unstaged. |
| `git reset --hard HEAD~1` | **Danger:** Move back and discard tracked working changes. |
| `git revert <commit>` | Create a new commit reversing an earlier commit; preferred for shared history. |
| `git reflog` | Inspect recent movements of `HEAD` to help recover accidentally moved commits. |

**Rule of thumb:** For commits already shared with others, prefer `git revert` over rewriting history. Inspect `git status` and `git diff` before destructive operations.

## 11. Why Git matters in DevOps

The course highlights three major use cases:

1. **Infrastructure as Code (IaC):** Version Terraform, Bicep, Kubernetes manifests and infrastructure configuration.
2. **Automation:** Track Bash and Python scripts, review changes and collaborate safely.
3. **CI/CD:** Trigger pipelines from commits and pull requests; identify commits and changed files for tests, builds and deployments.

Useful pipeline commands:

```bash
git rev-parse HEAD                   # Full commit SHA for build metadata
git log -1 --format='%h %s'          # Short SHA and latest commit subject
git diff --name-only HEAD~1 HEAD     # Files changed in last commit (if a parent exists)
```

## 12. Good Git habits

- Write short, meaningful commit messages (`docs:`, `feat:`, `fix:` are useful conventions).
- Commit small, related changes instead of unrelated work in one commit.
- Keep feature branches up to date and review changes through PRs/MRs.
- Protect `main` and avoid unnecessary force pushes.
- Inspect staged changes (`git diff --staged`) before committing.
- Use `.gitignore`, but remember it is **not** a secret-management tool.
- Keep README files, automation scripts and infrastructure definitions version-controlled.



## References

- TechWorld with Nana — *Version Control with Git*: module handout and checklist (course materials).
- [Official Git documentation](https://git-scm.com/docs)
- [GitHub: About pull requests](https://docs.github.com/en/pull-requests)
- [Atlassian Git cheatsheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)

---

*These notes document learning and practice. A command listed here is not by itself evidence that the associated lab was completed; record hands-on exercise outcomes separately.*
