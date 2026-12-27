# Jenkins Pipeline Syntax — Complete Guide (Parts 1 & 2)

> **Course notes:** TechWorld with Nana — Jenkins Pipeline Syntax  
> **Context:** Java Maven application, Jenkins Pipeline, Docker images and Docker Hub/Nexus  
> **Repository used for practice:** [Somto93/jenkins-basic-demo](https://github.com/Somto93/jenkins-basic-demo)

## Overview

A Jenkins Pipeline defines a CI/CD workflow in a `Jenkinsfile`, using a structured, Groovy-based syntax. This README combines the two parts of the Pipeline Syntax lesson in their original order:

1. Post-build actions (`post`)
2. Conditional execution (`when`)
3. Jenkins and custom environment variables (`environment`)
4. Secure credentials (`credentials()` and `withCredentials`)
5. Build tools (`tools`)
6. Build parameters (`parameters`)
7. Loading external Groovy scripts (`load`)
8. Replaying a Pipeline build (`Replay`)
9. Pausing for user input (`input`)
10. Assigning input values for later use

The examples below demonstrate syntax; they are not claims that every example has been deployed or run successfully in the practice environment.

---

## 1. Basic Declarative Pipeline structure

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

| Directive | Role |
| --- | --- |
| `pipeline` | Defines a Declarative Pipeline. |
| `agent any` | Runs the Pipeline on any suitable available Jenkins agent/executor. |
| `stages` | Contains the named phases of work. |
| `stage` | Represents one phase, such as Build, Test or Deploy. |
| `steps` | Contains actions performed in that phase. |
| `echo` | Writes a message to the build log. |

## 2. `post`: run actions after execution

A top-level `post` section runs actions according to the overall Pipeline result. Common conditions are:

| Condition | Meaning |
| --- | --- |
| `always` | Runs regardless of the Pipeline's outcome. |
| `success` | Runs when the Pipeline succeeds. |
| `failure` | Runs when the Pipeline fails. |
| `changed` | Runs when the result changes compared with the previous build. |

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application...'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished — record logs or clean up'
        }
        success {
            echo 'Pipeline succeeded'
        }
        failure {
            echo 'Pipeline failed — investigate console output'
        }
        changed {
            echo 'Pipeline result changed since the previous build'
        }
    }
}
```

**Practical uses:** Notify a team, archive reports, or perform cleanup. A `post` block can also be added to an individual stage if the action should depend on that stage's outcome.

## 3. `when`: run stages conditionally

The `when` directive decides whether Jenkins enters a stage. The lecture uses development and main branch checks as examples.

```groovy
stage('Test') {
    when {
        expression {
            env.BRANCH_NAME == 'dev'
        }
    }
    steps {
        echo 'Running tests for dev'
    }
}
```

Multiple conditions can be combined with Groovy Boolean operators:

```groovy
when {
    expression {
        env.BRANCH_NAME == 'dev' || env.BRANCH_NAME == 'main'
    }
}
```

Other examples include checking `&&` conditions, such as a development branch *and* a custom variable indicating source changes. The logic that calculates such a variable must actually exist; it is not provided automatically.

> **Important for our environment:** `BRANCH_NAME` is normally populated in a **Multibranch Pipeline**. Our practice job has used a regular Pipeline with **Pipeline script from SCM**, so do not assume `env.BRANCH_NAME` is populated in that job. For a known branch, Jenkins can also use its own `when { branch 'dev' }` in suitable Multibranch contexts.

## 4. Environment variables

Jenkins exposes variables such as `BUILD_NUMBER`, `BUILD_URL` and `JOB_NAME`. See the Jenkins instance's built-in reference:

```text
http://YOUR-JENKINS-HOST:8080/env-vars.html
```

Custom variables can be defined for the entire Pipeline:

```groovy
pipeline {
    agent any

    environment {
        VERSION = '1.0.0'
    }

    stages {
        stage('Build') {
            steps {
                echo "Building version ${env.VERSION}"
            }
        }
    }
}
```

An `environment` block within a stage scopes those values to that stage.

### Single versus double quotes in Groovy

```groovy
echo "Building version ${env.VERSION}"  // Interpolates the variable
echo 'Building version ${env.VERSION}'  // Prints the literal text
```

This distinction is particularly important when using credentials, because **Groovy interpolation of secrets should be avoided**.

## 5. Working securely with credentials

The lecture introduces the **Credentials** plugin (credential storage) and **Credentials Binding** plugin (exposure to build steps).

### Approach A: `credentials()` in `environment`

If Jenkins contains a username/password credential whose ID is `server-credentials`:

```groovy
environment {
    SERVER_CREDENTIALS = credentials('server-credentials')
}
```

For username/password credentials, Jenkins provides the combined value and additional `_USR` and `_PSW` environment variables. A global declaration exposes the credential throughout the Pipeline; prefer stage-level scope when only one stage requires it.

### Approach B: `withCredentials` for a particular operation

```groovy
stage('Deploy') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'server-credentials',
                usernameVariable: 'SERVER_USER',
                passwordVariable: 'SERVER_PASS'
            )
        ]) {
            sh '''
                set -eu
                echo 'Deployment credentials loaded'
                # Invoke the deployment command here.
                # Never echo passwords or enable shell tracing for secret values.
            '''
        }
    }
}
```

The `withCredentials` wrapper limits the variables to its block. Jenkins masking helps protect logs but is not a substitute for safe handling. Avoid passing secrets through Groovy-interpolated strings.

### Docker Hub example from our Maven/Docker project

```groovy
stage('Push Docker Image') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'docker-hub-repo',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASS'
            )
        ]) {
            sh '''
                set -eu
                IMAGE="somto93/docker-repo:1.0"
                docker build -t "$IMAGE" .
                printf '%s' "$DOCKER_PASS" | docker login \
                    --username "$DOCKER_USER" --password-stdin
                docker push "$IMAGE"
            '''
        }
    }
}
```

This example assumes the Docker Hub repository and Jenkins credential ID exist. The agent also requires Docker CLI and authorized access to a Docker daemon.

## 6. `tools`: provide configured build tools

The lesson covers the built-in Declarative Pipeline tool types **JDK**, **Maven** and **Gradle**. The installation names must exactly match **Manage Jenkins → Tools**.

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'jdk-25'
    }

    stages {
        stage('Verify Java') {
            steps {
                sh '''
                    echo "JAVA_HOME=$JAVA_HOME"
                    java -version
                    javac -version
                    mvn -version
                '''
            }
        }
    }
}
```

