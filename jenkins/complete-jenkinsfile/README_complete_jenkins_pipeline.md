# Creating a Complete Jenkins Pipeline

> **TechWorld with Nana — Jenkins lecture notes (Part 1)**  
> Convert a Java Maven Freestyle job into a code-defined Pipeline, then refactor it to use an external Groovy script.

## Overview

The lecture recreates the workflow previously configured in a Jenkins Freestyle job:

1. Check out application source code from Git.
2. Package the Java application with Maven (`mvn package`, which normally runs tests).
3. Build a Docker image.
4. Log in to Docker Hub using Jenkins-managed credentials.
5. Push the Docker image to Docker Hub.
6. Run a **deployment placeholder** (no actual deployment is implemented in this lecture segment).

```mermaid
flowchart TD
  A[Git checkout] --> B[Maven package]
  B --> C[Docker build]
  C --> D[Docker Hub login]
  D --> E[Docker push]
  E --> F[Deploy placeholder]
```

## Prerequisites

- A working Jenkins Pipeline job configured to load `Jenkinsfile` from your Git repository.
- Jenkins has Git, Maven, and a suitable JDK configured under **Manage Jenkins → Tools**.
- The Jenkins execution environment can run the Docker CLI and reach the Docker daemon.
- A Docker Hub username/token stored as Jenkins **Username with password** credentials, with the credential ID `docker-hub-repo`.
- A `Dockerfile` in the repository root, and a Java Maven project with `pom.xml`.
- A Docker Hub repository you are authorised to push to.

**For the user's Java Maven project:** the build currently targets **Java 25**, so Maven must use JDK 25. Jenkins itself can continue running on Java 21. Check that the configured JDK 25 installation is valid before running the build; the earlier installation encountered filesystem permission errors.

> **Example values:** `somto93/docker-repo:2.0` and the Jenkins tool names `Maven` / `jdk-25` are examples based on this project. Replace them if your actual Docker Hub repository, tag, or Jenkins tool names differ.

## Approach 1: Define all commands in `Jenkinsfile`

