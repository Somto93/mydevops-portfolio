# Jenkins Multibranch Pipeline — Introduction

> **Course notes:** TechWorld with Nana — Introduction to Multibranch Pipeline  
> **Project:** Java Maven application / Jenkins / Docker  
> **Example repository:** [Somto93/jenkins-basic-demo](https://github.com/Somto93/jenkins-basic-demo)

## Overview

A regular Jenkins Pipeline can be configured to build one particular branch. In a real development project, however, teams usually work on multiple branches simultaneously: `main`, `dev`, `feature/*`, and `bugfix/*`.

A **Multibranch Pipeline** scans a repository, discovers eligible branches containing a `Jenkinsfile`, and creates a separate Pipeline job for each branch. The same Jenkinsfile can use `BRANCH_NAME` and `when` to apply different rules to each branch.

**Policy demonstrated in the lecture:**

- **All branches:** run tests so problems are detected before merging.
- **`main` only:** run the build and deploy stages.

This is the lecturer's example policy, not a universal requirement. Teams can choose other branch and release strategies.

## 1. Why Multibranch Pipelines?

A repository might have the following branches:

```text
repository
├── main
├── dev
├── feature/payment
└── bugfix/login
```

A conventional Pipeline configured for one branch does not automatically give each new feature or bug-fix branch its own job and build history. A Multibranch Pipeline is designed for precisely that use case.

| Branch | Test | Build | Deploy |
|---|---|---|---|
| `main` | Yes | Yes | Yes |
| `dev` | Yes | No | No |
| `feature/payment` | Yes | No | No |
| `bugfix/login` | Yes | No | No |

## 2. Create a Multibranch Pipeline Job

1. Open **Jenkins Dashboard → New Item**.
2. Name the job `my-multibranch-pipeline` (the lecturer uses a technical name; an application name is common in practice).
3. Choose **Multibranch Pipeline** and select **OK**.
4. Open **Branch Sources** and add a **Git** source (the available options depend on installed plugins).
5. Set the repository URL, for example:

   ```text
   https://github.com/Somto93/jenkins-basic-demo.git
   ```

6. Choose the appropriate GitHub checkout credentials, if required. The credential `gitlogindetails` worked for this repository in the user's previous Pipeline checkout, but verify it is still valid.
7. Enable **Discover branches**.
8. If using **Filter by name (with regular expression)** and you want all branch names, enter:

   ```regex
   .*
   ```

9. Under **Build Configuration**, choose **by Jenkinsfile** and set **Script Path** to:

   ```text
   Jenkinsfile
   ```

10. Save the job.

> **Note:** Option labels vary by Jenkins version and Git/branch-source plugins. The `.*` regular expression matches all branch names, but it does not override other discovery filters or the requirement that a branch contain the configured `Jenkinsfile`.

## 3. What Happens During Branch Indexing?

After saving, Jenkins scans branches for the configured `Jenkinsfile`:

```text
Multibranch Pipeline
├── main                → Jenkinsfile found → branch job
├── dev                 → Jenkinsfile found → branch job
├── feature/payment     → Jenkinsfile found → branch job
└── bugfix/login        → Jenkinsfile absent → not built
```

Each discovered, eligible branch gets its own Pipeline job and status history under the Multibranch Pipeline parent job.

To update discovery, select **Scan Multibranch Pipeline Now**. Scanning identifies branches and changes; exactly when a build launches depends on the configured indexing and build-trigger behaviour. To run one branch on demand, open that branch's child job and select **Build Now**.

## 4. Branch-Specific Stage Execution

Multibranch Pipeline provides the `BRANCH_NAME` environment variable, identifying the current branch. In a Declarative Pipeline it can be accessed as:

```groovy
env.BRANCH_NAME
```

A stage can conditionally run through `when`:

```groovy
stage('Build') {
    when {
        expression {
            env.BRANCH_NAME == 'main'
        }
    }
    steps {
        echo "Building branch ${env.BRANCH_NAME}"
    }
}
```

This stage runs on `main` and is skipped for other branches.

## 5. Complete Introductory Jenkinsfile

This version follows the actual sequence in the lecture. The `echo` commands demonstrate branch-aware execution; they **do not yet compile, build images, or deploy an application**.

```groovy
pipeline {
    agent any

    stages {
        stage('Test') {
            steps {
                echo "Testing application on ${env.BRANCH_NAME}"
            }
        }

        stage('Build') {
            when {
                expression {
                    env.BRANCH_NAME == 'main'
                }
            }
            steps {
                echo "Building application on ${env.BRANCH_NAME}"
            }
        }

        stage('Deploy') {
            when {
                expression {
                    env.BRANCH_NAME == 'main'
                }
            }
            steps {
                echo "Deploying application from ${env.BRANCH_NAME}"
            }
        }
    }
}
```

### Expected outcomes

- **`main`:** Test, Build, and Deploy all execute.
- **`dev`:** Test executes; Build and Deploy are skipped by the `when` condition.
- **`feature/payment`:** Test executes; Build and Deploy are skipped by the `when` condition.

## 6. Practical Lecture Walkthrough

The lecturer uses `main` and a second branch named `jenkins-jobs` to demonstrate the policy:

1. Ensure both branches contain the Jenkinsfile.
2. Change the Pipeline so that Test runs on every branch, while Build and Deploy use `when { expression { env.BRANCH_NAME == 'main' } }`.
3. Commit the changes to the corresponding branches (or merge the shared Jenkinsfile as appropriate).
4. Select **Scan Multibranch Pipeline Now**.
5. Inspect the branch jobs and their stage logs.
6. Confirm `jenkins-jobs` runs Test but skips Build and Deploy.
7. Confirm `main` runs all three stages.
8. Create a `feature/payment` branch from `main`, rescan, and confirm Jenkins discovers another branch job that follows the non-main rules.

**Important:** If each branch has a different Jenkinsfile, each branch executes its own version. The policy must be present in the Jenkinsfile used by that branch.

## 7. Adaptation for a Java Maven and Docker Project

The following is a **proposed exercise**, rather than code confirmed to have run in the lecture or in the user's environment. It uses Maven tests on every branch, and Maven packaging plus placeholders for image publishing/deployment on `main` only.

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'jdk-25'
    }

    stages {
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build JAR') {
            when {
                expression {
                    env.BRANCH_NAME == 'main'
                }
            }
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('Build and Push Image') {
            when {
                expression {
                    env.BRANCH_NAME == 'main'
                }
            }
            steps {
                echo 'Add authenticated Docker build/push steps here'
            }
        }

        stage('Deploy') {
            when {
                expression {
                    env.BRANCH_NAME == 'main'
                }
            }
            steps {
                echo 'Add deployment logic here'
            }
        }
    }
}
```

**Prerequisites:** JDK 25 must actually be installed and selected correctly; Maven must be configured under **Manage Jenkins → Tools**; and any future Docker steps require Docker daemon access and securely bound registry credentials. This example does **not** make a production deployment.

## 8. Multibranch vs Regular Pipeline

| Regular Pipeline | Multibranch Pipeline |
|---|---|
| Often configured around one specific SCM branch | Discovers eligible branches and maintains child jobs |
| Limited per-branch overview | Separate stage results and build history per branch |
| Branch configuration often requires more manual management | Automatically discovers new branches during indexing |
| Branch-aware metadata depends on job/plugins | `BRANCH_NAME` is available for branch-aware logic |

A regular Pipeline can be configured with more than one branch pattern, but that is not equivalent to the automatic branch discovery, separate child jobs, and branch-specific metadata provided by Multibranch Pipeline.

## 9. Troubleshooting Checklist

| Symptom | What to check |
|---|---|
| Branch not discovered | Confirm branch discovery behaviour, filters, repository URL, and scan logs. |
| Branch is discovered but no job builds | Confirm the branch contains the configured `Jenkinsfile` at the correct path. |
| Build and Deploy run on a feature branch | Verify `when` conditions and that the branch has the updated Jenkinsfile. |
| `BRANCH_NAME` is empty | Confirm you're running a Multibranch Pipeline rather than the earlier regular Pipeline job. |
| Git checkout fails | Check repository permissions, credential type, URL, and branch availability. |
| Maven fails with `invalid target release: 25` | Verify JDK 25 is installed correctly and `mvn -version` reports Java 25. |
| Newly created branch does not appear immediately | Run **Scan Multibranch Pipeline Now**, or configure a suitable indexing/webhook trigger. |

## 10. Key Takeaways

1. Multibranch Pipeline automatically discovers eligible Git branches and organizes separate Pipeline jobs for them.
2. Each eligible branch must provide the configured `Jenkinsfile`.
3. `env.BRANCH_NAME` identifies the current branch and can drive conditional stage execution.
4. `when` controls which stages run; in the lecture, Test runs everywhere while Build and Deploy run only on `main`.
5. Branch scans, automatic builds, and individual branch builds are related but distinct actions.
6. For real deployments, add suitable branch protection, credentials handling, approvals, and environment-specific safeguards.

## Further Reading

- [Jenkins — Multibranch Pipeline](https://www.jenkins.io/doc/book/pipeline/multibranch/)
- [Jenkins — Declarative Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Jenkins — Using a Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/)

---

**Status:** Lecture walkthrough documented. Jenkinsfiles in this README are instructional examples; do not interpret them as independently verified executions of the user's Jenkins instance.