**Applied learning:** Our Java Maven project targets **Java 25**. The Java compiler used by Maven must support that target, even if the Jenkins controller itself runs on Java 21. A `tools` directive does not repair a damaged JDK installation: the named JDK must install successfully and contain its expected `bin/java` and `bin/javac` executables.

For Node.js, npm, Yarn and other tools, use an appropriate installed runtime, container image, or Jenkins-supported tooling/plugin rather than assuming they are native `tools` types.

---

# Part 2 — Parameters, Groovy scripts, Replay and human input

## 7. Build parameters: values supplied before execution

The `parameters` directive allows users to control aspects of the build before they run it.

| Type | Typical use |
| --- | --- |
| `string` | Manually enter an application version. |
| `choice` | Select a supported deployment version. |
| `booleanParam` | Enable or skip a test stage. |

```groovy
pipeline {
    agent any

    parameters {
        choice(
            name: 'VERSION',
            choices: ['1.0', '1.1', '1.2'],
            description: 'Select the version to deploy'
        )
        booleanParam(
            name: 'EXECUTE_TESTS',
            defaultValue: true,
            description: 'Execute application tests'
        )
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
            }
        }

        stage('Test') {
            when {
                expression { params.EXECUTE_TESTS }
            }
            steps {
                echo 'Running tests...'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying version ${params.VERSION}"
            }
        }
    }
}
```

### Why “Build with Parameters” may not appear immediately

After committing a new Jenkinsfile with `parameters`, run the job once so Jenkins reads the updated file and applies the job's parameter definition. The job should then display **Build with Parameters** for subsequent runs.

The lecturer disables `EXECUTE_TESTS` to demonstrate that the Test stage is skipped and selects a version for the Deploy message.

## 8. External Groovy scripts with `load`

Large Jenkinsfiles become difficult to maintain when every stage includes lengthy Groovy logic. The lecture moves the functions into a separate file.

