# Jenkins Basic Freestyle Job — Step-by-Step Guide

> **Lecture notes and practical guide** | TechWorld with Nana — Jenkins Basic Freestyle Job  
> **Example GitHub repository:** [Somto93/jenkins-basic-demo](https://github.com/Somto93/jenkins-basic-demo)  
> **Scope:** This guide covers the lecture up to the lecturer's first inspection of the Java Maven job console output. The transcript ends there; final test and packaging results are **not yet documented**.

## Table of contents

1. [Objective](#objective)
2. [Prerequisites](#prerequisites)
3. [Create a basic Freestyle job](#1-create-a-basic-freestyle-job)
4. [Run npm and Maven commands](#2-run-npm-and-maven-commands)
5. [Install and configure the NodeJS plugin (optional)](#3-install-and-configure-the-nodejs-plugin-optional)
6. [Connect Jenkins to GitHub](#4-connect-jenkins-to-github)
7. [Explore Jenkins job and workspace storage](#5-explore-jenkins-job-and-workspace-storage)
8. [Execute a shell script from the repository](#6-execute-a-shell-script-from-the-repository)
9. [Create a Java Maven build job](#7-create-a-java-maven-build-job)
10. [Troubleshooting](#troubleshooting)
11. [Key learning points](#key-learning-points)
12. [Verification checklist](#verification-checklist)

## Objective

Learn how to create and run **Jenkins Freestyle jobs**, configure build tools, connect a job to a Git repository, run commands or scripts on checked-out code, and test/package a Java Maven application.

A **Freestyle project** is a straightforward Jenkins job type suited to simple automation. The lecturer introduces it before moving on to **Pipeline** and **Multibranch Pipeline** jobs, which are generally more maintainable for complex CI/CD workflows.

## Prerequisites

- A working Jenkins installation accessible through its web UI.
- Jenkins with Git and Maven-related plugins available.
- A Maven installation configured in **Manage Jenkins → Tools** (example name: `Maven-3.9`).
- Node.js/npm available in the Jenkins execution environment if you want to run the npm example.
- Git repository containing the project. For our exercise, use:

  ```text
  https://github.com/Somto93/jenkins-basic-demo.git
  ```

> **Our Jenkins environment:** Jenkins runs in a Docker container on an Ubuntu DigitalOcean server. The container's actual name may be `nifty_allen`, or `jenkins` if renamed. Always confirm with `sudo docker ps -a`.

## 1. Create a basic Freestyle job

1. Sign in to Jenkins.
2. Select **New Item** (or **Create a job**).
3. Enter the job name: `my-job`.
4. Select **Freestyle project**.
5. Click **OK** to open its configuration.
6. Leave the unrelated settings at their defaults for this initial demonstration.

**Why a Freestyle job?** It provides a simple UI for individual build steps, making it a useful first example before learning Jenkinsfiles and Pipeline-as-Code.

## 2. Run npm and Maven commands

The lecture demonstrates two ways of using tools in a Jenkins job.

### A. Execute npm through a shell build step

1. Open `my-job` → **Configure**.
2. Scroll to **Build Steps**.
3. Click **Add build step → Execute shell**.
4. Enter:

   ```bash
   npm --version
   ```

This works if npm was installed in the Jenkins execution environment and is available on its `PATH`.

### B. Invoke Maven through Jenkins' tool integration

1. Click **Add build step → Invoke top-level Maven targets**.
2. Select the Maven installation configured under **Manage Jenkins → Tools** (for example `Maven-3.9`).
3. In **Goals**, enter:

   ```text
   --version
   ```

4. Click **Save**.
5. Click **Build Now**.
6. Open the numbered build and select **Console Output**.

**Expected observations:** Jenkins prints the npm version, invokes its configured Maven installation, and prints Maven version information. If both succeed, Jenkins marks the job successful.

**Important distinction:** Configuring Maven using Jenkins Tools does **not necessarily** put `mvn` on the shell's ordinary `PATH`. The `Invoke top-level Maven targets` step is configured to use that Jenkins-managed Maven installation.

### Why the approaches differ

| Approach | Example | Benefit | Limitation |
|---|---|---|---|
| OS/container installation | `Execute shell` → `npm --version` | Flexible shell scripting | Manually installed binaries can disappear if the container is recreated |
| Jenkins-managed installation | `Invoke top-level Maven targets` | Version selection and tool management in Jenkins | Job configuration is tied to the integration's UI and available options |

## 3. Install and configure the NodeJS plugin (optional)

The lecturer also demonstrates that installing a plugin makes new configuration and build-step options available.

1. Go to **Manage Jenkins → Plugins → Available plugins**.
2. Search for **NodeJS** and install the relevant plugin.
3. Go to **Manage Jenkins → Tools**.
4. Find **NodeJS installations** and select **Add NodeJS**.
5. Give the installation a name (for example `my-NodeJS`).
6. Enable automatic installation and choose an appropriate Node.js version.
7. Save the tool configuration.
8. Return to `my-job` → **Configure → Build Steps**.
9. Observe that an **Execute NodeJS script** option is now available where supported by the plugin.
10. Select the Node.js installation and add a script if desired.

In the lecture, this step is only a demonstration; the lecturer removes the Node.js build step afterward because the job already uses npm from a shell step.

> A plugin and a configured tool installation are related but distinct: installing the plugin may expose UI options, while defining a tool installation makes a selected runtime available to jobs.

## 4. Connect Jenkins to GitHub

The first version of `my-job` runs tool-version commands without using any application source code. The next step is to connect it to a repository.

1. Open `my-job` → **Configure**.
2. Go to **Source Code Management**.
3. Choose **Git** (instead of **None**).
4. Enter the repository URL:

   ```text
   https://github.com/Somto93/jenkins-basic-demo.git
   ```

5. Set **Credentials** according to repository visibility:
   - **Public repository:** HTTPS checkout often works with **None**.
   - **Private repository:** use a Jenkins credential with the required repository-read access.
6. In **Branches to build**, specify the branch containing your exercise files. For example, if the files are on `dev`:

   ```text
   */dev
   ```

7. Click **Save** and **Build Now**.
8. Open **Console Output** and look for the Git fetch/checkout commands before the build steps execute.

**Branch warning:** The lecturer uses a `jenkins-jobs` branch in the demo; that does not mean your repository has a branch with that exact name. Check your actual branches and use the one containing your files.

### Credentials: what the lecturer demonstrates

The lecturer uses **GitLab** as the example Git provider and creates a personal access token with repository permissions, then stores it in Jenkins as a **Username with password** credential. Jenkins stores a credential ID that can be selected in a job.

For **our GitHub repository**, do **not** enter your GitHub account password for HTTPS Git authentication; GitHub does not support account passwords for Git operations. For a private repository, use an appropriate fine-grained personal access token or another supported Jenkins credential. Give it only the access required by the job (read access for checkout; write access only if a later task truly requires it). Never commit or paste secrets into a README.

### Why attach a Git repository?

Jenkins checks out the selected repository and branch into its workspace before executing build commands. This means tests and builds run against actual project files rather than only testing whether build tools are installed.

## 5. Explore Jenkins job and workspace storage

The lecture demonstrates inspecting Jenkins' data inside its Docker container.

First identify the container:

```bash
sudo docker ps -a
```

Then enter it (replace `nifty_allen` if your container has a different name):

```bash
sudo docker exec -it nifty_allen bash
```

Inspect Jenkins home:

```bash
ls -la /var/jenkins_home
ls -la /var/jenkins_home/jobs
ls -la /var/jenkins_home/workspace
```

| Directory | Purpose |
|---|---|
| `/var/jenkins_home/jobs/` | Per-job configurations, build histories and logs |
| `/var/jenkins_home/workspace/` | Working directories containing checked-out repository files |
| `/var/jenkins_home/plugins/` | Installed plugin data |
| `/var/jenkins_home/tools/` | Common location for Jenkins-managed tool installations |

For a Java Maven checkout, a workspace may contain files such as:

```text
pom.xml
src/
```

Jenkins may create additional temporary workspace directories. Their precise names and contents depend on Jenkins and plugin versions.

**Persistence:** Our container mounts the Docker named volume `jenkins_home` at `/var/jenkins_home`, so Jenkins configuration and job data can persist across container recreation when the same volume is reused. A named volume still needs its own backup strategy.

## 6. Execute a shell script from the repository

The lecturer then switches to a branch containing a script named `freestyle-build.sh`, rather than calling `npm --version` directly in the job.

Example contents:

```bash
#!/usr/bin/env bash
npm --version
```

### Configure the job

1. Ensure the script exists in the **actual branch you want Jenkins to build**.
2. In `my-job` → **Configure → Source Code Management**, set that branch.
3. Under **Build Steps → Execute shell**, replace the direct npm command with:

   ```bash
   chmod +x freestyle-build.sh
   ./freestyle-build.sh
   ```

4. Click **Save → Build Now**.
5. In **Console Output**, verify that Jenkins checks out the repository, grants execute permission, runs the script and prints the npm version.

For a more maintainable repository, commit the executable file permission instead of setting it on each build:

```bash
chmod +x freestyle-build.sh
git add freestyle-build.sh
git commit -m "Make freestyle build script executable"
```

Alternatively, `bash freestyle-build.sh` runs the script without requiring its executable bit.

## 7. Create a Java Maven build job

Next, the lecturer creates a Freestyle job that uses real Maven project code to run tests and build a JAR.

### Configure the job

1. Click **New Item**.
2. Enter `Java-Maven-Build`.
3. Select **Freestyle project** → **OK**.
4. Under **Source Code Management**, select **Git**.
5. Set the repository URL:

   ```text
   https://github.com/Somto93/jenkins-basic-demo.git
   ```

6. Choose credentials if required.
7. Select the branch containing the Maven application and `pom.xml`.
8. Under **Build Steps**, select **Invoke top-level Maven targets**.
9. Choose the configured Maven installation.
10. Use Maven goals to test and package the application.

The lecturer describes running `test` followed by `package`. For a typical Maven project, **`package` already runs the test phase**, so this single goal generally avoids running tests twice:

```text
package
```

If you specifically want to reproduce separate lecture steps, configure `test` and `package` as separate build steps, while recognising that the Maven lifecycle runs tests during `package` as well.

11. Click **Save → Build Now**.
12. Open the build's **Console Output**.

### What to inspect

- Git checkout of the selected branch.
- Maven test execution and reported results.
- A successful package phase.
- A JAR file in the project's `target/` directory, if the project's packaging is JAR.

You can also configure **Post-build Actions → Archive the artifacts** with a pattern such as:

```text
target/*.jar
```

You can see your jar file on the jenkins server
```
 sudo docker exec -it jenkins bash
jenkins@e3df9252bda2:/$ ls var/jenkins_home/jobs
java-maven-jobs  my-job
jenkins@e3df9252bda2:/$ ls var/jenkins_home/workspace
java-maven-jobs  java-maven-jobs@tmp  my-job
jenkins@e3df9252bda2:/$ ls var/jenkins_home/workspace/java-maven-jobs
Dockerfile  Jenkinsfile  pom.xml  script.groovy  src  target
jenkins@e3df9252bda2:/$ ls var/jenkins_home/workspace/java-maven-jobs/target
classes            java-maven-app-1.1.0-SNAPSHOT.jar           maven-archiver
generated-sources  java-maven-app-1.1.0-SNAPSHOT.jar.original  maven-status
```

This is an optional practical improvement, not a step established by the transcript so far.

> **Lecture status:** The provided transcript ends as the lecturer starts reviewing the Java Maven build's console output. Do not claim a particular test result, JAR filename, or completed artifact archival until it is observed.

## Workflow summary

```mermaid
flowchart TD
  A[Create Freestyle job] --> B[Configure build tools]
  B --> C[Set Git repository and branch]
  C --> D[Checkout code into workspace]
  D --> E[Run tests / scripts]
  E --> F{Tests pass?}
  F -->|Yes| G[Package Java application]
  F -->|No| H[Inspect Console Output]
  G --> I[Inspect JAR under target/]
```

## Troubleshooting

### `git@gitlab.com: Permission denied (publickey)`

**Likely cause:** Jenkins or the local Git command is trying to use SSH with a key that GitLab does not recognise, or the Git repository URL points to the wrong host.

**Check:** The job's Git URL, the selected credential and the Git provider. For the public GitHub demo, use:

```text
https://github.com/Somto93/jenkins-basic-demo.git
```

### GitHub HTTPS login says password authentication is not supported

**Cause:** GitHub does not accept account passwords for Git operations over HTTPS.

**Solution:** For WSL pushes, use the configured SSH remote and SSH key, or use a properly scoped token for HTTPS. For public Jenkins checkout, HTTPS usually needs no credential.

### Local `git push` says upstream branch does not match

**Cause:** The local branch tracks a differently named remote branch.

**Solution:** Inspect `git branch -vv` and `git remote -v`; when appropriate, push and set an upstream with:

```bash
git push -u origin HEAD
```

### `npm: command not found`

**Cause:** Node.js/npm are absent from the job's execution environment or not on `PATH`.

**Solution:** Verify `node -v` and `npm -v` in the relevant Jenkins execution environment, or configure a Jenkins-managed NodeJS installation.

### `mvn: command not found` in Execute shell

**Cause:** Maven was configured through Jenkins Tools but not added to the shell's `PATH`.

**Solution:** Use **Invoke top-level Maven targets** with the correct Maven installation, or explicitly configure Maven for the shell environment.

### `Permission denied` when running `./freestyle-build.sh`

**Cause:** The script lacks execute permission.

**Solution:** `chmod +x freestyle-build.sh` before execution, commit the executable bit, or run `bash freestyle-build.sh`.

### The Jenkins job cannot find `pom.xml` or `freestyle-build.sh`

**Cause:** Wrong Git branch or workspace directory; the files may be in a subdirectory.

**Solution:** Verify the branch specifier and inspect the workspace. Configure the relevant root `pom.xml` path or change into the correct subdirectory.

### Build works until the Jenkins container is recreated

**Cause:** Tools installed manually in a running container's writable layer are not part of the `jenkins/jenkins` image.

**Solution:** Prefer a custom Jenkins image containing required tools, managed tool installations, or dedicated build agents. Keep persistent Jenkins home data in its named volume.

## Key learning points

1. Freestyle jobs are useful for simple automation; Pipeline and Multibranch Pipeline jobs are better suited to complex, maintainable CI/CD processes.
2. Jenkins can run commands from **Execute shell** or use plugin-provided build steps.
3. Installing a plugin and configuring a tool installation are separate operations.
4. A Git-connected job first checks out source code into its **workspace**, then executes commands against the checked-out project.
5. Use Jenkins' **Console Output** to inspect checkout commands, tool versions, test results and errors.
6. Use minimal, appropriately scoped credentials; never use account passwords or expose secrets in job logs.
7. Jenkins home persistence and build-tool installation persistence are not the same thing.

## Verification checklist

- [ ] `my-job` exists as a Freestyle project.
- [ ] The npm version build step runs successfully.
- [ ] The Jenkins-managed Maven version step runs successfully.
- [ ] The NodeJS plugin is installed and tool configuration is visible (optional demonstration).
- [ ] The job can check out the correct GitHub repository and branch.
- [ ] Jenkins workspace contains the expected checked-out files.
- [ ] `freestyle-build.sh` runs successfully from the repository.
- [ ] `Java-Maven-Build` runs its Maven tests.
- [ ] The Maven job produces the expected JAR under `target/`.
- [ ] Console Output and any build failures are documented accurately.

---

**Repository reference:** [Somto93/jenkins-basic-demo](https://github.com/Somto93/jenkins-basic-demo)  
**Next lecture step:** Continue reviewing the Java Maven build's console output, verify the tests and generated artifact, and record any troubleshooting encountered in the live Jenkins environment.
