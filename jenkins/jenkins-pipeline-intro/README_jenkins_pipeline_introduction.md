# Jenkins Pipeline: Introduction and Creating Your First Pipeline Job

> **DevOps Bootcamp Notes — TechWorld with Nana**  
> **Topic:** Moving from Jenkins Freestyle jobs to Pipeline as Code  
> **Project:** Java Maven application  
> **Pipeline definition:** Declarative Jenkinsfile stored in Git

## Overview

In the previous exercise, a Jenkins **Freestyle job** built a Java Maven application, ran tests, built a Docker image, and pushed it to a Docker repository. This lesson introduces **Pipeline jobs**, where the workflow is described as code in a `Jenkinsfile` instead of being assembled primarily through the Jenkins UI.

This lesson covers:

1. Creating a Jenkins Pipeline job.
2. Choosing between an inline Pipeline script and **Pipeline script from SCM**.
3. Connecting Jenkins to a Git repository.
4. Creating a `Jenkinsfile` in the repository.
5. Understanding basic Declarative Pipeline syntax.
6. Running the pipeline and reading its stage results.
7. Understanding the advantages over chained Freestyle jobs.

> **Scope:** The sample `Jenkinsfile` in this lesson uses `echo` statements only. It demonstrates pipeline structure; it does **not** yet compile, test, containerize, push, or deploy the Java application.

## Prerequisites

- A working Jenkins installation with Pipeline and Git support.
- Access to a Git repository and appropriate credentials if required.
- A branch where you can commit a `Jenkinsfile`.
- A Jenkins agent/executor available for the pipeline to run.

For this hands-on adaptation, use the existing GitHub repository:

- **Repository:** [`Somto93/jenkins-basic-demo`](https://github.com/Somto93/jenkins-basic-demo)
- **Repository URL:** `https://github.com/Somto93/jenkins-basic-demo.git`
- **Branch:** `dev`

The lecturer demonstrates a GitLab repository on a branch named `jenkins-jobs`; the GitHub repository and `dev` branch above are substitutions for this project's environment.

## 1. Create a Pipeline job

1. Open the **Jenkins Dashboard**.
2. Select **New Item**.
3. Enter a name, for example `my-pipeline`.
4. Select **Pipeline** (not **Freestyle project**).
5. Click **OK**.
6. Scroll to the **Pipeline** configuration section.

## 2. Choose a Pipeline definition

The **Definition** dropdown offers two common options:

| Option | Description | Use case |
| --- | --- | --- |
| **Pipeline script** | Write the Groovy-based pipeline directly in the Jenkins UI. | Quick experiments or demonstrations. |
| **Pipeline script from SCM** | Jenkins reads a pipeline definition file from a source-control repository. | Recommended for version-controlled Pipeline as Code. |

Select **Pipeline script from SCM** for this exercise. Storing the pipeline alongside the application allows it to be reviewed, changed, and versioned through Git.

### A note on Groovy and the sandbox

Jenkins pipelines use a Groovy-based domain-specific language (DSL). In the inline script editor, Jenkins can show a **Use Groovy Sandbox** setting. The sandbox restricts certain operations and may require administrator approval for disallowed method signatures.

The SCM-based job configuration no longer displays the same inline script editor, but this does **not** imply that source-controlled Pipeline scripts bypass Jenkins security restrictions.

## 3. Connect the Pipeline to GitHub

In the job's **Pipeline** section, enter:

| Field | Value |
| --- | --- |
| **Definition** | `Pipeline script from SCM` |
| **SCM** | `Git` |
| **Repository URL** | `https://github.com/Somto93/jenkins-basic-demo.git` |
| **Credentials** | Existing GitHub credentials, if the repository or access method requires them |
| **Branches to build** | `*/dev` |
| **Script Path** | `Jenkinsfile` |

Click **Save**.

The standard filename is **`Jenkinsfile`**, with no extension. With `Script Path` set to `Jenkinsfile`, Jenkins looks in the **root of the selected branch**. You can use another path or name, but you must update **Script Path** accordingly.

### Expected first failure if the file is absent

If you select **Build Now** before adding the `Jenkinsfile`, Jenkins cannot load the pipeline definition. An error may resemble:

```text
Unable to find Jenkinsfile from git
```

This is an expected teaching example: Jenkins is connected to the repository, but the file it needs has not yet been committed.

## 4. Create the Jenkinsfile in the repository

1. Open the GitHub repository.
2. Switch to the `dev` branch.
3. Select **Add file → Create new file**.
4. Name the file `Jenkinsfile`.
5. Paste this **Declarative Pipeline** example:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the application...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
            }
        }
    }
}
```

6. Commit the file to the `dev` branch.

This file provides a valid basic pipeline that prints a message in each stage.

## 5. Understand the Declarative Pipeline syntax

| Keyword | Purpose |
| --- | --- |
| `pipeline` | Defines the Declarative Pipeline. |
| `agent any` | Runs the pipeline on an available Jenkins agent/executor. |
| `stages` | Contains the named phases of the workflow. |
| `stage('Build')` | Creates a stage called `Build` in the Jenkins stage view. |
| `steps` | Contains work executed within a stage. |
| `echo` | Prints text to the Jenkins log; it does not build the application. |

### Declarative vs. Scripted pipelines

**Declarative Pipeline** uses a defined structure:

```groovy
pipeline {
    agent any
    stages {
        stage('Example') {
            steps {
                echo 'Hello from Declarative Pipeline'
            }
        }
    }
}
```

**Scripted Pipeline** is more directly Groovy-oriented and commonly starts with a `node` block:

```groovy
node {
    stage('Example') {
        echo 'Hello from Scripted Pipeline'
    }
}
```

The lecturer starts with Declarative Pipeline because the structure is easier to learn. Not every Jenkinsfile must use Declarative syntax; Scripted Pipeline is another supported approach.

## 6. Run and inspect the Pipeline

1. Return to Jenkins.
2. Open **`my-pipeline`**.
3. Select **Build Now**.
4. Open the build's **Console Output** and, if available, **Pipeline Stage View**.

The conceptual sequence is:

```text
GitHub repository (dev)
        |
        v