Place the following `Jenkinsfile` in the repository root:

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'jdk-25'
    }

    stages {
        stage('build jar') {
            steps {
                sh 'mvn package'
            }
        }

        stage('build image') {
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
                        IMAGE="somto93/docker-repo:2.0"

                        docker build -t "$IMAGE" .

                        printf '%s' "$DOCKER_PASS" | \
                            docker login --username "$DOCKER_USER" --password-stdin

                        docker push "$IMAGE"
                    '''
                }
            }
        }

        stage('deploy') {
            steps {
                echo 'Deploying application... (placeholder only)'
            }
        }
    }
}
```

### Key directives and commands

| Element | Purpose |
|---|---|
| `agent any` | Schedule work on an available Jenkins agent. |
| `tools { maven 'Maven'; jdk 'jdk-25' }` | Select tool installations configured in Jenkins. |
| `sh 'mvn package'` | Compile, test, and package the application. |
| `withCredentials` | Scope secret environment variables to the registry operation. |
| `docker build -t ... .` | Build and tag the image using the Dockerfile in the current directory. |
| `docker login --password-stdin` | Authenticate without passing the password as a command-line argument. |
| `docker push` | Upload the tagged image. |
| `deploy` | Illustrative placeholder only. |

**Security:** Don't print credentials, commit secrets to Git, or interpolate a Jenkins secret into a Groovy double-quoted shell command. The single-quoted Groovy multiline shell string above lets the shell expand the variables inside the credential binding. In a long-lived environment, use a short-lived access token and scoped credentials.

### Docker Hub versus another registry

Docker Hub is Docker's default registry, so the login command does not need an explicit host. Nexus and other registries require a **real registry endpoint**:

```bash
REGISTRY="your-registry.example.com:PORT"
IMAGE="$REGISTRY/java-maven-app:2.0"

docker build -t "$IMAGE" .
printf '%s' "$REGISTRY_PASSWORD" | \
  docker login "$REGISTRY" --username "$REGISTRY_USERNAME" --password-stdin
docker push "$IMAGE"
```

The Nexus **web UI** port and its **Docker repository connector** port may differ. The image tag, `docker login`, and `docker push` must all target the correct registry endpoint. Prefer HTTPS; an HTTP registry requires explicitly configured trust on the Docker daemon.

## Run the Pipeline

1. Commit and push `Jenkinsfile` to the branch configured in Jenkins (for this project, `dev`).
2. Open Jenkins → your Pipeline job → **Build Now**.
3. Review the Pipeline stages: **Checkout SCM**, **Tool Install**, **build jar**, **build image**, **deploy**.
4. Inspect the console output. A successful image push should show the target repository and tag being pushed.
5. Check Docker Hub for the updated image and tag.

The lecture also shows that Jenkins may temporarily display **Build with Parameters** after parameters have been removed from the Jenkinsfile. Once it executes the updated definition, the UI synchronises with the new configuration.

## Approach 2: Extract logic into `script.groovy`

For larger pipelines, separate stage orchestration from the implementation of build operations.

### Repository layout

```text
jenkins-basic-demo/
├── Jenkinsfile
├── script.groovy
├── Dockerfile
├── pom.xml
└── src/
    ├── main/
    └── test/
```

### `script.groovy`

```groovy
def buildJar() {
    echo 'Building Java application...'
    sh 'mvn package'
}

def buildImage() {
    echo 'Building and pushing Docker image...'

    withCredentials([
        usernamePassword(
            credentialsId: 'docker-hub-repo',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )
    ]) {
        sh '''
            set -eu
            IMAGE="somto93/docker-repo:2.0"

            docker build -t "$IMAGE" .

            printf '%s' "$DOCKER_PASS" | \
                docker login --username "$DOCKER_USER" --password-stdin

            docker push "$IMAGE"
        '''
    }
}

def deployApp() {
    echo 'Deploying application... (placeholder only)'
}

return this
```

`return this` exposes the script object to the `load` step, allowing calls to its functions.

### Refactored `Jenkinsfile`

```groovy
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
                script {
                    gv.buildJar()
                }
            }
        }

        stage('build image') {
            steps {
                script {
                    gv.buildImage()
                }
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

The **`init`** stage loads the external Groovy file; subsequent stages call its functions. The lecture demonstrates committing both files and running the Pipeline successfully.

### Which structure should you use?

| Direct `Jenkinsfile` | External `script.groovy` |
|---|---|
| Straightforward for small exercises. | Keeps a large Pipeline easier to read. |
| All command implementation is visible in one file. | Separates stages from operational logic. |
| Can become verbose. | Adds a second source file to maintain. |

For a substantial team project, Jenkins Shared Libraries can be another reuse mechanism; that is beyond this particular lecture segment.

## What the lecturer demonstrated

- Implemented Maven packaging, image creation, Docker Hub authentication, and image push in one Pipeline.
- Verified that Jenkins executed the stages and the image appeared in Docker Hub.
- Refactored the commands into `script.groovy` and ran the Pipeline again.
- Reused the same Docker image tag on a subsequent push, causing that tag to point to a newly pushed image.

**Caution:** Reusing a tag does not automatically update already running containers. For traceable builds, consider immutable tags (for example a Git commit SHA or Jenkins build number); this is an additional recommendation, not a feature implemented in this lesson.

## Troubleshooting checklist for this project

| Symptom | Check |
|---|---|
| `invalid target release: 25` | Confirm `java -version`, `javac -version`, and `mvn -version` report JDK 25 in the Maven build context. |
| `AccessDeniedException` installing Temurin | Check permissions and incomplete JDK tool directories under `/var/jenkins_home/tools/hudson.model.JDK/`. |
| `docker: not found` | Verify Docker CLI is installed in the Jenkins execution environment. |
| Docker socket permission denied | Check socket group ownership and Jenkins agent permissions; avoid `chmod 666`. |
| Invalid Docker image reference | Use a real repository name and tag, not literal placeholders such as `{PRIVATE_REPO}:{IMAGE_TAG}`. |
| Login failure to Nexus `/v2/` | Confirm the Docker registry connector port, not merely the Nexus web UI port. |
| Build image/deploy stages skipped | Review the earlier failed Maven or tool installation stage. |

## Key takeaways

1. Pipeline as Code replaces UI-only Freestyle configuration with a version-controlled workflow.
2. `tools` selects the named Maven/JDK installations for the build.
3. `withCredentials` gives secure, limited-scope access to repository authentication values.
4. The registry name and image tag must match the target of the push operation.
5. The same CI steps can live directly in `Jenkinsfile` or in functions loaded from `script.groovy`.
6. The demo's `deploy` step is a placeholder, not a completed application deployment.

## Further reading

- [Jenkins Pipeline syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Jenkins Pipeline: Using a Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/)
- [Jenkins Credentials Binding](https://www.jenkins.io/doc/pipeline/steps/credentials-binding/)
- [Docker CLI: docker image push](https://docs.docker.com/reference/cli/docker/image/push/)
