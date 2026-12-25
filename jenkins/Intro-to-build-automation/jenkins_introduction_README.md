# Introduction to Jenkins — Build Automation and CI/CD

> **Study notes from the “Introduction to Jenkins” lecture**  
> **Context:** Java/Gradle application, Docker, Nexus, and remote deployment  
> **Related hands-on project:** [Docker Exercise — Somto93](https://github.com/Somto93/docker-exercise)

## 1. Why Do We Need Jenkins?

In the previous Docker and build-tools exercises, we learned how to:

1. Build a Java application into a **JAR**.
2. Build a **Docker image** containing the application.
3. Push JAR artifacts and Docker images to **Nexus Repository Manager**.
4. Pull the Docker image onto a separate server and run the application.

These steps can be executed manually on a developer's local machine, but repeatedly doing that in a team introduces delays and unnecessary manual work.

### The problem with building locally

Imagine a developer is working on changes in a feature branch when the team needs a new application release. To produce the release manually, someone may need to:

1. **Pause their current work** and safely set aside uncommitted changes (for example, by stashing them).
2. **Switch to the release branch** (the lecture uses `master` as an example).
3. **Pull the latest changes** from the remote Git repository.
4. **Prepare the test environment**, including a test database if required.
5. **Run automated tests** and wait for them to finish; large test suites can take many minutes.
6. **Build the application artifact**, such as a Java JAR.
7. **Build the Docker image**.
8. **Authenticate to the correct artifact registry**, such as a Docker hosted repository in Nexus.
9. **Push the artifact** to the repository.
10. Potentially **deploy the new version** to a target environment.

Requiring a developer to repeat this sequence for each release can interrupt development and slow down the rest of the team. It also makes the outcome depend heavily on the state and configuration of one person's computer.

## 2. What Is Build Automation?

**Build automation** is the process of automatically executing steps needed to validate, package, and publish application changes without requiring someone to run every command by hand.

For example, after a developer pushes code to a designated branch in Git, an automated workflow can:

1. Retrieve the latest committed code.
2. Prepare the required test environment.
3. Run automated tests.
4. Build a JAR or another application artifact.
5. Build a Docker image.
6. Publish the artifact or image to Nexus.
7. Optionally deploy the new version to a development, staging, or production server.
8. Notify the team whether the workflow succeeded or failed.

This work runs on a **separate machine or build agent**, rather than interrupting a developer's local development environment.

## 3. What Is Jenkins?

**Jenkins** is an automation server that helps teams configure and run workflows such as building, testing, publishing, and deploying software.

It provides a user interface for configuring automated jobs and supports integrations with external development tools and services. Jenkins is commonly used for **Continuous Integration (CI)** and **Continuous Delivery/Deployment (CD)**.

### Tasks Jenkins can coordinate

| Task | Example |
| --- | --- |
| Trigger a workflow | Start a job after code is pushed to a Git branch |
| Run tests | Execute `npm test`, `./gradlew test`, or `mvn test` |
| Prepare test dependencies | Start a database needed by integration tests |
| Build artifacts | Package a Java application into a JAR |
| Build container images | Run a Docker image build |
| Publish artifacts | Push an image or artifact to Nexus |
| Deploy applications | Update an application on a target server |
| Send notifications | Report whether tests, builds, or deployments passed or failed |

**Important distinction:** Jenkins coordinates the process; tools such as Gradle, npm, Maven, and Docker perform the actual build, test, and container operations.

## 4. Example Jenkins Workflow

The lecture describes a Java/Gradle application hosted in GitLab. An automated workflow could build a Docker image, push it to Nexus, and deploy it to an AWS EC2 instance.

```mermaid
flowchart TD
    A[Developer pushes committed code to Git] --> B[Jenkins job starts]
    B --> C[Check out source code]
    C --> D[Prepare test environment]
    D --> E[Run automated tests]
    E --> F{Tests pass?}
    F -- No --> G[Fail job and notify team]
    F -- Yes --> H[Build application artifact]
    H --> I[Build Docker image]
    I --> J[Push image to Nexus]
    J --> K[Optionally deploy to target server]
    K --> L[Report result]
```

A deployment stage is **optional**: not every Jenkins job deploys automatically, and production deployments may require additional approvals or controls.

## 5. Why Jenkins Needs Integrations and Plugins

Jenkins sits between source control, build tools, artifact repositories, and deployment infrastructure. It therefore needs to interact with those systems.

The lecture's example technology stack is:

| Technology | Purpose in the workflow |
| --- | --- |
| GitLab | Store application source code and trigger builds |
| Gradle | Test and build the Java application |
| Docker | Package the application into an image |
| Nexus Repository Manager | Store and distribute published artifacts/images |
| AWS EC2 | Host the deployed application |
| Jenkins | Coordinate and automate the workflow |

Jenkins provides many **plugins** to support these integrations. Some tasks can also be performed using command-line tools or APIs, so a separate plugin is not necessarily required for every command.

## 6. What Must Be Prepared Before a Jenkins Workflow Can Run?

Installing Jenkins by itself is not enough. The build environment must have access to the tools, services, and credentials that the workflow needs.

### A. Build and test tools

Depending on the application, the Jenkins execution environment may need:

- **Java / JDK** for Java projects.
- **Gradle** or its project wrapper (`./gradlew`).
- **Maven** for Maven-based Java projects.
- **Node.js and npm** for JavaScript projects.
- **Docker** for building and publishing container images.

These tools must be available to whichever Jenkins **agent** actually executes the job. They do not all have to be installed on the Jenkins controller itself.

### B. Test environment

Tests may require a running database or other supporting services. The workflow can prepare these dependencies before running the tests; for example, it may start a temporary MySQL container.

### C. Repository access

Jenkins needs permission to retrieve application code from Git and, if publishing artifacts, to authenticate with the appropriate repository.

### D. Credentials

Jenkins workflows may need credentials for:

- Git repositories.
- Nexus or another artifact registry.
- Deployment servers or cloud platforms.

Use a Jenkins credential-management mechanism or a suitable secret provider rather than hardcoding passwords in source code or pipeline configuration.

### E. Deployment access

If a job deploys an application, its execution environment must have the necessary network connectivity and authorised access to the target server or platform.

## 7. Why a Dedicated Automation Environment Helps

Using Jenkins moves release work away from an individual developer's computer.

**Benefits discussed in the lecture:**

- **Less interruption:** Developers can continue working while builds and tests run elsewhere.
- **Consistency:** Tests and builds run in a configured environment rather than an arbitrary local setup.
- **Repeatability:** The same defined steps can run for each eligible code change.
- **Faster feedback:** Teams can learn whether committed code passes automated checks.
- **Centralised coordination:** Testing, artifact publication, and optional deployment are organised in one workflow.
- **Reuse:** Installed tools and configured integrations may support multiple projects.

Initial Jenkins and agent configuration still takes work, but it does not have to be repeated from scratch for every build.

## 8. Connection to My Docker and Nexus Project

In my previous [Docker exercise repository](https://github.com/Somto93/docker-exercise), I worked through the steps of packaging and deploying a Java application with Docker, Docker Compose, MySQL, phpMyAdmin, Nexus, and a DigitalOcean Ubuntu server.

The manual workflow looked like this:

```text
Java source code
    ↓
Build and test with Gradle
    ↓
Create JAR artifact
    ↓
Build Docker image
    ↓
Push image to Nexus
    ↓
Pull image on DigitalOcean
    ↓
Start Java application, MySQL, and phpMyAdmin with Docker Compose
```

**What Jenkins would change:** It could automate the build/test/package/publish steps when new code is pushed, and could optionally trigger the remote deployment. That would make the application handoff easier for QA, testing, and operations teams by reducing repetitive manual work.

> **Scope note:** This is the intended Jenkins workflow based on the lecture. The Docker and Nexus project was previously deployed manually; this section does **not** claim that a Jenkins pipeline has already been implemented or verified.

## 9. Key Terms

| Term | Meaning |
| --- | --- |
| **Artifact** | A build output such as a JAR or Docker image |
| **Build automation** | Automatically executing tests, builds, and related release steps |
| **CI (Continuous Integration)** | Frequently integrating code and validating it through automated checks |
| **CD (Continuous Delivery/Deployment)** | Preparing or releasing validated changes through automated workflows |
| **Jenkins controller** | Coordinates Jenkins jobs and configuration |
| **Jenkins agent** | Provides an execution environment for running build steps |
| **Pipeline** | A defined sequence of automated stages such as test, build, and publish |
| **Artifact repository** | A service that stores build outputs, such as Nexus |
| **Plugin** | An extension that adds Jenkins capabilities or integrations |

## 10. Knowledge Check

1. Why is relying on developers' laptops for every release inefficient?
2. What work can Jenkins start automatically after a Git push?
3. Why might a Jenkins test stage need a temporary database?
4. Why does Jenkins need Docker and Gradle available in its execution environment?
5. Why should Nexus credentials be stored securely rather than embedded in pipeline code?
6. What is the difference between **building** an image and **publishing** it?
7. Why is automated deployment an optional stage rather than a requirement for every build?
8. How could Jenkins improve the workflow demonstrated in the Docker exercises?

## 11. Main Takeaway

> **Jenkins helps automate the path from committed source code to tested, packaged, published, and potentially deployed software.** Instead of expecting a developer to manually prepare a release on their laptop, teams configure a repeatable workflow on dedicated automation infrastructure.

---

### References

- [Jenkins documentation](https://www.jenkins.io/doc/)
- [Jenkins Pipeline documentation](https://www.jenkins.io/doc/book/pipeline/)
- [Docker documentation](https://docs.docker.com/)
- [My Docker exercise repository](https://github.com/Somto93/docker-exercise)

*These notes cover only the provided **Introduction to Jenkins** lecture segment. Installation and hands-on pipeline exercises can be documented in separate sections as the course continues.*