Load Jenkinsfile from SCM
        |
        v
      Build
        |
        v
       Test
        |
        v
      Deploy
```

For this example, the stage logs should contain messages like:

```text
Building the application...
Testing the application...
Deploying the application...
```

A successful run should finish with `Finished: SUCCESS` (assuming checkout, agent allocation, and execution all succeed).

### Why might a Checkout SCM stage appear?

Jenkins must retrieve the pipeline definition from the configured repository. The Jenkins UI may show an SCM checkout step even though it was not explicitly written as a stage in the example.

Declarative pipelines also generally perform an implicit source checkout when using an agent, unless configured otherwise. These checkout behaviors are related but should not be confused with the `Build`, `Test`, and `Deploy` stages that we explicitly declared.

### Troubleshooting checks

| Symptom | Check |
| --- | --- |
| `Jenkinsfile` not found | Confirm the filename, branch (`dev`), and `Script Path`. |
| Git checkout fails | Check repository URL, network connectivity, and Git credentials. |
| Pipeline remains queued | Check that an appropriate agent/executor is available. |
| Pipeline syntax error | Check braces, quotes, and the `pipeline` / `stages` / `stage` / `steps` structure. |
| Stage displays success but no actual build artifact | This lesson uses `echo` only; no build command has been added yet. |

## 7. Why use Pipeline instead of chained Freestyle jobs?

The lecture identifies two major advantages.

### 7.1 Flexible workflow logic

Freestyle jobs rely heavily on UI configuration and plugins for more complicated behavior. With Pipeline as Code, workflows can express:

- Conditional execution.
- Variables and parameters.
- Parallel work, such as independent test suites.
- Approval or user-input steps.
- Build, test, deployment, and notification behavior.

Some advanced capabilities still use Jenkins plugins, but Pipeline provides a more expressive, code-oriented way to compose them.

### 7.2 Easier maintenance of multi-stage workflows

A historical Freestyle workflow might look like this:

```text
Freestyle: Test
      |
      v
Freestyle: Build
      |
      v
Freestyle: Docker Image
      |
      v
Freestyle: Push
      |
      v
Freestyle: Deploy
```

A Pipeline keeps related stages in **one version-controlled workflow**:

```text
Jenkins Pipeline
  |-- Build
  |-- Test
  |-- Docker Image
  |-- Push
  `-- Deploy
```

Changing a tool, modifying a build command, or reviewing the execution flow becomes easier when the workflow lives in a `Jenkinsfile` instead of many separate UI-configured jobs.

## 8. How this connects to our Java Maven and Docker project

The longer-term project workflow is expected to evolve from a teaching example into real commands:

```text
Checkout GitHub source
        |
        v
Maven tests and package
        |
        v
Build Docker image
        |
        v
Authenticate to Docker Hub or Nexus
        |
        v
Push versioned image
        |
        v
Deployment (in later exercises)
```

At this stage **we have not implemented that real workflow in the Pipeline job**. The first Jenkinsfile verifies that Jenkins can read a version-controlled pipeline definition and display its stages.

## 9. Key takeaways

- A Jenkins Pipeline job defines multiple stages in a single workflow.
- **Pipeline script from SCM** keeps that workflow in version control.
- The standard pipeline file is named **`Jenkinsfile`**.
- Jenkins supports **Declarative** and **Scripted** Pipeline syntax.
- Declarative Pipeline commonly uses `pipeline`, `agent`, `stages`, `stage`, and `steps`.
- Jenkins provides stage-level visibility into successful and failed tasks.
- Pipeline as Code is easier to version and maintain than many chained, UI-configured Freestyle jobs.

## Next lesson

Explore **Jenkinsfile syntax** in greater detail and replace the introductory `echo` steps with actual commands to build, test, and package the application.

---

**Learning status:** Lecture notes and illustrative configuration documented. The `Jenkinsfile` in this README is a teaching example and has not been independently executed against the user's Jenkins instance.
