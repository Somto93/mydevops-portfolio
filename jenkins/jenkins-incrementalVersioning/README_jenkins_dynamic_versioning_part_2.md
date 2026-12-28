# Jenkins CI/CD — Dynamic Application Versioning (Part 2)

**Lesson:** Commit Maven version updates back to Git and prevent infinite webhook-triggered Jenkins build loops  
**Source:** TechWorld with Nana — lecture walkthrough  
**Scope:** Part 2 only; follows Part 1, which increments the Maven version, builds a JAR, and pushes a versioned Docker image.

## Table of contents

1. [Why Part 1 was not enough](#1-why-part-1-was-not-enough)
2. [The complete workflow](#2-the-complete-workflow)
3. [Add the commit-version-update stage](#3-add-the-commit-version-update-stage)
4. [Understand detached HEAD in Jenkins](#4-understand-detached-head-in-jenkins)
5. [Configure a Git commit identity](#5-configure-a-git-commit-identity)
6. [Authenticate and push to Git](#6-authenticate-and-push-to-git)
7. [Why a webhook creates an infinite loop](#7-why-a-webhook-creates-an-infinite-loop)
8. [Prevent the loop with Ignore Committer Strategy](#8-prevent-the-loop-with-ignore-committer-strategy)
9. [Stop tracking the Maven target directory](#9-stop-tracking-the-maven-target-directory)
10. [Verify the end-to-end result](#10-verify-the-end-to-end-result)
11. [Adaptation for GitHub and your Jenkins project](#11-adaptation-for-github-and-your-jenkins-project)
12. [Troubleshooting](#12-troubleshooting)
13. [Security and production considerations](#13-security-and-production-considerations)
14. [Key takeaways](#14-key-takeaways)

---

## 1. Why Part 1 was not enough

In Part 1, Jenkins incremented the version in the **workspace copy** of `pom.xml` and successfully built a Docker image. But Jenkins did not write the updated POM back to the Git repository.

For example, if Git still contains `1.1.0-SNAPSHOT`, two fresh Jenkins builds can both calculate `1.1.1`:

```text
Git branch:          pom.xml = 1.1.0-SNAPSHOT
Jenkins build #20:   pom.xml -> 1.1.1 (workspace only)
Jenkins build #21:   pom.xml -> 1.1.1 (workspace only)
```

**Solution taught:** After the application build and image push, have Jenkins commit the updated `pom.xml` and push that commit to Git. The next checkout will then see the new version.

> `mvn versions:commit` is **not** `git commit`. The Maven command removes a backup POM created by the Versions Maven Plugin; it does not push changes to the source repository.

## 2. The complete workflow

```mermaid
flowchart TD
  A[Developer commits code] --> B[Git webhook triggers Jenkins]
  B --> C[Checkout source]
  C --> D[Increment pom.xml version]
  D --> E[Maven clean package]
  E --> F[Build and push versioned Docker image]
  F --> G[Commit updated pom.xml]
  G --> H[Push Jenkins commit back to Git]
  H --> I[Filter Jenkins-authored commits]
  I --> J[No recursive build]
```

The lecturer adds **Commit Version Update** as a new stage after the existing Increment Version, Build App, Build Image and Deploy stages.

## 3. Add the commit-version-update stage

The Git operations demonstrated in the lecture are:

```bash
git add pom.xml
git commit -m "CI: version bump"
git push origin HEAD:jenkins-jobs
```

The tutor uses GitLab, a branch named `jenkins-jobs`, and a Jenkins username/password credential. The push branch **must match the branch the Pipeline is intended to update**; `jenkins-jobs` is not a universal value.

You can inspect what Jenkins has changed before committing:

```bash
git status
git branch
git config --list
```

**Prefer `git add pom.xml` instead of `git add .`** so generated JARs, build outputs, or unrelated files are not accidentally committed. Do not print secret-containing Git remote URLs or credentials to the console.

## 4. Understand detached HEAD in Jenkins

Jenkins often checks out the precise commit that triggered a build rather than creating a local branch checkout. Running `git branch` may therefore report a **detached HEAD**, for example:

```text
* (HEAD detached at a1b2c3d)
```

`git push origin` by itself may not know which branch to update. The lecturer explicitly specifies the destination:

```bash
git push origin HEAD:jenkins-jobs
```

This means **push the current HEAD to the remote `jenkins-jobs` branch**.

For a GitHub exercise building `dev`, the analogous destination would be:

```bash
git push origin HEAD:dev
```

Take care with branch protection, concurrent builds, and non-fast-forward errors; don't force-push to resolve them.

## 5. Configure a Git commit identity

Git needs author metadata for commits. The lecturer sets:

```bash
git config user.email "jenkins@example.com"
git config user.name "Jenkins"
```

This is a repository-local configuration unless `--global` is supplied. In a CI job, setting it in the build stage is often more predictable than assuming a previous run configured it persistently.

Use a real dedicated automation identity in a production setup; `jenkins@example.com` is only the lecture's demonstration value.

## 6. Authenticate and push to Git

### What the lecturer demonstrated (GitLab)

The tutor uses `withCredentials` to retrieve a GitLab username and password, changes the `origin` remote to an authenticated HTTPS URL, then performs `git add`, `git commit`, and `git push`.

That demonstrates the authentication flow, but **do not copy credentials into `git remote set-url`** for real systems. An authenticated URL may persist in `.git/config` or appear in logs and diagnostic output.

### Safer Jenkins Pipeline pattern (HTTPS Git credentials)

With the appropriate Git credentials binding support installed, Jenkins can provide Git credentials to Git commands without modifying the remote URL. Here is a **separate practical adaptation**, not a verbatim transcript:

```groovy
stage('Commit Version Update') {
    when {
        branch 'dev'  // For a Multibranch Pipeline; adapt to your release branch
    }
    steps {
        withCredentials([
            gitUsernamePassword(
                credentialsId: 'gitlogindetails',
                gitToolName: 'Default'
            )
        ]) {
            sh '''
                set -eu
                git config user.name "Jenkins CI"
                git config user.email "jenkins-ci@example.com"

                git add pom.xml
                if git diff --cached --quiet; then
                    echo "No pom.xml version change to commit"
                    exit 0
                fi

                git commit -m "CI: version bump"
                git push origin HEAD:dev
            '''
        }
    }
}
```

**Before using it:**

- Ensure the Jenkins Git Plugin / Git credentials binding feature supports `gitUsernamePassword` and the installed Git tool name is correct (commonly `Default`, but verify in **Manage Jenkins → Tools**).
- `gitlogindetails` must grant **write** access to the target repository; checkout/read access alone is insufficient.
- `when { branch 'dev' }` is intended for a **Multibranch Pipeline**, where `BRANCH_NAME` is available. If this is a regular Pipeline, replace the condition with an appropriate validated branch check or restrict the job's SCM branch.
- If you use an SSH remote, use a Jenkins SSH credential and an appropriate SSH-based authentication mechanism instead.
- This example assumes the commit is pushed to the same repository checked out in the build workspace.

## 7. Why a webhook creates an infinite loop

With automatic Git webhooks configured, Jenkins pushing a version-bump commit causes GitLab (or GitHub) to notify Jenkins again:

```mermaid
flowchart LR
  A[Developer push] --> B[Jenkins build]
  B --> C[Version bump commit]
  C --> D[Git webhook]
  D --> B
```

The lecturer demonstrates successive builds being triggered and aborts the repeating jobs.

The problem is not Maven: **the Pipeline is creating the same kind of Git push event that triggers the Pipeline**.

## 8. Prevent the loop with Ignore Committer Strategy

The tutor installs the **Ignore Committer Strategy** plugin and configures it on the **parent Multibranch Pipeline**.

1. Open **Manage Jenkins → Plugins** and install **Ignore Committer Strategy** (follow any restart instructions).
2. Open the **Multibranch Pipeline → Configure**.
3. Under **Branch Sources → Build Strategies**, add **Ignore Committer Strategy**.
4. Enter the automation commit email, for example `jenkins@example.com`.
5. Set the strategy to allow builds from the other authors/committers as shown in the lecture, and save.
6. Push a developer change and observe one build followed by one Jenkins version commit, **without** an additional recursive build.

> The exact configuration and interactions with other build strategies depend on the plugin and job setup. Confirm the installed plugin's behaviour with a harmless test branch. Filtering by Git author/committer email is an automation convenience, **not an identity or security boundary**.

Other organisations prevent recursion using dedicated release workflows, branch rules, or explicit CI skip conventions supported by their trigger mechanism. Do not assume a `[skip ci]` message will be honoured by every Jenkins webhook or branch-source plugin.

## 9. Stop tracking the Maven target directory

The lecturer notices build outputs in `target/` appearing as Git changes. The Maven `target` directory should ordinarily be ignored.

Add to the project's `.gitignore`:

```gitignore
target/
```

If `target` has already been committed to Git, remove it from the index **without deleting the local files**:

```bash
git rm -r --cached target/
git add .gitignore
git commit -m "Stop tracking Maven target directory"
git push origin HEAD:jenkins-jobs
```

In the lecture, this cleanup leads to a pull/rebase conflict, which the tutor resolves before pushing. If your repository has moved forward, fetch and integrate the remote changes carefully; don't overwrite other contributors' commits.

## 10. Verify the end-to-end result

1. Make a small developer change and push it to the watched branch.
2. Confirm the webhook starts the expected Jenkins Pipeline.
3. In the console log, verify Maven increments the POM version and `mvn clean package` produces the corresponding JAR.
4. Confirm Docker builds and publishes the image with the new application version and Jenkins build number (Part 1).
5. Check the Git repository's commit history for a new **Jenkins CI version bump** commit.
6. Open `pom.xml` on Git to confirm the new version is stored remotely.
7. Verify **no second Pipeline starts solely because of that automated commit**.

### Expected history (illustrative)

```text
Developer: Update application code
Jenkins CI: CI: version bump

pom.xml: 1.1.0-SNAPSHOT -> 1.1.1
Docker Hub: image:1.1.1-<jenkins-build-number>
```

## 11. Adaptation for GitHub and your Jenkins project

Your practice repository is `https://github.com/Somto93/jenkins-basic-demo.git`, and you have used a `dev` branch with Jenkins. This is **an adaptation for GitHub**, while the tutor's demonstration uses GitLab and `jenkins-jobs`.

| Item | Tutor's GitLab lesson | Your GitHub practice |
|---|---|---|
| Git host | GitLab | GitHub |
| Repository | Java Maven app demo | `Somto93/jenkins-basic-demo` |
| Branch shown | `jenkins-jobs` | `dev` (if this is the build branch) |
| Checkout credentials | GitLab credentials | Jenkins GitHub credentials such as `gitlogindetails` |
| Push permission | GitLab account/token with write access | GitHub token or deploy mechanism with **Contents: Read and write** permission as applicable |
| Bot commit email | `jenkins@example.com` | Dedicated Jenkins automation email |
| Loop control | Ignore Committer Strategy | Compatible multibranch build strategy or validated trigger exclusion |

**Important:** A GitHub PAT used for cloning may have read access but not permission to push. Ensure the credential actually has the needed repository permissions, without granting broader access than necessary.

Also confirm that any branch protection rules permit the intended automated update. If they do not, prefer a pull request or a release job designed for protected branches.

## 12. Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Maven increments to the same version each run | Updated POM was not pushed | Check Git commit history and remote `pom.xml` |
| `Author identity unknown` | Git author name/email not set | Configure `user.name` and `user.email` in the workspace |
| `src refspec` / detached HEAD issues | No local branch checked out | Use an explicit destination such as `HEAD:dev` |
| `403`, authentication failed, repository not found | Wrong Git credentials or insufficient permissions | Check Jenkins credential ID, token scope, remote URL |
| `non-fast-forward` push rejected | Remote branch advanced since checkout | Fetch/reconcile changes; consider serialization of version updates |
| Repeated builds after Jenkins pushes | Webhook triggers bot commits | Check branch build strategies and verify trigger filtering |
| `target/` appears in `git status` | Generated files tracked | `.gitignore` plus `git rm -r --cached target/` if already tracked |
| No version commit created | No POM change or stage skipped | Inspect `git diff`, stage conditions and Maven logs |
| `gitUsernamePassword` step unavailable | Missing/incompatible Jenkins Git binding support | Verify plugins and credential binding availability |

## 13. Security and production considerations

- **Use a dedicated bot identity** and least-privilege Git credentials. Do not embed PATs/passwords in a remote URL or print them in logs.
- **Only push after successful build and image publication**, so Git history does not claim a version was released when publishing failed.
- **Avoid accidental concurrent version writes**: two builds that check out the same POM version may calculate the same next version, then race to push. Serialize release updates or use a dedicated release/versioning process.
- **Restrict which branches can write to Git**. Feature branches should not automatically publish release version commits unless that is intentional.
- **Do not force-push** to resolve automated versioning conflicts.
- **Be aware of trigger differences**: Multibranch and regular Pipeline jobs do not necessarily share the same commit-filtering features.
- **Review whether every commit needs a new application version**. In mature systems, release tags, immutable artifact metadata, or versioning determined from Git can reduce CI write-back complexity.

## 14. Key takeaways

1. Updating `pom.xml` inside Jenkins does **not** persist that version to Git unless Jenkins explicitly commits and pushes the file.
2. Jenkins may use a **detached HEAD**, so a push often needs an explicit branch destination such as `HEAD:jenkins-jobs`.
3. A webhook can create an **infinite feedback loop** when Jenkins pushes version commits to the same watched repository.
4. The lecturer resolves the loop using the **Ignore Committer Strategy** on the parent Multibranch Pipeline.
5. Generated Maven build outputs in `target/` should be ignored and untracked.
6. Protect credentials, keep bot permissions narrow, and verify behaviour with a test branch.

---

**Previous lesson:** Part 1 — Automatically increment the Maven version, rebuild the JAR, and tag/push the Docker image using the application version and Jenkins build number.
