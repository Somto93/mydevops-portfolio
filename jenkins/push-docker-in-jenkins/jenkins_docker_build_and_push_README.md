# Docker in Jenkins: Build and Push Images to Docker Hub and Nexus

A step-by-step guide based on the **Docker in Jenkins** lecture, with safer practices and notes from my DevOps lab.

> **Scope:** This guide uses a Jenkins **Freestyle job** to check out a Maven project, run tests, package a JAR, build a Docker image, and publish it to Docker Hub or a private Nexus Docker registry. The lecture demonstrated successful pushes to both registries; commands in this README are instructions, not proof that each step has run on my own Jenkins installation.

## Project and environment

- Source repository: [Somto93/jenkins-basic-demo](https://github.com/Somto93/jenkins-basic-demo)
- Jenkins: Docker container on an Ubuntu DigitalOcean server
- Build tool: Maven 3.9 (configured in **Manage Jenkins → Tools**)
- Source code: Java Maven application with a `pom.xml` and a Dockerfile
- Registries: Docker Hub (lecture example) and Sonatype Nexus (private registry example)
- Example Nexus endpoint in my lab: `134.199.150.91:8080` — check that this port currently serves the **Docker Registry API**, not the Nexus web UI, before using it.

> **Security warning:** Allowing Jenkins to access `/var/run/docker.sock` gives it powerful control over the host Docker daemon, potentially equivalent to root access. The lecture uses `chmod 666 /var/run/docker.sock`; **do not do this**. Restrict access to trusted Jenkins workloads, preferably on a dedicated, isolated build agent. Never expose an unauthenticated Docker daemon over TCP.

## Workflow

```mermaid
flowchart TD
  A[GitHub: application source] --> B[Jenkins Freestyle job]
  B --> C[Maven: clean package]
  C --> D{Tests passed?}
  D -- No --> E[Stop and investigate]
  D -- Yes --> F[Docker build from Dockerfile]
  F --> G[Authenticate with Jenkins credentials]
  G --> H{Registry}
  H --> I[Docker Hub]
  H --> J[Nexus Docker hosted repository]
```

## Prerequisites

1. An Ubuntu server with Docker Engine installed and running (`sudo docker version`).
2. A working Jenkins Docker container with its data mounted at `/var/jenkins_home`, using a named volume such as `jenkins_home`.
3. Jenkins Git integration and a Maven installation configured in **Manage Jenkins → Tools**.
4. A Git repository with `pom.xml`, source code, tests, and a Dockerfile compatible with the generated JAR.
5. A registry account and appropriate push permissions; use an access token or narrowly scoped service credential where possible.
6. A **JDK compatible with the project's Maven compiler target**. In my earlier Freestyle exercise, the project targeted Java 25 while Jenkins ran Java 21, causing `invalid target release: 25`. Configure a separate JDK 25 for builds if that target is retained.
7. Jenkins **Credentials Binding** plugin for binding username/password credentials to environment variables.

---

## Part 1 — Give the Jenkins container access to Docker

### Step 1: Inspect the existing Jenkins container and named volume

Run these commands **on the Ubuntu host**, not inside Jenkins:

```bash
sudo docker ps -a
sudo docker volume ls
sudo docker volume inspect jenkins_home
sudo docker inspect jenkins --format '{{json .Mounts}}'
```

If your Jenkins container was given an automatic name (for example `nifty_allen`), substitute that name wherever `jenkins` appears. Confirm that `/var/jenkins_home` really maps to `jenkins_home` **before** removing the container.

### Step 2: Prepare a reproducible Jenkins image with Docker CLI

The lecture manually installed Docker **inside the running Jenkins container**. That is fine for a temporary lab, but those installed packages can disappear when the container is recreated. A custom image makes the setup repeatable.

Create a separate directory and a file named `Dockerfile.jenkins`:

```dockerfile
FROM jenkins/jenkins:lts-jdk21

USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends docker.io \
    && rm -rf /var/lib/apt/lists/*
USER jenkins
```

This simple Debian-based lab example installs Docker CLI tooling inside the image. Jenkins still connects to the **host daemon** through the socket; it does not need a second daemon running in the container. For production, prefer a pinned, supported Docker CLI distribution and an isolated build agent rather than building images on the Jenkins controller.

Build it on the Ubuntu host:

```bash
docker build -f Dockerfile.jenkins -t custom-jenkins-docker:1.0 .
```

Use `sudo docker build ...` if your host user does not have access to Docker.

### Step 3: Stop and remove only the old Jenkins container

```bash
sudo docker stop jenkins
sudo docker rm jenkins
```

**Do not delete `jenkins_home`**. This named volume preserves Jenkins jobs, plugins, credentials, workspaces, and build records. A backup of the volume is still strongly recommended.

### Step 4: Recreate Jenkins with the existing data and Docker socket

First check whether the intended Jenkins **host port** is available:

```bash
sudo ss -lntp | grep ':8080' || true
```

If `8080` is already taken by another server application, choose another **host** port, for example `8085:8080`. Existing Java and Nexus containers may have their own port mappings. Do not stop or change them merely to start Jenkins.

Example using host port **8085**:

```bash
sudo docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8085:8080 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --group-add "$(stat -c '%g' /var/run/docker.sock)" \
  custom-jenkins-docker:1.0
```

- `jenkins_home` is the same named volume from the original container.
- `/var/run/docker.sock` connects the Jenkins container to the host Docker Engine.
- `--group-add` supplies the Unix group ID owning the Docker socket, avoiding the lecture's world-writable `chmod 666` shortcut. **It still grants extremely powerful access**; keep the server and Jenkins jobs trusted.
- Agent port `50000` is optional and is omitted here because this introductory Freestyle job does not require inbound Jenkins agents.

Use the server firewall to restrict Jenkins UI access to trusted IP addresses, or access it through an SSH tunnel.

### Step 5: Verify Docker works as the Jenkins user

```bash
sudo docker exec jenkins id
sudo docker exec jenkins docker --version
sudo docker exec jenkins docker info
sudo docker ps
```

`docker info` must successfully contact the server. If it says `permission denied` on the socket, inspect the socket's ownership:

```bash
sudo ls -ln /var/run/docker.sock
sudo docker exec jenkins ls -ln /var/run/docker.sock
```

Do **not** solve this by opening the socket to everyone. Check container group membership or use a properly isolated agent instead.

The lecture demonstrated a test such as `docker pull redis`. Pulling an arbitrary test image is optional; `docker info` is a lighter connectivity check.

---

## Part 2 — Build a Java application image in a Freestyle job

### Step 6: Ensure the repository includes a Dockerfile

For a Maven project producing a Spring Boot JAR, a **sample** Dockerfile is:

```dockerfile
FROM eclipse-temurin:25-jre
WORKDIR /app

RUN groupadd --system appgroup && \
    useradd --system --gid appgroup appuser

COPY --chown=appuser:appgroup target/*.jar app.jar
USER appuser

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

> Adapt this example to the **actual JAR** and Java version of the repository. `COPY target/*.jar` must match **exactly one** usable application JAR. A Maven artifact usually lives in `target/`, whereas the earlier **Gradle** Docker exercise used `build/libs/docker-exercises-project-1.0-SNAPSHOT.jar` instead. Do not confuse those two project layouts.

### Step 7: Configure the Jenkins Freestyle job

Open **Jenkins → your Java Maven Freestyle job → Configure**.

1. Under **Source Code Management**, select **Git** and enter `https://github.com/Somto93/jenkins-basic-demo.git`.
2. Choose credentials if the repository is private; for a public HTTPS repository, credentials may not be necessary.
3. Specify the branch containing the application and Dockerfile (`*/dev` if the intended code is on `dev`, or the actual exercise branch).
4. Under **Build Steps**, select **Invoke top-level Maven targets**.
5. Select the configured Maven installation (for example `maven-3.9`).
6. In **Goals**, enter `clean package`.
7. Ensure Maven runs with a JDK that can compile the project (Java 25 if the compiler target remains 25).
8. Add a subsequent **Execute shell** step:

```bash
set -eu

docker build -t java-maven-app:1.0 .
```

`mvn package` ordinarily executes the tests as part of Maven's lifecycle, so a separate `mvn test` followed by `mvn package` usually runs the tests twice.

### Step 8: Execute and verify

Click **Save → Build Now → build number → Console Output**.

Look for:

- Git checkout of the intended branch.
- Successful test execution and Maven packaging.
- Creation of the JAR in `target/`.
- Successful `docker build` output.

Because Jenkins is using the host Docker socket, the resulting image is stored in the **host Docker Engine**. Verify from the Ubuntu host:

```bash
sudo docker image ls java-maven-app
```

Or, if permissions are configured:

```bash
sudo docker exec jenkins docker image ls java-maven-app
```

---

## Part 3 — Push the image to Docker Hub

### Step 9: Create the Docker Hub repository and credential

1. In Docker Hub, create a repository, for example `<DOCKERHUB_USERNAME>/java-maven-app`.
2. In Jenkins, open **Manage Jenkins → Credentials** and add a credential of kind **Username with password**.
3. Use your Docker Hub username and preferably a scoped Docker Hub access token as the password.
4. Give it a recognizable ID, for example `dockerhub-repo`.

### Step 10: Bind the secret to the Freestyle build

In **Job → Configure → Environment**, enable the option **Use secret text(s) or file(s)** or **Use secret text(s) or file(s) → Add → Username and password (separated)** (wording depends on plugin versions).

Choose the `dockerhub-repo` credential and bind:

- Username variable: `DOCKER_USERNAME`
- Password variable: `DOCKER_PASSWORD`

Never write credentials directly into the job's shell script or repository.

### Step 11: Build, authenticate, and push

Replace the earlier Docker build shell step with:

```bash
set -eu

IMAGE="${DOCKER_USERNAME}/java-maven-app:1.0"

docker build -t "$IMAGE" .
printf '%s' "$DOCKER_PASSWORD" | \
  docker login --username "$DOCKER_USERNAME" --password-stdin
docker push "$IMAGE"
```

Because Docker Hub is the default registry, its server address can be omitted from this login example. `--password-stdin` keeps the password out of command-line arguments and avoids the warning demonstrated in the lecture. Jenkins credential masking should be enabled, but it does not make secrets safe against malicious build scripts.

Click **Build Now**, check **Console Output**, and verify the image tag in Docker Hub. The lecturer repeated the process using a new tag `1.1`.

---

## Part 4 — Push the same image to Nexus Docker registry

### Step 12: Confirm the Nexus Docker hosted registry endpoint

In Nexus Repository Manager, find your **docker (hosted)** repository and identify its configured **Docker HTTP connector port**.

For this lab, the image was previously stored under:

```text
134.199.150.91:8080/java-app:1.0-SNAPSHOT
```

That **does not mean** the Nexus web interface listens on port `8080`. A registry must serve the Docker API at `/v2/`:

```bash
curl -i http://134.199.150.91:8080/v2/
```

A `401 Unauthorized` with the appropriate Docker registry authentication challenge is a typical indication that the registry exists and requires authentication. A `404 Not Found` may mean the request went to the **web UI**, not the registry. Confirm actual endpoint and access before publishing.

### Step 13: Configure the Docker daemon for HTTP Nexus (lab only)

Since Jenkins uses the host Docker daemon, edit this file **on the Ubuntu host, not inside Jenkins**:

```bash
sudo nano /etc/docker/daemon.json
```

Merge this setting into existing JSON (do not overwrite unrelated Docker settings):

```json
{
  "insecure-registries": ["134.199.150.91:8080"]
}
```

Validate the configuration:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

Apply it:

```bash
sudo systemctl restart docker
```

**Caution:** Restarting Docker may stop Jenkins and other containers on the host. This happened in our earlier lab. Verify and restart only what is needed:

```bash
sudo docker ps -a
sudo docker start jenkins   # if stopped
sudo docker info | grep -A 10 'Insecure Registries'
```

**For real deployments use HTTPS with a trusted TLS certificate** rather than insecure HTTP; HTTP transmits credentials and data without transport encryption.

### Step 14: Add Nexus push credentials

In **Manage Jenkins → Credentials**, create a **Username with password** credential for a dedicated Nexus account that has access to the target Docker hosted repository.

Bind it in the Freestyle job to:

- `NEXUS_USERNAME`
- `NEXUS_PASSWORD`

If Docker Hub secrets were bound earlier, either remove the unused binding or choose distinct variable names so they cannot be confused.

### Step 15: Build, authenticate, and push to Nexus

Use this shell build step **after Maven packaging**:

```bash
set -eu

REGISTRY='134.199.150.91:8080'
IMAGE="${REGISTRY}/java-maven-app:1.0"

docker build -t "$IMAGE" .
printf '%s' "$NEXUS_PASSWORD" | \
  docker login "$REGISTRY" --username "$NEXUS_USERNAME" --password-stdin
docker push "$IMAGE"
```

The image reference has three parts:

```text
134.199.150.91:8080 / java-maven-app : 1.0
^ registry address   ^ image name    ^ tag
```

Select **Build Now**; inspect **Console Output** for successful Maven packaging, image build, Docker login, and Docker push. In **Nexus → Browse → Docker hosted**, confirm `java-maven-app` and tag `1.0` appear.

> The image name in this Maven example is `java-maven-app`; it is intentionally distinct from the earlier **Gradle** application image `java-app:1.0-SNAPSHOT`.

---

## Troubleshooting encountered and lessons learned

| Symptom | Likely cause | Resolution / check |
|---|---|---|
| `docker: command not found` in Jenkins | Docker CLI absent inside Jenkins container | Install client in a reproducible custom Jenkins image or build agent |
| `permission denied ... docker.sock` | Jenkins user lacks permission to access host socket | Check socket group and container supplementary groups; **do not `chmod 666`** |
| Jenkins jobs/plugins missing after recreation | Wrong or missing Jenkins home volume | Reattach the original `jenkins_home` volume; restore from backup if required |
| `invalid target release: 25` | Maven using JDK 21 but project targets Java 25 | Configure a JDK 25 build tool/agent or deliberately change a compatible project's target |
| `http: server gave HTTP response to HTTPS client` | Docker assumed TLS but lab Nexus speaks HTTP | Add the **exact registry host and connector port** to host daemon's `insecure-registries` |
| `no basic auth credentials` | Docker has not authenticated to private registry | Use Jenkins credentials and `docker login ... --password-stdin` |
| `404 Not Found` for `/v2/` | Web UI port used instead of Docker registry connector | Verify Nexus docker (hosted) connector port and host port publishing |
| `bind: address already in use` | Two containers publish same host port | Choose different host ports; container ports may still match |
| Jenkins container exited after Docker restart | Host Docker daemon restart disrupted containers | Run `docker ps -a`, then restart Jenkins and other required services |
| Image pushes to wrong registry | Incorrect image tag/registry prefix | Use `REGISTRY/image:tag` consistently for build and push |

## Verification checklist

- [ ] Existing `jenkins_home` data preserved after container recreation.
- [ ] Jenkins can invoke Docker CLI and connect to the intended Docker daemon.
- [ ] Correct branch checked out in the Freestyle job.
- [ ] Maven build uses a JDK compatible with `pom.xml`.
- [ ] Maven tests pass and JAR is built.
- [ ] Docker image is built from the JAR.
- [ ] Jenkins registry credentials are stored in the Credentials store, not in source code.
- [ ] Docker Hub push succeeds and tag is visible in Docker Hub (when testing that destination).
- [ ] Nexus push succeeds and tag is visible in Nexus (when testing that destination).
- [ ] No world-writable Docker socket permissions or passwords embedded directly in shell arguments.

## Key takeaways

1. A Jenkins container needs both a **Docker CLI** and access to a **Docker daemon** to build images.
2. The `jenkins_home` named volume preserves Jenkins configuration; it does **not** preserve manually installed packages inside a discarded Jenkins container.
3. Maven `package` runs the test lifecycle before packaging the JAR.
4. A Docker image tag controls the destination registry for `docker push`.
5. Jenkins credential binding and `docker login --password-stdin` keep passwords out of scripts and command arguments, but credentials must still be protected from untrusted jobs.
6. HTTP Nexus registries require explicit daemon configuration in this lab; TLS should be used in real environments.
7. Docker socket access is highly privileged. Separate build agents and isolation are preferred for production.

## References

- [Jenkins documentation — Installing Jenkins with Docker](https://www.jenkins.io/doc/book/installing/docker/)
- [Jenkins documentation — Using Docker with Pipeline](https://www.jenkins.io/doc/book/pipeline/docker/)
- [Docker documentation — docker login and `--password-stdin`](https://docs.docker.com/reference/cli/docker/login/)
- [Official Jenkins Docker image](https://github.com/jenkinsci/docker)
- [Source code — Somto93/jenkins-basic-demo](https://github.com/Somto93/jenkins-basic-demo)
