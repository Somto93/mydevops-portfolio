# Versioning Your Application with Maven, Jenkins and Docker

> **TechWorld with Nana — DevOps Bootcamp lecture notes**  
> A step-by-step record of the tutor's application-versioning demonstration, followed by a safer implementation adapted to a GitHub-hosted Maven project.

## Table of contents

1. [Why application versions matter](#1-why-application-versions-matter)
2. [Major, minor, patch and qualifiers](#2-major-minor-patch-and-qualifiers)
3. [Where build tools store versions](#3-where-build-tools-store-versions)
4. [Increment a Maven version locally](#4-increment-a-maven-version-locally)
5. [Tutor's Jenkins pipeline flow](#5-tutors-jenkins-pipeline-flow)
6. [Create a dynamic Docker image tag](#6-create-a-dynamic-docker-image-tag)
7. [Make the Dockerfile version-independent](#7-make-the-dockerfile-version-independent)
8. [Full illustrative Jenkinsfile](#8-full-illustrative-jenkinsfile)
9. [Push and test the pipeline](#9-push-and-test-the-pipeline)
10. [Troubleshooting](#10-troubleshooting)
11. [Important production considerations](#11-important-production-considerations)
12. [References](#12-references)

---

## 1. Why application versions matter

When developers finish a feature or bug fix, the team releases an updated application. Each release needs an identifiable version so people can distinguish it from previous releases and know which code and image were shipped.

The tutor first demonstrates updating a Maven version **locally**, then moves that logic into a **Jenkins pipeline**, so that new application and Docker image versions can be generated during the build.

### Flow covered in the lesson

```text
Git repository / commit
        |
        v
Jenkins checks out source
        |
        v
Increment Maven project version (pom.xml)
        |
        v
mvn clean package --> target/<artifact>-<new-version>.jar
        |
        v
Read new version --> append Jenkins BUILD_NUMBER
        |
        v
Docker build -t <repository>:<version>-<build-number>
        |
        v
Docker login --> Docker push
        |
        v
Deploy (placeholder in tutor's example)
```

## 2. Major, minor, patch and qualifiers

A common version format is:

```text
MAJOR.MINOR.PATCH[-QUALIFIER]
  1  .  2  .  3  -SNAPSHOT
```

| Part | General purpose | Example |
| --- | --- | --- |
| Major | Large or potentially incompatible change | `1.2.3` → `2.0.0` |
| Minor | New features or meaningful compatible improvements | `1.2.3` → `1.3.0` |
| Patch / incremental | Smaller fixes or updates | `1.2.3` → `1.2.4` |
| Suffix / qualifier | Marks a pre-release or development build | `1.2.3-SNAPSHOT`, `1.2.3-RC1` |

**Lecture nuance:** The tutor describes the scale of changes as the deciding factor for major/minor/patch. In strict Semantic Versioning, the distinction is **API compatibility**: breaking changes increase major, backward-compatible features increase minor, and backward-compatible fixes increase patch. Teams choose the policy appropriate for their application.

The tutor's example starts with a Maven project version similar to:

```xml
<version>1.1.0-SNAPSHOT</version>
```

## 3. Where build tools store versions

| Technology | Typical project version file |
| --- | --- |
| Maven | `pom.xml` |
| Gradle | `build.gradle` or `build.gradle.kts` |
| npm / Yarn | `package.json` |

The lesson uses **Java + Maven** throughout.

## 4. Increment a Maven version locally

The tutor uses the following Maven plugin goals:

- **`build-helper:parse-version`** reads the existing version and exposes properties including `parsedVersion.majorVersion`, `parsedVersion.minorVersion`, and `parsedVersion.nextIncrementalVersion`.
- **`versions:set`** changes the project version in `pom.xml`.
- **`versions:commit`** accepts that POM edit by removing the `pom.xml.versionsBackup` file. **This is not a Git commit.**

### Increase patch number

Run in the directory containing `pom.xml`:

```bash
mvn build-helper:parse-version versions:set \
  -DnewVersion='${parsedVersion.majorVersion}.${parsedVersion.minorVersion}.${parsedVersion.nextIncrementalVersion}' \
  versions:commit
```

For example, `1.1.0-SNAPSHOT` can become `1.1.1`.

The single quotes preserve `${...}` so the **Maven plugin**, rather than your shell, resolves the properties.

### Increase minor number (lecture concept)

The tutor also demonstrates selecting the next minor-version property instead of the next patch-version property. Her example keeps the existing incremental component, so the resulting version need not reset patch to zero. For conventional `MAJOR.MINOR.0` releases, reset the patch component according to your team's release policy.

### Observe the change

```bash
mvn help:evaluate -Dexpression=project.version -q -DforceStdout
```

And inspect `pom.xml`. The version-update command alters the **working copy** of `pom.xml`; it does not push a commit to GitHub automatically.

## 5. Tutor's Jenkins pipeline flow

The lecturer intentionally writes the build logic **directly in the Jenkinsfile**, without Shared Libraries or an external `script.groovy`, so that the versioning demonstration stays easy to follow.

The initial pipeline contains:

1. `build app`: `mvn package`
2. `build image`: Docker build/login/push with a hardcoded tag
3. `deploy`: an empty placeholder

She adds **`increment version` before `build app`**, changes `mvn package` to **`mvn clean package`**, and generates a new Docker tag.

### Increment-version stage

```groovy
stage('Increment Version') {
    steps {
        echo 'Incrementing application version...'
        sh '''
            mvn build-helper:parse-version versions:set \
              -DnewVersion='${parsedVersion.majorVersion}.${parsedVersion.minorVersion}.${parsedVersion.nextIncrementalVersion}' \
              versions:commit
        '''
    }
}
```

**Why three single quotes?** The Groovy string is passed literally to the shell, so Jenkins/Groovy does not attempt to interpolate the Maven `${parsedVersion...}` expressions. The shell's single-quoted `-DnewVersion` value then lets Maven resolve the properties.

### Clean and package

```groovy
stage('Build Application') {
    steps {
        sh 'mvn clean package'
    }
}
```

`clean` deletes the old `target` output and prevents old-version JARs from being accidentally included in the Docker image.

## 6. Create a dynamic Docker image tag

The tutor builds an image name using:

```text
Docker image = repository : application-version - Jenkins-build-number
Example      somto93/docker-repo:1.1.1-25
```

Jenkins provides `env.BUILD_NUMBER` for each job build. The new project version is read after the Maven version bump.

### Tutor's version-reading idea

The lecturer reads `pom.xml` using `readFile` and matches a `<version>...</version>` element with a Groovy regular expression. She then extracts a capture group and constructs `env.IMAGE_NAME`.

**Practical caution:** A real POM can contain **multiple** `<version>` tags (parent, dependencies, plugins), so matching the first XML tag is fragile. A safer alternative is to ask Maven for the effective project version:

```groovy
def version = sh(
    script: 'mvn help:evaluate -Dexpression=project.version -q -DforceStdout',
    returnStdout: true
).trim()

env.IMAGE_NAME = "somto93/docker-repo:${version}-${env.BUILD_NUMBER}"
echo "Image: ${env.IMAGE_NAME}"
```

Use the **same `env.IMAGE_NAME`** for both `docker build` and `docker push`.

## 7. Make the Dockerfile version-independent

### The problem demonstrated

An old Dockerfile might copy a fixed file:

```dockerfile
COPY target/java-maven-app-1.1.0-SNAPSHOT.jar /app/app.jar
```

After the build increments the version, that filename no longer exists.

The tutor introduces a wildcard (matching the JAR regardless of version) and explains why `mvn clean package` should remove stale JARs first. She also changes the startup instruction to a shell-executed form to use wildcard expansion.

### Cleaner Dockerfile for your exercise

A simpler version-independent approach is to give the JAR a **constant name inside the image**, while the source filename can change:

```dockerfile
FROM amazoncorretto:25-alpine-jdk
WORKDIR /app
COPY target/*.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

This works when the wildcard matches **exactly one JAR** in the Docker build context. It avoids shell wildcard expansion at container startup, and uses the exec form of `ENTRYPOINT`.

**Important:** If your build creates additional JARs (for example `*-sources.jar`, `*-javadoc.jar`, or a second executable), use a more precise filename selection or rename the intended JAR in a preparation stage. `mvn clean package` does not guarantee a single JAR for every Maven project.

## 8. Full illustrative Jenkinsfile

> This is a practical adaptation of the tutor's pipeline for your `Somto93/jenkins-basic-demo` exercise. It is not a claim that the file is already installed in your repository.

Prerequisites:

- Jenkins Maven installation named `Maven`.
- A **working** Jenkins JDK 25 installation. The name below (`JDK-25`) must match the name actually configured under **Manage Jenkins → Tools**; change it if your working tool uses a different name.
- Jenkins agent able to execute Docker commands.
- Username/password Jenkins credential with ID `docker-hub-repo`.
- Java project and Dockerfile available in the checkout.

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK-25'
    }

    stages {
        stage('Verify Tools') {
            steps {
                sh 'java -version && javac -version && mvn -version && docker --version'
            }
        }

        stage('Increment Version') {
            steps {
                sh '''
                    set -eu
                    mvn build-helper:parse-version versions:set \
                      -DnewVersion='${parsedVersion.majorVersion}.${parsedVersion.minorVersion}.${parsedVersion.nextIncrementalVersion}' \
                      versions:commit
                '''
                script {
                    def appVersion = sh(
                        script: 'mvn help:evaluate -Dexpression=project.version -q -DforceStdout',
                        returnStdout: true
                    ).trim()
                    env.IMAGE_NAME = "somto93/docker-repo:${appVersion}-${env.BUILD_NUMBER}"
                    echo "Versioned image: ${env.IMAGE_NAME}"
                }
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t "$IMAGE_NAME" .'
            }
        }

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
                        printf '%s' "$DOCKER_PASS" | docker login \
                          --username "$DOCKER_USER" --password-stdin
                        docker push "$IMAGE_NAME"
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment is not implemented in this lecture.'
            }
        }
    }
}
```

**Branch protection:** This reproduces the lecture's basic flow, without a branch gate. In a real Multibranch Pipeline, protect the image-push/deployment stages with `when { branch 'main' }` (or your chosen release branch), and decide whether version incrementing should also be release-only.

**Docker Hub:** The example assumes `somto93/docker-repo` exists and the configured Docker Hub credential can push to it.

## 9. Push and test the pipeline

### Local Git commands

After changing your `Jenkinsfile` and `Dockerfile`, run in the application repo:

```bash
git status
git add Jenkinsfile Dockerfile
git commit -m "Automate Maven and Docker image versioning"
git push origin dev
```

Use the branch your Jenkins job actually builds. A configured GitHub webhook may trigger the job automatically; otherwise select **Build Now**.

### Confirm in Jenkins console

Look for:

1. `Increment Version`: Maven logs show the version changing (for example `1.1.0-SNAPSHOT` → `1.1.1`).
2. `Build Application`: tests pass and Maven generates a JAR with the new version.
3. `Build Docker Image`: image tag includes app version and build number.
4. `Push Docker Image`: Docker Hub reports a successful push.

### Confirm in Docker Hub

Inspect the tags in the Docker Hub repository. A successful demonstration might produce:

```text
somto93/docker-repo:1.1.1-25
```

This is an illustrative tag, not a confirmed build from your environment.

## 10. Troubleshooting

| Symptom | Likely explanation | What to check |
| --- | --- | --- |
| `invalid target release: 25` | Maven is using Java 21 or another older JDK | Check `java -version`, `javac -version`, `mvn -version`, JDK tool configuration |
| `JAVA_HOME ... not defined correctly` | Broken or incomplete JDK installation | Verify tool path contains executable `bin/java` and `bin/javac` |
| Maven `${parsedVersion...}` disappears or is empty | Shell/Groovy interpolated the value before Maven received it | Preserve literal Maven properties with single-quoted shell arguments |
| Wrong version read from POM | A regex matched a dependency or parent version | Use `mvn help:evaluate -Dexpression=project.version` |
| Docker `COPY` cannot find a JAR | Build failed, filename changed, or `target` is excluded by `.dockerignore` | Check `ls -l target/` and Docker build context |
| Multiple JARs match the wildcard | Build produces more than one artifact | Choose or rename the intended runtime JAR |
| Docker permission denied | Jenkins cannot access the Docker daemon | Verify Docker access for the build agent |
| Docker push denied | Incorrect image namespace or credentials | Check repository permissions and `docker-hub-repo` credential |
| Version appears unchanged in GitHub | Jenkins edited only its local workspace | See production considerations below |
| Next build increments the same number | Every build starts from the same Git-committed POM version | Plan a persistent release/version strategy |

## 11. Important production considerations

### 11.1 `versions:commit` is not `git commit`

The Versions Maven Plugin removes its local POM backup; it does **not** make a Git commit. If the `pom.xml` change is not committed back to source control, the next Jenkins checkout may start from the same version again. The Docker tag still differs if `BUILD_NUMBER` changes, but the **application version** may repeat.

### 11.2 Version bump on every build is not always desired

A feature-branch build or failed build might not deserve a release version. A production workflow typically defines when versions advance: for example, on an approved release, a protected branch merge, or a release tag.

### 11.3 Avoid overlapping release builds

Concurrent Jenkins builds can calculate the same version from the same source commit. Consider serializing release jobs and giving each artifact an immutable identifier such as a commit SHA or build number.

### 11.4 Different versioning strategies are valid

Alternatives include Git tags, conventional commits with automated releases, CI run numbers, and commit-based image tags. Pick one source of truth for released application versions and make it reproducible.

### 11.5 Keep credentials out of Pipeline source

Store registry credentials in Jenkins Credentials, pass them via `withCredentials`, and use shell expansion rather than inserting passwords into Groovy-interpolated commands. Use restricted credentials for publishing.

### 11.6 Java tool name must match configuration

Earlier exercises used `jdk-25` in some Jenkinsfiles, while your Docker Jenkins troubleshooting identified a Java executable beneath a directory named `JDK-25`. **The actual Jenkins tool name and verified JDK home must agree**; the directory name alone does not prove the configured tool is valid.

## 12. References

- [MojoHaus — Build Helper Maven Plugin: parse-version](https://www.mojohaus.org/build-helper-maven-plugin/parse-version-mojo.html)
- [MojoHaus — Versions Maven Plugin: usage and backups](https://www.mojohaus.org/versions/versions-maven-plugin/usage.html)
- [Docker — Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Jenkins — Pipeline documentation](https://www.jenkins.io/doc/book/pipeline/)
- [Semantic Versioning 2.0.0](https://semver.org/)

---

### What you learned

You can now explain the major/minor/patch version format, use Maven plugins to increment a project's version, build a versioned JAR in Jenkins, construct a Docker image tag from the application version and Jenkins build number, remove hardcoded JAR filenames from Dockerfiles, and distinguish a successful **demonstration** from a durable **release-versioning strategy**.
