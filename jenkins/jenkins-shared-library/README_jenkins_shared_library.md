# Jenkins Shared Libraries — Complete Practical Guide

> **Course:** TechWorld with Nana — Jenkins Shared Library (Parts 1 and 2)  
> **Focus:** Reusable CI/CD code across Java Maven microservices, Jenkins Multibranch Pipelines, and Docker image publishing  
> **Status:** Lecture walkthrough with adapted examples. Commands and repository names presented as examples are **not** claims of a tested deployment in your Jenkins environment.

## Table of contents

1. [Why use Jenkins Shared Libraries?](#1-why-use-jenkins-shared-libraries)
2. [Repository layout](#2-repository-layout)
3. [Build reusable functions with `vars/`](#3-build-reusable-functions-with-vars)
4. [Create and push the library repository](#4-create-and-push-the-library-repository)
5. [Configure a globally available library](#5-configure-a-globally-available-library)
6. [Consume the library from a Jenkinsfile](#6-consume-the-library-from-a-jenkinsfile)
7. [Troubleshooting a missing Dockerfile](#7-troubleshooting-a-missing-dockerfile)
8. [Parameterize shared functions](#8-parameterize-shared-functions)
9. [Extract implementation into `src/` classes](#9-extract-implementation-into-src-classes)
10. [Split Docker build, login, and push](#10-split-docker-build-login-and-push)
11. [Load a library from a Jenkinsfile instead of globally](#11-load-a-library-from-a-jenkinsfile-instead-of-globally)
12. [Library loading approaches compared](#12-library-loading-approaches-compared)
13. [Security and maintainability notes](#13-security-and-maintainability-notes)
14. [Troubleshooting checklist](#14-troubleshooting-checklist)
15. [Further reading](#15-further-reading)

---

## 1. Why use Jenkins Shared Libraries?

Imagine an application composed of ten Java Maven microservices—authentication, payments, orders, notifications, and more. Each service needs its own Jenkins Multibranch Pipeline, but their build workflows overlap:

```text
Microservice A ─┐
Microservice B ─┼─> Shared build logic: Maven → Docker build → login → push
Microservice C ─┘
```

Without a shared library, teams duplicate Groovy functions in each application repository. Updating common behavior (for example changing a registry endpoint, standardizing notifications, or adjusting a Maven command) requires multiple edits and creates a risk of drift.

**A Jenkins Shared Library is a separate, version-controlled repository containing reusable Pipeline code.** Application Jenkinsfiles can then call concise functions such as `buildJar()` or `buildImage('org/app:3.0')`.

The lecturer also describes shared company-wide behavior between applications with different technology stacks—for example Nexus artifact publication, Slack notifications, and common support notifications.

**Benefits:** reuse, consistent behavior, easier maintenance, and collaboration across teams. Shared libraries are particularly useful when real duplication exists; small, highly project-specific Pipelines do not always need one.

## 2. Repository layout

Jenkins conventionally recognises these directories:

```text
jenkins-shared-library/
├── vars/
│   ├── buildJar.groovy
│   ├── buildImage.groovy
│   ├── dockerLogin.groovy
│   └── dockerPush.groovy
├── src/
│   └── com/
│       └── example/
│           └── Docker.groovy
└── resources/
    └── ...                 # Optional shell, JSON, or other resource files
```

| Directory | Role |
|---|---|
| `vars/` | Globally callable Pipeline steps exposed by their **file names**. A file named `buildJar.groovy` with `def call()` is invoked using `buildJar()`. |
| `src/` | Regular Groovy/Java-style classes, for example `com.example.Docker`. They do not automatically receive Pipeline steps. |
| `resources/` | Non-Groovy files that can be read using `libraryResource` when a library is loaded. |

**Important distinction:** The simple external `script.groovy` used in earlier lessons is loaded from one application's workspace via `load 'script.groovy'`. A Jenkins Shared Library is a *separate Git repository* designed for reuse by many Pipelines.

## 3. Build reusable functions with `vars/`

Start with two standalone reusable functions, as in the first part of the lecture.

**`vars/buildJar.groovy`**

```groovy
def call() {
    echo 'Building Java Maven application...'
    sh 'mvn package'
}
```

**`vars/buildImage.groovy`** — initial example with a hardcoded tag:

```groovy
def call() {
    withCredentials([
        usernamePassword(
            credentialsId: 'docker-hub-repo',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )
    ]) {
        sh '''
            set -eu
            IMAGE='somto93/docker-repo:2.0'
            docker build -t "$IMAGE" .
            printf '%s' "$DOCKER_PASS" | docker login \
                --username "$DOCKER_USER" --password-stdin
            docker push "$IMAGE"
        '''
    }
}
```

The `call()` method makes the file callable by its file name. The image reference above is an example adapted to the user's Docker Hub workflow; the lecturer's original demonstration used her own repository.

> **Security:** Bind secrets with Jenkins credentials, not hardcoded values. Use a single-quoted Groovy shell string so credentials are expanded by the shell rather than interpolated into Groovy commands. Avoid logging secret values.

## 4. Create and push the library repository

The lecture uses GitLab. For a GitHub-based workflow, first create a GitHub repository named `jenkins-shared-library`, then from the local project directory run:

```bash
git init
git branch -M main
git add .
git commit -m "Initial Jenkins Shared Library"
git remote add origin git@github.com:Somto93/jenkins-shared-library.git
git push -u origin main
```

The GitHub repository URL is **illustrative** until that repository has actually been created. Jenkins needs read access to it; local Git push authentication is configured separately.

## 5. Configure a globally available library

The lecturer registers the library under **Manage Jenkins → System → Global Trusted Pipeline Libraries**.

| Setting | Lecture meaning / example |
|---|---|
| Name | `jenkins-shared-library` (the import name, not necessarily the Git repository name) |
| Default version | `main`, or preferably a stable Git tag such as `v1.0.0` |
| Allow default version to be overridden | Enable if projects must pin different versions |
| Retrieval method | **Modern SCM** |
| SCM | **Git** |
| Project repository | URL to the Shared Library Git repository |
| Credentials | A Git credential that can read the library repository |

Saving makes the configured library available for Pipeline imports.

### Trusted versus untrusted libraries

The lecturer selects a trusted global library because she authored the example. **Trusted** libraries can execute powerful code with fewer sandbox restrictions; use them only when their contributors and changes are tightly controlled. Untrusted library code has additional restrictions. Do not equate “I wrote it” with an adequate production security review.

### Why pin a library version?

If every Pipeline consumes `main`, a breaking library commit can affect all projects simultaneously. Versioned tags or commits make upgrades predictable:

```groovy
@Library('jenkins-shared-library@v1.0.0') _
```

The annotation must resolve a library configured in Jenkins (unless another supported setup supplies it).

## 6. Consume the library from a Jenkinsfile

The lecturer creates a test application branch and replaces duplicated build methods with Shared Library calls. An application-specific `script.groovy` can still be retained for its own `deployApp()` function.

**Application `Jenkinsfile`:**

```groovy
@Library('jenkins-shared-library') _

def gv

pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'jdk-25'
    }

    stages {
        stage('init') {
            steps {
                script {
                    gv = load 'script.groovy'
                }
            }
        }

        stage('build jar') {
            steps {
                buildJar()
            }
        }

        stage('build image') {
            steps {
                buildImage()
            }
        }

        stage('deploy') {
            steps {
                script {
                    gv.deployApp()
                }
            }
        }
    }
}
```

This Jenkinsfile demonstrates two different sources of functionality:

- `buildJar()` and `buildImage()` are globals supplied by the **Shared Library**.
- `gv.deployApp()` is supplied by the **application-local** `script.groovy`.

The `tools` names must match installations in **Manage Jenkins → Tools**. In the user's Java Maven project, the build targets Java 25; JDK 25 must be installed and usable by the Jenkins agent. This code should not be considered tested in the user's environment until that verification passes.

## 7. Troubleshooting a missing Dockerfile

In the lecturer's first trial, the Maven package step succeeded but the Docker build failed because some branches did **not** contain the application's Dockerfile.

The command:

```bash
docker build -t somto93/docker-repo:2.0 .
```

normally looks for `Dockerfile` in the current build context (`.`). The Shared Library supplies *build logic*, not missing source files.

**Fix demonstrated in the lecture:** add the required Dockerfile to each affected application branch, commit the change, then rebuild the Multibranch Pipeline. An alternate, intentional layout can be supported with `docker build -f path/to/Dockerfile ...`.

**Lesson:** A successful Maven stage does not mean Docker has the files it needs.

## 8. Parameterize shared functions

Hardcoding `somto93/docker-repo:2.0` makes the function unsuitable for multiple services. The lecturer changes the `call` method to accept the image reference as a `String`.

**Updated `vars/buildImage.groovy`:**

```groovy
def call(String imageName) {
    echo "Building and pushing ${imageName}"

    withCredentials([
        usernamePassword(
            credentialsId: 'docker-hub-repo',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )
    ]) {
        withEnv(["DOCKER_IMAGE=${imageName}"]) {
            sh '''
                set -eu
                docker build -t "$DOCKER_IMAGE" .
                printf '%s' "$DOCKER_PASS" | docker login \
                    --username "$DOCKER_USER" --password-stdin
                docker push "$DOCKER_IMAGE"
            '''
        }
    }
}
```

**Call it from an application Jenkinsfile:**

```groovy
buildImage('somto93/docker-repo:3.0')
```

Other projects can pass their own repository and tag. In real CI/CD, generate unique image tags from a build number or Git revision instead of repeatedly overwriting a fixed version tag.

### Jenkins environment variables

Global Pipeline variables can be accessed by functions in `vars/`. For example, in a Multibranch Pipeline:

```groovy
echo "Building branch ${env.BRANCH_NAME}"
```

`BRANCH_NAME` is normally provided for Multibranch builds; a regular single-branch Pipeline is not guaranteed to have it.

## 9. Extract implementation into `src/` classes

Part 2 of the lecture moves common Docker logic into a normal Groovy class:

```text
src/com/example/Docker.groovy
```

Unlike functions in `vars`, ordinary `src` classes do not automatically resolve Pipeline-specific steps such as `sh`, `echo`, and `withCredentials`.

### Pass the Pipeline script context

```groovy
package com.example

class Docker implements Serializable {
    def script

    Docker(script) {
        this.script = script
    }

    def buildDockerImage(String imageName) {
        script.echo "Building Docker image: ${imageName}"
        script.withEnv(["DOCKER_IMAGE=${imageName}"]) {
            script.sh '''
                set -eu
                docker build -t "$DOCKER_IMAGE" .
            '''
        }
    }
}
```

Here `script` stores the Pipeline context; `script.sh(...)` and `script.echo(...)` call Pipeline steps through that context. `implements Serializable` helps Jenkins preserve suitable state across Pipeline pauses and restarts, although variables retained in such classes also need to be serializable.

### Keep `vars/` as the public interface

**`vars/buildImage.groovy`:**

```groovy
import com.example.Docker

def call(String imageName) {
    new Docker(this).buildDockerImage(imageName)
}
```

The application still calls `buildImage('somto93/docker-repo:3.0')` and does not need to know about the `Docker` class. This abstraction allows the library's implementation to evolve without changing every application's Jenkinsfile.

## 10. Split Docker build, login, and push

The lecturer further refactors Docker into three class methods and corresponding global wrappers. This makes them available separately in a Pipeline.

### `src/com/example/Docker.groovy`

```groovy
package com.example

class Docker implements Serializable {
    def script

    Docker(script) {
        this.script = script
    }

    def buildDockerImage(String imageName) {
        script.echo "Building image: ${imageName}"
        script.withEnv(["DOCKER_IMAGE=${imageName}"]) {
            script.sh '''
                set -eu
                docker build -t "$DOCKER_IMAGE" .
            '''
        }
    }

    def dockerLogin() {
        script.echo 'Authenticating to Docker Hub...'
        script.withCredentials([
            script.usernamePassword(
                credentialsId: 'docker-hub-repo',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASS'
            )
        ]) {
            script.sh '''
                set -eu
                printf '%s' "$DOCKER_PASS" | docker login \
                    --username "$DOCKER_USER" --password-stdin
            '''
        }
    }

    def dockerPush(String imageName) {
        script.echo "Pushing image: ${imageName}"
        script.withEnv(["DOCKER_IMAGE=${imageName}"]) {
            script.sh '''
                set -eu
                docker push "$DOCKER_IMAGE"
            '''
        }
    }
}
```

### Wrapper files under `vars/`

**`vars/buildImage.groovy`:**

```groovy
import com.example.Docker

def call(String imageName) {
    new Docker(this).buildDockerImage(imageName)
}
```

**`vars/dockerLogin.groovy`:**

```groovy
import com.example.Docker

def call() {
    new Docker(this).dockerLogin()
}
```

**`vars/dockerPush.groovy`:**

```groovy
import com.example.Docker

def call(String imageName) {
    new Docker(this).dockerPush(imageName)
}
```

### Use the separate operations in a Jenkinsfile

```groovy
stage('Build and Push Image') {
    steps {
        script {
            def imageName = 'somto93/docker-repo:3.0'
            buildImage(imageName)
            dockerLogin()
            dockerPush(imageName)
        }
    }
}
```

The lecturer demonstrates a successful run after this refactor.

> **Practical caution:** `docker login` may persist registry authentication in the agent's Docker configuration. Prefer short-lived isolated agents, carefully scoped credentials, and cleanup of authentication state. Production pipelines may instead wrap the push within a single credential-scoped step or use an appropriate credential helper.

## 11. Load a library from a Jenkinsfile instead of globally

The lecturer removes the global Shared Library registration to illustrate a library needed by only a few Pipeline jobs. Instead of `@Library`, she uses the runtime **`library` step** with a configured retriever.

**Example inside a Pipeline stage:**

```groovy
stage('Load Shared Library') {
    steps {
        script {
            library(
                identifier: 'jenkins-shared-library@main',
                retriever: modernSCM([
                    $class: 'GitSCMSource',
                    remote: 'https://github.com/Somto93/jenkins-shared-library.git',
                    credentialsId: 'gitlogindetails'
                ])
            )
        }
    }
}
```

This GitHub URL is illustrative until that repository exists. The credential ID must identify a Git credential with permission to read it.

Then use the library's `vars` functions in subsequent stages:

```groovy
stage('Build JAR') {
    steps {
        buildJar()
    }
}

stage('Build and Push') {
    steps {
        script {
            def imageName = 'somto93/docker-repo:3.0'
            buildImage(imageName)
            dockerLogin()
            dockerPush(imageName)
        }
    }
}
```

### Full minimal runtime-loading example

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'jdk-25'
    }

    stages {
        stage('Load Shared Library') {
            steps {
                script {
                    library(
                        identifier: 'jenkins-shared-library@main',
                        retriever: modernSCM([
                            $class: 'GitSCMSource',
                            remote: 'https://github.com/Somto93/jenkins-shared-library.git',
                            credentialsId: 'gitlogindetails'
                        ])
                    )
                }
            }
        }

        stage('Build JAR') {
            steps {
                buildJar()
            }
        }

        stage('Build and Push Image') {
            steps {
                script {
                    def imageName = 'somto93/docker-repo:3.0'
                    buildImage(imageName)
                    dockerLogin()
                    dockerPush(imageName)
                }
            }
        }
    }
}
```

**Nuance:** `library(...)` loads code while the Pipeline runs; it is not identical to the compile-time `@Library` annotation. Because of that, direct imports of newly loaded `src` classes into the Jenkinsfile cannot work the same way after compilation. The example uses functions exposed by `vars/`.

An explicitly retrieved library does **not** automatically become trusted. Jenkins still applies the relevant library and sandbox security restrictions.

## 12. Library loading approaches compared

| Aspect | Globally configured `@Library` | Runtime `library(...)` |
|---|---|---|
| Where configured | Jenkins administrator registers it in the UI | Jenkinsfile supplies the retriever and version |
| Example | `@Library('jenkins-shared-library@v1.0.0') _` | `library(identifier: 'jenkins-shared-library@v1.0.0', retriever: ...)` |
| When resolved | During compilation | During Pipeline execution |
| Compile-time imports | Supported for library classes | Cannot retroactively add compile-time imports |
| Useful for | Widely shared, centrally managed libraries | Project-specific or dynamically selected libraries |
| Security | Trusted/untrusted according to configuration | Still subject to Jenkins security restrictions |

The lecturer also highlights that versions may be branches, tags or supported commit references. A fixed, reviewed tag is preferable for stable production automation.

## 13. Security and maintainability notes

- **Pin versions:** Prefer stable Shared Library tags rather than unreviewed changes on `main` for critical pipelines.
- **Restrict trusted library changes:** A trusted global library can run privileged code and should be protected with repository access controls and review.
- **Store credentials in Jenkins:** Use `withCredentials`, not secrets in Groovy source files or `Jenkinsfile`.
- **Avoid Groovy secret interpolation:** Let the shell expand bound environment variables in single-quoted Groovy shell scripts.
- **Do not mistake shared code for shared files:** Each service still needs its own `pom.xml`, Dockerfile and application sources, unless the pipeline explicitly obtains them elsewhere.
- **Validate parameters:** Image names and tags eventually reach shell commands; validate or constrain untrusted input before using it.
- **Protect Docker access:** On an agent, access to the host Docker socket can be root-equivalent. Isolated build agents are safer for shared CI systems.
- **Keep application-specific logic local:** Only move genuinely reusable behavior into the Shared Library.

## 14. Troubleshooting checklist

| Symptom | Likely cause | What to check |
|---|---|---|
| `No such DSL method 'buildJar'` | Library not loaded, `vars` filename mismatch, or missing `call()` | Import name, library retrieval logs, `vars/buildJar.groovy` |
| `Could not find any definition of libraries` | Name not globally configured or wrong import | Jenkins System → Global Libraries; or use runtime `library(...)` |
| Library Git checkout fails | Repository URL or credentials are wrong | Shared Library remote URL, Git PAT/SSH credential permissions |
| Maven reports `invalid target release: 25` | Build uses an older JDK | Agent `java`, `javac`, `mvn -version`, configured `jdk` tool |
| JDK installer reports `AccessDeniedException` | Directory ownership/permissions or incomplete installation | JDK tool directory and Jenkins user permissions; avoid changing the whole Jenkins home blindly |
| Docker cannot read Dockerfile | Dockerfile missing from selected branch/context | `Dockerfile`, working directory, `docker build -f` and SCM branch |
| `docker: command not found` | Docker CLI missing from agent | `docker --version` on the execution agent |
| Docker permission denied | Agent cannot access Docker daemon | Socket mount, group access, or remote Docker endpoint |
| `docker login` gets `/v2/` 404 | Registry UI port used instead of Docker Registry API port | Docker hosted connector, registry host:port |
| Credentials not found | Wrong credential ID/type/scope | Credential ID and domain; check Jenkins bindings |
| Docker image name invalid | Wrong tag, literal placeholder, or malformed variable | Print only non-secret image reference; check `docker build -t` argument |

## 15. Further reading

- [Jenkins documentation — Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/)
- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Using credentials in Jenkins](https://www.jenkins.io/doc/book/using/using-credentials/)
- [Jenkins Pipeline Steps Reference](https://www.jenkins.io/doc/pipeline/steps/)

---

## Summary

The lecture builds a Shared Library in two stages:

1. **Part 1:** Create `vars` functions, publish a library Git repository, configure it globally, import it from Jenkinsfiles, troubleshoot a missing Dockerfile, and parameterize the Docker image name.
2. **Part 2:** Move common implementation into a `src/com/example/Docker.groovy` class, pass Pipeline context into that class, expose separate build/login/push wrappers in `vars`, and demonstrate runtime loading of a library from a Jenkinsfile.

**Key principle:** Keep each application's Jenkinsfile focused on *what stages run*, and put broadly reusable *how-to-execute* logic in a versioned, carefully maintained Shared Library.
