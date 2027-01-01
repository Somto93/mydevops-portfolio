# Jenkins Docker Image Build & Registry Publishing — Troubleshooting Guide

**Project:** Java Maven Application — Jenkins Freestyle Job  
**Source code:** [Somto93/jenkins-basic-demo](https://github.com/Somto93/jenkins-basic-demo)  
**Environment:** Ubuntu on DigitalOcean; Jenkins in a Docker container; host Docker Engine; Docker Hub and Sonatype Nexus  
**Outcome:** Image publishing ultimately worked (confirmed by the project owner).

> **Scope and evidence:** This document records the issues and troubleshooting discussed during the exercise. Some steps were proposed and the final successful run was confirmed, but the complete final build log, final Nexus connector port, and exact final JDK selection were not captured here. Examples must be adjusted to match the live environment.

## Goal

Automate the workflow that a developer or QA/operations engineer would otherwise perform manually:

```text
GitHub source code
      ↓
Jenkins Freestyle job
      ↓
Maven tests and JAR packaging
      ↓
Docker image build
      ↓
Registry authentication
      ↓
Push versioned image to Docker Hub or Nexus
```

The Java application's repository contains a Dockerfile similar to:

```dockerfile
FROM amazoncorretto:25-alpine-jdk
EXPOSE 8080
COPY ./target/java-maven-app-*.jar /usr/app/
WORKDIR /usr/app
ENTRYPOINT ["java", "-jar", "java-maven-app-1.0-SNAPSHOT.jar"]
```

**Important distinction:** This is the **Java application Dockerfile**, which packages the JAR. The **custom Jenkins Dockerfile** is a separate file that provides Jenkins with the Docker CLI.

---

## 1. `docker: executable file not found in $PATH` inside Jenkins

### Symptom

```text
OCI runtime exec failed: exec failed: unable to start container process:
exec: "docker": executable file not found in $PATH
```

The host could run Docker, but this command failed:

```bash
sudo docker exec jenkins docker --version
```

### Diagnosis

Docker installed on the Ubuntu **host** does not automatically supply a Docker executable inside the **Jenkins container**. We initially built a custom Jenkins image with:

```dockerfile
FROM jenkins/jenkins:lts
USER root
RUN apt-get update && \
    apt-get install -y --no-install-recommends docker.io && \
    rm -rf /var/lib/apt/lists/*
USER jenkins
```

The image built successfully, but the command was still unavailable. We inspected its history:

```bash
sudo docker history --no-trunc custom-jenkins-docker:1.0
```

This showed the `apt-get install docker.io` layer had run. We then investigated the package and executable:

```bash
sudo docker run --rm --entrypoint /bin/sh \
  custom-jenkins-docker:1.0 \
  -c 'dpkg-query -W docker.io; ls -l /usr/bin/docker; echo "$PATH"'
```

Observed output:

```text
docker.io  26.1.5+dfsg1-9+deb13u1+b1
ls: cannot access '/usr/bin/docker': No such file or directory
/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

The base image used Debian 13 (Trixie), where the **`docker-cli`** package supplies the CLI separately.

### Fix

Use a custom Jenkins Dockerfile that installs the Docker client:

```dockerfile
FROM jenkins/jenkins:lts

USER root
RUN apt-get update && \
    apt-get install -y --no-install-recommends docker-cli && \
    rm -rf /var/lib/apt/lists/*
USER jenkins
```

Build it explicitly from the intended Dockerfile:

```bash
cd /home/nexus/Dockerfile.jenkins
sudo docker build --no-cache -f Dockerfile \
  -t custom-jenkins-docker:1.1 .
```

**Test before replacing the running Jenkins instance:**

```bash
sudo docker run --rm --entrypoint /bin/sh \
  custom-jenkins-docker:1.1 \
  -c 'command -v docker && docker --version'
```

Expected: path to the executable followed by a Docker version. We also learned that `which` may be absent from minimal images; use the POSIX shell builtin `command -v` to test command availability.

**Lesson:** A successful Docker image build proves the instructions completed, not that the required binary is available at the expected location.

---

## 2. Docker CLI and Docker daemon access are separate

### Diagnosis

Jenkins needed the Docker client **and** permission to contact the host's Docker daemon. We checked:

```bash
sudo docker exec jenkins id
sudo ls -ln /var/run/docker.sock
sudo docker exec jenkins ls -ln /var/run/docker.sock
```

Observed:

```text
uid=1000(jenkins) gid=1000(jenkins) groups=1000(jenkins),112
srw-rw---- 1 0 112 /var/run/docker.sock
```

This showed the Jenkins process was in group `112`, which matched the group owning the mounted socket.

### Container configuration used for the lab

First, check the volume and the container's existing mounts:

```bash
sudo docker volume inspect jenkins_home
sudo docker inspect jenkins --format '{{json .Mounts}}'
```

After verifying that Jenkins data was saved to the `jenkins_home` volume and that the replacement image passed the CLI test, the container can be recreated:

```bash
sudo docker stop jenkins
sudo docker rm jenkins

sudo docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --group-add 112 \
  custom-jenkins-docker:1.1
```

`112` was the **observed** socket group ID on this host; check yours before using it. In this example the host port `8080` must be free. If it is already occupied, use a different published host port, e.g. `-p 8085:8080`, and update firewall rules accordingly.

Verify:

```bash
sudo docker exec jenkins docker version
sudo docker exec jenkins docker ps
```

> **Security warning:** Membership in the Docker socket's group gives highly privileged control of the host, even though Jenkins is not running as root. Do **not** make the socket world-writable with `chmod 666`. For production, prefer an isolated, trusted build agent and tightly controlled access to a build daemon.

---

## 3. Maven compilation failed: `invalid target release: 25`

### Error

```text
Fatal error compiling: error: invalid target release: 25
```

### Diagnosis

The Maven project targeted **Java 25**, but the Jenkins runtime was **Java 21**:

```bash
sudo docker exec jenkins java -version
```

Observed:

```text
openjdk version "21.0.13.1"
```

Maven requires a JDK with a compiler capable of producing Java 25 bytecode. The Java version that launches Jenkins does not have to be the same as the build JDK.

### Remediation path

1. In Jenkins, open **Manage Jenkins → Tools → JDK installations**.
2. Configure an available JDK 25 installation or a suitable automatic JDK installer.
3. Make that JDK available to the job and confirm Maven runs with Java 25; in some Jenkins versions, the Freestyle JDK selection is hidden unless more than one global JDK is defined.
4. Use **Invoke top-level Maven targets** with `clean package`.
5. Inspect **Console Output** and confirm the build JDK with `mvn --version` (or the configured Maven tool's `--version` goal).

**Evidence note:** The final exact JDK configuration was not supplied, so this is a documented resolution approach rather than a claim about a specific installed JDK.

---

## 4. Docker image tag was invalid

### Error

```text
invalid argument "****/java-maven-app:1.0" for "-t, --tag" flag:
invalid reference format
```

The `****` represented Jenkins-masked output. It does **not** prove that Docker received literal asterisks; the real value may have contained invalid characters, such as uppercase letters or spaces.

### Fix: isolate the image build first

In **Jenkins → java-maven-jobs → Configure → Build Steps → Execute shell**:

```sh
#!/bin/sh
set -eu

docker build -t java-maven-app:1.0 .
```

Once this succeeds, use a **known-valid, explicit** image destination:

```sh
IMAGE="somto93/docker-repo:1.0"        # Docker Hub example
# or
IMAGE="134.199.150.91:8080/java-maven-app:1.0"   # Nexus example ONLY if 8080 is its active registry connector

docker build -t "$IMAGE" .
```

Keep credential variables separate from the registry/repository name.

---

## 5. Freestyle shell step failed: unterminated quoted string

### Error

```text
/tmp/jenkins...sh: 9: Syntax error: Unterminated quoted string
Build step 'Execute shell' marked build as failure
```

### Cause and fix

One of the `'` or `"` characters in the **Execute shell** script was not closed. Jenkins uses `/bin/sh` by default for this step.

Start with a short, valid script:

```sh
#!/bin/sh
set -eu

IMAGE="java-maven-app:1.0"
echo "Building $IMAGE"
docker build -t "$IMAGE" .
```

Reintroduce registry authentication and pushing only after the simple build works. `set -e` makes the step stop on errors; `set -u` fails on missing environment variables.

---

## 6. Docker Hub credentials binding was misconfigured

### Symptom

Jenkins had two **Username and password (conjoined)** bindings, while the script expected distinct `$DOCKER_USERNAME` and `$DOCKER_PASSWORD` values.

### Fix in Jenkins

Open **java-maven-jobs → Configure → Environment → Use secret text(s) or file(s)**.

1. Remove duplicate, unnecessary **conjoined** bindings.
2. Choose **Username and password (separated)**.
3. Set **Username Variable** to `DOCKER_USERNAME`.
4. Set **Password Variable** to `DOCKER_PASSWORD`.
5. Select the Docker Hub credential; ideally use a limited-scope access token.

Example Execute shell step (after the Maven package step):

```sh
#!/bin/sh
set -eu

IMAGE="somto93/docker-repo:1.0"
docker build -t "$IMAGE" .
printf '%s' "$DOCKER_PASSWORD" | \
  docker login --username "$DOCKER_USERNAME" --password-stdin
docker push "$IMAGE"
```

Ensure `somto93/docker-repo` is **your actual Docker Hub namespace/repository**. The username and password are supplied through Jenkins credentials—not embedded in the script.

**Why `--password-stdin`?** It avoids placing the password in the Docker command's arguments. Do not enable secret-exposing debug commands in build scripts.

---

## 7. Nexus registry authentication returned `404 Not Found`

### Error

```text
docker login 134.199.150.91:8081 --username somto --password-stdin
login attempt to http://134.199.150.91:8081/v2/ failed with status: 404 Not Found
```

### Root cause

`http://134.199.150.91:8081/#preview/browse` was the **Nexus Repository Manager web UI**, not necessarily the **Docker Registry API** endpoint. Docker requires `/v2/` to be served by the Docker hosted repository connector.

### Fix

1. Open Nexus → **Administration → Repositories**.
2. Open the **docker (hosted)** repository.
3. Locate its **HTTP connector** and record the actual host/port.
4. Use that exact endpoint for **both** `docker login` and image tagging/pushing.

Test the endpoint:

```bash
curl -i http://REGISTRY_HOST:PORT/v2/
```

A response such as `401 Unauthorized` **with a Docker authentication challenge** commonly indicates the Registry API is reachable. A `404` typically indicates the wrong endpoint.

**Do not assume the Nexus web UI port (8081) is the Docker registry port.**

---

## 8. Docker attempted HTTPS against an HTTP Nexus registry

### Error encountered in the wider deployment exercise

```text
http: server gave HTTP response to HTTPS client
```

We also checked the Docker daemon and observed only:

```text
Insecure Registries:
  134.199.150.91:8081
  ::1/128
  127.0.0.0/8
```

### Root cause

The Nexus Docker connector was configured for **HTTP**, while Docker defaults to **HTTPS** for registry traffic. The daemon configuration also initially referenced the wrong port.

### Fix on the Ubuntu **host**

Edit `/etc/docker/daemon.json` and include the **confirmed connector endpoint**. For example, **only if** Nexus's Docker HTTP connector is on port `8080`:

```json
{
  "insecure-registries": [
    "134.199.150.91:8080"
  ]
}
```

If the file already has other settings, **merge** this list without overwriting those settings.

Validate and apply:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
sudo systemctl restart docker
sudo docker info | grep -A 10 'Insecure Registries'
```

**Caution:** Restarting Docker can interrupt Jenkins and other containers on the same host; schedule this carefully and check `docker ps -a` afterwards.

**Security:** HTTP registries are suitable only for controlled labs using disposable credentials. Use HTTPS/TLS for long-lived or public deployments.

---

## 9. Native Nexus versus Nexus in a Docker container

We had both previously worked with a Nexus container and installed a native Nexus instance under Ubuntu. The desired arrangement was **Nexus installed directly on the server**, with Jenkins in Docker.

Check which installation is running and which ports are bound:

```bash
sudo systemctl status nexus --no-pager
sudo docker ps --filter name=nexus
sudo ss -lntp | grep -E ':8080|:8081|:8082|:8083'
```

Jenkins can push images to either deployment model, as long as it reaches the **Docker hosted repository connector** and has permission to push. Do not stop or delete a Nexus instance until you have verified which one holds your artifacts and whether persistent data needs to be migrated.

---

## 10. Docker daemon restart stopped running containers

Earlier, `systemctl restart docker` caused some containers to stop. After configuration changes:

```bash
sudo docker ps -a
```

If needed, restart Jenkins:

```bash
sudo docker start jenkins
```

For the previously configured Java/MySQL/phpMyAdmin Compose stack:

```bash
sudo docker compose \
  --env-file /home/nexus/.env \
  -f /home/nexus/docker-compose.yaml \
  up -d
```

Restart policies (`--restart unless-stopped` or Compose `restart: unless-stopped`) improve recovery, but should not be assumed to prevent all interruptions.

---

## 11. Legacy Docker builder warning (separate from the failures)

```text
DEPRECATED: The legacy builder is deprecated ... Install the buildx component ...
```

This warning indicated the Jenkins image lacked a modern Buildx/BuildKit setup. **It was not the cause** of the invalid image tag or shell quotation failures.

For long-term Jenkins images, install and test a compatible Docker Buildx plugin, then confirm:

```bash
sudo docker exec jenkins docker buildx version
```

Do not mark this warning as resolved unless Buildx was actually installed and verified.

---

## Final working patterns (adapt to confirmed registry)

### Jenkins Freestyle job configuration

**Source Code Management:** Git → `https://github.com/Somto93/jenkins-basic-demo.git` → select the branch containing `pom.xml` and `Dockerfile`.

**Build Step 1:** **Invoke top-level Maven targets**, select the correct Maven and JDK, goals:

```text
clean package
```

**Build Step 2:** **Execute shell**. Choose one registry destination below.

### Option A — Push to Docker Hub

Under **Environment → Credentials Binding**, bind `DOCKER_USERNAME` and `DOCKER_PASSWORD` using **Username and password (separated)**.

```sh
#!/bin/sh
set -eu

IMAGE="somto93/docker-repo:1.0"
docker build -t "$IMAGE" .
printf '%s' "$DOCKER_PASSWORD" | \
  docker login --username "$DOCKER_USERNAME" --password-stdin
docker push "$IMAGE"
```

### Option B — Push to Nexus Docker hosted repository

Bind `NEXUS_USERNAME` and `NEXUS_PASSWORD` separately. Use the actual connector port verified in Nexus:

```sh
#!/bin/sh
set -eu

REGISTRY="134.199.150.91:8080"  # Example: confirm connector port first
IMAGE="$REGISTRY/java-maven-app:1.0"

docker build -t "$IMAGE" .
printf '%s' "$NEXUS_PASSWORD" | \
  docker login "$REGISTRY" \
    --username "$NEXUS_USERNAME" \
    --password-stdin
docker push "$IMAGE"
```

### Confirm the result

- Jenkins **Build History → Console Output** ends with `Finished: SUCCESS`.
- Maven reports tests/package success and produces the JAR in `target/`.
- `docker build` finishes successfully.
- `docker login` succeeds using Jenkins-managed credentials.
- `docker push` completes and the version tag appears in Docker Hub or **Nexus → Browse → docker (hosted)**.

> **Project outcome:** The image-publishing workflow eventually succeeded, as confirmed by the project owner. The precise final Nexus connector port and complete final logs were not supplied, so they are intentionally not invented here.

---

## Key takeaways

1. **Docker CLI is not Docker Engine:** Jenkins needs an executable and a way to reach a daemon.
2. **Inspect package contents:** A successful image build alone does not establish that the expected binary exists.
3. **Match the build JDK to the Java project:** Maven can be installed correctly and still fail on an unsupported Java release.
4. **Keep secrets separate from image names:** Credentials authenticate; tags identify the image destination.
5. **Use the Docker registry connector, not the Nexus UI URL:** `/v2/` belongs to the registry API.
6. **Avoid exposing credentials:** Bind them through Jenkins and use `--password-stdin`.
7. **Protect the host:** Docker socket access is highly privileged; isolate builds in production.
8. **Persist Jenkins state:** Reuse the `jenkins_home` named volume when recreating the container, and back it up separately.

This troubleshooting exercise demonstrates how Jenkins, Maven, Java, Docker, credentials, Linux permissions, and container registries fit together into a reproducible software artifact delivery workflow.