```text
java-maven-app/
├── Jenkinsfile
├── script.groovy
├── pom.xml
└── src/
```

### `script.groovy`

```groovy
def buildApp() {
    echo 'Building the application...'
}

def testApp() {
    echo 'Testing the application...'
}

def deployApp() {
    echo "Deploying version ${params.VERSION}"
}

return this
```

`return this` exposes the script object, making the methods callable from the Jenkinsfile.

### `Jenkinsfile`

```groovy
def gv

pipeline {
    agent any

    parameters {
        choice(name: 'VERSION', choices: ['1.0', '1.1', '1.2'])
    }

    stages {
        stage('Init') {
            steps {
                script {
                    gv = load 'script.groovy'
                }
            }
        }
        stage('Build') {
            steps {
                script { gv.buildApp() }
            }
        }
        stage('Test') {
            steps {
                script { gv.testApp() }
            }
        }
        stage('Deploy') {
            steps {
                script { gv.deployApp() }
            }
        }
    }
}
```

The `load` step evaluates a Groovy file in the Jenkins workspace. The variable `gv` is defined outside the stages so all subsequent stages can access the returned script object.

**Connection to our project:** Our existing Pipeline uses the same structure with `gv.buildJar()`, `gv.buildImage()` and `gv.deployApp()` from `script.groovy`.

## 9. Replay: test changes without a new Git commit

The lecturer demonstrates the **Replay** action on a previous Pipeline build:

1. Open a Pipeline's build history.
2. Select a build and click **Replay** (if authorized).
3. Edit its Pipeline script or a supported loaded Groovy script.
4. Run the replayed build and inspect the logs.
5. Commit any validated, permanent changes back to Git.

Replay is useful for experimentation, but it does **not** modify the original Git repository. It can execute new code with access to Jenkins resources and must be restricted to trusted users.

## 10. Declarative stage `input`: pause for a decision

The lesson next demonstrates asking a user to select an environment before a deploy stage proceeds.

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }

        stage('Deploy') {
            input {
                message 'Select the environment to deploy to'
                ok 'Done'
                parameters {
                    choice(
                        name: 'ENVIRONMENT',
                        choices: ['dev', 'staging', 'production'],
                        description: 'Deployment target'
                    )
                }
            }

            steps {
                echo "Deploying to ${ENVIRONMENT}"
            }
        }
    }
}
```

The build pauses until someone submits a selection or aborts the Pipeline. In a Declarative stage `input` directive, the selected parameter is exposed to that stage's steps.

### Two separate selections

```groovy
input {
    message 'Select deployment environments'
    ok 'Done'
    parameters {
        choice(name: 'ENVIRONMENT_1', choices: ['dev', 'staging', 'production'])
        choice(name: 'ENVIRONMENT_2', choices: ['dev', 'staging', 'production'])
    }
}
```

These are **two separate choice parameters**, not one multi-select control. A pipeline would need to handle duplicates and perform the deployment to each requested environment.

## 11. Scripted `input` step: store the user's selection

The lecturer shows an alternative that calls `input(...)` from inside a `script` block and assigns its result.

```groovy
stage('Deploy') {
    steps {
        script {
            def selectedEnvironment = input(
                message: 'Select the deployment environment',
                ok: 'Done',
                parameters: [
                    choice(
                        name: 'ENVIRONMENT',
                        choices: ['dev', 'staging', 'production'],
                        description: 'Choose a destination'
                    )
                ]
            )

            echo "Deploying to ${selectedEnvironment}"
        }
    }
}
```

The `input` step with one parameter returns the selected value. A variable declared with `def` here is local to the script block. If later stages need it, deliberately store it in broader scope; for example:

```groovy
env.DEPLOY_ENV = selectedEnvironment
```

Then, in a subsequent stage:

```groovy
echo "Selected deployment target: ${env.DEPLOY_ENV}"
```

### Declarative stage input versus scripted input

| Declarative `input` directive | Scripted `input(...)` step |
| --- | --- |
| Written directly in a `stage`, beside `steps`. | Called inside `steps`, commonly in `script`. |
| Pauses before the stage's steps. | Pauses at the exact location of the call. |
| Stage steps can use the input parameter. | Return value can be stored in a variable. |
| Good for simple approval and selection. | Good for procedural logic and computed follow-up actions. |

---

## 12. How the concepts fit together

```mermaid
flowchart TD
    A[Start build with parameters] --> B[Checkout repository and Jenkinsfile]
    B --> C[Load script.groovy]
    C --> D[Use configured JDK and Maven to build]
    D --> E{EXECUTE_TESTS?}
    E -->|Yes| F[Run tests]
    E -->|No| G[Skip tests]
    F --> H[Build Docker image]
    G --> H
    H --> I[Authenticate and push to registry]
    I --> J[Request deployment environment]
    J --> K[Deploy to chosen environment]
    K --> L[Post-build notifications and cleanup]
```

This illustrates a *possible future workflow*. It is not a statement that all stages currently exist and work in our practice project.

## 13. Compact syntax reference

| Feature | Syntax | Why it matters |
| --- | --- | --- |
| Post actions | `post { success { ... } }` | Notifications and cleanup based on outcome. |
| Stage conditions | `when { expression { ... } }` | Run or skip a stage based on logic. |
| Environment variables | `environment { VERSION = '1.0' }` | Share build configuration across stages. |
| Built-in variables | `env.BUILD_NUMBER` | Refer to Jenkins-provided build metadata. |
| Parameters | `params.EXECUTE_TESTS` | Access user-supplied build settings. |
| Credentials | `credentials('id')` | Reference a stored credential. |
| Credential scope | `withCredentials([...])` | Limit secrets to specific operations. |
| Tool selection | `tools { jdk 'jdk-25' }` | Make a configured JDK available. |
| External functions | `load 'script.groovy'` | Keep Jenkinsfile readable. |
| Groovy code | `script { ... }` | Execute Groovy statements in Declarative steps. |
| Manual checkpoint | `input { ... }` | Ask a user to approve or choose something. |
| Input as a value | `def x = input(...)` | Capture selection for further logic. |
| Replay | **Replay** in build UI | Test without changing Git immediately. |

## 14. Troubleshooting reminders from our practice project

- **Invalid Java target (`invalid target release: 25`):** Maven was running on JDK 21 while the project targeted Java 25. Verify `java -version`, `javac -version` and `mvn -version` inside the build environment.
- **JDK 25 installation permission error:** An `AccessDeniedException` occurred while Jenkins was unpacking Eclipse Temurin under `/var/jenkins_home/tools/hudson.model.JDK/`. This is a filesystem ownership / extraction issue, not a syntax error in the Jenkinsfile.
- **Case-sensitive JDK names:** `jdk-25` and `JDK-25` are distinct paths and potentially distinct configured tool names on Linux.
- **Invalid Docker image reference:** Use a real repository name and tag. Literal placeholders such as `{PRIVATE_REPO}:{IMAGE_TAG}` are not shell substitutions.
- **Nexus Docker registry port:** The Nexus web interface (`:8081` in our earlier setup) is not automatically a Docker Registry API endpoint. Use the actual Docker repository connector port for `docker login` and `docker push`.
- **Secrets:** Never hardcode or print passwords; use Jenkins credentials and `--password-stdin` for Docker login.

## 15. Key takeaways

1. A Jenkinsfile is an executable, version-controlled description of a CI/CD workflow.
2. `post` and `when` add result-based and conditional execution.
3. `environment`, `parameters` and `tools` let builds use consistent inputs and dependencies.
4. `withCredentials` makes secret-dependent stages possible without embedding passwords in code.
5. External Groovy scripts reduce Jenkinsfile complexity and allow reusable functionality.
6. Replay is a convenient test mechanism, but durable changes belong in Git.
7. `input` introduces human checkpoints for workflows such as staging or production deployment.

## References

- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Jenkins Pipeline: Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/)
- [Jenkins Pipeline Steps Reference](https://www.jenkins.io/doc/pipeline/steps/)
- [Jenkins Credentials Binding Plugin](https://plugins.jenkins.io/credentials-binding/)

---

*Notes based on the provided TechWorld with Nana Pipeline Syntax lecture transcript (Parts 1 and 2), with additional practical clarifications and examples for our Jenkins setup.*
