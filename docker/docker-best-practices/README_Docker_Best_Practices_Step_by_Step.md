# Docker Best Practices — Step-by-Step Hands-on Guide

> **Lecture:** TechWorld with Nana — Docker Best Practices  
> **Goal:** Take a working Dockerfile and improve its trustworthiness, repeatability, size, build speed, and security.  
> **Lab environment:** Ubuntu in Windows Subsystem for Linux (WSL 2), Docker Engine, a Node.js application, and optionally a private Nexus Docker registry.

## What you'll achieve

By the end, you will know **what to change, how to change it, how to test it, and why it matters** for all eight best practices presented in the lecture:

1. Choose an official/verified base image.
2. Pin a specific image version rather than `latest`.
3. Choose an appropriately small image.
4. Optimise Docker layer caching.
5. Exclude unnecessary files with `.dockerignore`.
6. Use a multi-stage build when build-time tools aren't needed at runtime.
7. Run the application as a non-root user.
8. Scan the resulting image for vulnerabilities.

**How to read this guide:** The eight topics and core reasoning come from the lecture. Concrete file contents, filenames, validation commands, modern npm practices, and troubleshooting details below are **supplementary lab examples**—not a claim that the tutor typed those exact commands.

---

## Before you begin — Locate your Node.js project

Open **your local WSL Ubuntu terminal**, not the remote Nexus droplet:

```bash
pwd
docker --version
docker info --format '{{.OperatingSystem}}'
```

Change to the directory **containing your Node.js project's `package.json` and `server.js`**. For example:

```bash
cd /mnt/c/Users/somto/IdeaProjects/react-nodejs-example
ls -la
find . -maxdepth 3 -name package.json -not -path '*/node_modules/*'
```

If `package.json` is inside a subdirectory, `cd` into that subdirectory before continuing. **Do not assume the example path is the actual app root.**

Check the app's runtime script and listening port:

```bash
cat package.json
ls -l server.js
```

The worked examples below assume that:
- `server.js` is the start file.
- The app listens on port **3000**.
- A `package-lock.json` exists for reproducible installs.
- The app has no native dependencies incompatible with Alpine Linux.

**If these assumptions are wrong**, adapt the start command, port, Node version, and/or base image accordingly. If no lockfile exists, run `npm install` locally to generate one, verify the app, and commit the lockfile before using `npm ci`.

Back up your existing Dockerfile first:

```bash
cp Dockerfile Dockerfile.before-best-practices
```

If no Dockerfile exists, create one with `nano Dockerfile`.

---

## Step 1 — Use an official or verified base image

### What to do

Choose an established Node.js image instead of starting from an operating-system-only image and installing Node and npm yourself.

**Avoid unnecessary manual setup:**

```dockerfile
# Illustrative anti-pattern — more setup and maintenance
FROM ubuntu:24.04
# Additional commands would be needed to install Node and npm.
```

**Use a Node image:**

```dockerfile
FROM node:22-alpine
```

`node:22-alpine` is an **illustrative version**, not a claim that Node 22 is the correct or latest supported release for your project. Choose a supported Node version compatible with your application.

### How to check

1. Open [Docker Hub](https://hub.docker.com/).
2. Search for **node**.
3. Check the image's official status, publisher, tags and documentation.
4. Confirm that its runtime version and operating-system variant suit your dependencies.

From your terminal:

```bash
docker pull node:22-alpine
docker image inspect node:22-alpine --format '{{json .RepoTags}}'
```

**Why:** Trusted upstream images reduce custom installation work. They still need vulnerability checks and regular updates.

---

## Step 2 — Pin the image version instead of using `latest`

### What to do

**Avoid:**

```dockerfile
FROM node:latest
```

**Prefer:**

```dockerfile
FROM node:22-alpine
```

For greater specificity, use a published patch-version tag **if one is available**, or pin by immutable image digest for stricter reproducibility:

```dockerfile
# Example structure ONLY; replace with a real digest from your selected image.
# FROM node:<compatible-tag>@sha256:<real-digest>
```

Find the actual pulled image digest:

```bash
docker image inspect node:22-alpine --format '{{json .RepoDigests}}'
```

Record the selected tag/digest in your project documentation. Review pinned versions regularly so security updates are not missed.

**Why:** `latest` can change without your Dockerfile changing, leading to unexpected differences between builds.

---

## Step 3 — Select a smaller, compatible base image

### What to do

Compare image sizes before choosing:

```bash
docker pull node:22
docker pull node:22-alpine
docker images node
```

The Alpine variant is typically smaller, reducing transfer and storage requirements.

### How to decide

- Choose **Alpine** if your Node dependencies work with its musl libc and available system packages.
- Choose **Debian-based Node images** if you require glibc compatibility or specific native libraries.
- Test that the app runs: a smaller image is **not automatically more secure or compatible**.

**Why:** Fewer unnecessary components can reduce image size and attack surface.

---

## Step 4 — Arrange Dockerfile instructions for caching

### What to do

Avoid copying all source files before dependency installation:

```dockerfile
# Inefficient when only the application source changes
COPY . .
RUN npm install
```

Instead, copy dependency manifests first, install, then copy application code:

```dockerfile
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

**Why:** A change to `server.js` should not trigger a fresh dependency installation unless `package.json` or `package-lock.json` changed.

### How to test caching

After writing your Dockerfile, build once:

```bash
docker build --progress=plain -t my-app:best-practices .
```

Build a second time **without changing source files**:

```bash
docker build --progress=plain -t my-app:best-practices .
```

Look for `CACHED` steps in the second build output. Then modify a source file (or add an innocuous comment), rebuild and observe which steps are rerun.

Inspect the resulting image history:

```bash
docker image history my-app:best-practices
```

> **Important:** Cache reuse depends on each instruction and its inputs; `RUN`, `COPY` and other Dockerfile instructions do not necessarily all create filesystem layers in the same way. The key lesson is that changes to an earlier dependency invalidate downstream cache.

---

## Step 5 — Create a `.dockerignore` file

### What to do

From the **same folder used as your `docker build` context**, create:

```bash
nano .dockerignore
```

Paste:

```dockerignore
node_modules
.git
.env
.env.*
*.log
coverage
.tmp
.cache
Dockerfile.before-best-practices
README.md
```

Save using `Ctrl+O`, `Enter`, then `Ctrl+X`.

### What it does

- Avoids sending locally installed dependencies and Git history to the image builder.
- Keeps local secrets such as `.env` out of the build context.
- Avoids copying documentation, test reports and transient files when unneeded.

**Check before excluding:** If the app genuinely needs a file at build time, don't ignore it. `.dockerignore` is **not** a substitute for managing secrets securely. Never embed real credentials with `ENV`, `ARG`, or `COPY`.

Verify by building:

```bash
docker build --progress=plain -t my-app:best-practices .
```

Review the `load build context` step and inspect the final image if needed.

---

## Step 6 — Use multi-stage builds for build-only dependencies

The tutor demonstrates this idea with **Java, Maven and Tomcat**: Maven/JDK are useful to build the artifact, while the final image needs only the runtime and built output.

### Java example — illustrative, not the tutor's exact Dockerfile

```dockerfile
# Stage 1: Build a Java web application
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
COPY src ./src
RUN mvn -DskipTests package

# Stage 2: Deploy the built WAR to Tomcat
FROM tomcat:10.1-jre21
COPY --from=build /src/target/app.war /usr/local/tomcat/webapps/app.war
```

The example assumes Maven produces `target/app.war`; replace it with your **actual** artifact name. In real deployments, run tests in CI rather than skipping them as this compact demonstration does. Check version compatibility between Java, Tomcat and your application.

### How to build and check

From the Java project's directory:

```bash
docker build -t my-java-app:multi-stage .
docker image history my-java-app:multi-stage
```

Only the final-stage runtime filesystem is shipped in the resulting image; earlier build stages may still exist in the build cache.

### Optional Node.js multi-stage example

For a Node.js project with build tooling, multi-stage builds can separate build-time dependencies and production runtime dependencies. For your simple `server.js` application, multi-stage builds are **optional**; don't add complexity unless they solve a real need.

---

## Step 7 — Run as a non-root user

### What to do

On the official Node image, use the pre-existing `node` user. Ensure runtime files are readable by that user.

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --chown=node:node . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

This **complete Node.js Dockerfile** combines steps 1–5 and 7. It assumes your app only needs production dependencies and does not need to write to `/app`. If it writes files, create and assign a dedicated writable directory instead of running as root.

### Build and test

```bash
docker build -t my-app:best-practices .
docker run --rm --entrypoint id my-app:best-practices
```

You should see a **nonzero** user ID (typically the `node` user), not `uid=0(root)`.

Start the app on a free host port:

```bash
docker run --rm --name my-app-check -p 3001:3000 my-app:best-practices
```

In a second terminal:

```bash
curl -i http://localhost:3001/
```

`3001:3000` maps **host port 3001** to **container port 3000** to avoid clashing with a local app on port 3000. Stop with `Ctrl+C` in the first terminal.

**Why:** Non-root execution reduces the impact of a compromised process. It does **not** guarantee complete isolation from the host.

---

## Step 8 — Scan the image for vulnerabilities with Docker Scout

### Check that Scout is available

```bash
docker scout version
```

If Docker says `scout` is not a recognised subcommand, install the **Docker Scout CLI plugin** using the method supported by your Docker Engine installation; don't confuse it with Docker Compose. See [Docker Scout docs](https://docs.docker.com/scout/).

### Scan your image

```bash
docker scout cves my-app:best-practices
```

If prompted to authenticate for your particular setup, follow the tool's instructions and use `docker login` for Docker Hub only when necessary.

### Review and fix findings

1. Check vulnerability severity and which package introduced it.
2. Look for a patched version or safer compatible base image.
3. Update the dependency/base image deliberately.
4. Rebuild the image.
5. Scan again and compare results.

**Why:** Vulnerability databases change, so scan regularly and during CI/CD—not only once when the Dockerfile is first written. Scans are one input to security decisions, not a guarantee that an image is safe.

---

## Complete hands-on workflow for your Node.js application

### A. Create the final Dockerfile

In the folder containing `package.json`, `package-lock.json` and `server.js`:

```bash
nano Dockerfile
```

Paste:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --chown=node:node . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Create the `.dockerignore` from **Step 5**.

### B. Build and verify

```bash
docker build --progress=plain -t my-app:best-practices .
docker images my-app
docker image history my-app:best-practices
docker run --rm --entrypoint id my-app:best-practices
```

### C. Run and test

```bash
docker run --rm -p 3001:3000 my-app:best-practices
```

Open `http://localhost:3001` or use `curl` from a second terminal. **If your application requires MongoDB**, start the MongoDB service and connect using the correct container network/service name; the simple standalone run above won't supply a MongoDB service automatically.

### D. Optionally scan

```bash
docker scout cves my-app:best-practices
```

### E. Optionally publish to your Nexus training registry

Only after local tests succeed and after your Nexus HTTP registry is configured appropriately on the **local Docker daemon**:

```bash
docker tag my-app:best-practices 134.199.150.91:8083/my-app:1.1
docker login 134.199.150.91:8083
docker push 134.199.150.91:8083/my-app:1.1
```

**Important security note:** Your lab registry uses HTTP on a public IP. HTTP does not provide TLS confidentiality for credentials and image traffic. Restrict access and use **disposable lab credentials only**; use HTTPS and proper credentials for production.

---

## Troubleshooting cheatsheet

| Symptom | Likely reason | What to do |
|---|---|---|
| `npm ci` fails because no lockfile exists | Missing `package-lock.json` | Run `npm install`, verify, commit lockfile, rebuild |
| `COPY package*.json` cannot find files | Wrong build context/project directory | `pwd`, `ls -la`, then run `docker build` from the app root |
| `Cannot find module` | Dependencies missing or not production dependencies | Check `package.json`; don't omit required packages as dev-only dependencies |
| `server.js` not found | Incorrect app entrypoint/path | Check actual script and modify `CMD` |
| Build steps rerun every time | Cache invalidation from changing files | Copy manifests before source; inspect `--progress=plain` output |
| `Permission denied` inside container | Non-root user cannot write to directory | Grant access to a dedicated writable location; don't switch back to root by default |
| Port 3000 already in use | Host port collision | Use `-p 3001:3000` or stop conflicting process |
| Node app cannot reach MongoDB | Using `localhost` inside a container | Connect via shared Docker network and MongoDB Compose service name |
| `docker scout` unknown | Scout CLI plugin not installed | Check Scout installation documentation |
| Nexus login shows HTTP response to HTTPS client | Registry using HTTP but daemon expects HTTPS | Configure the specific insecure registry endpoint **only for the lab**, restart Docker, confirm via `docker info` |

### Useful diagnostics

```bash
docker ps -a
docker logs <container-name-or-id>
docker image history my-app:best-practices
docker image inspect my-app:best-practices
docker info | grep -A 10 'Insecure Registries'
```

---

## Self-check exercise

- [ ] I can explain why `FROM node:latest` is unpredictable.
- [ ] I selected a trusted, supported Node base image.
- [ ] I compared regular and Alpine image sizes.
- [ ] I copied dependency manifests before application source.
- [ ] I created `.dockerignore` to exclude unwanted files and secrets.
- [ ] I understand when to use a multi-stage build.
- [ ] I confirmed my application doesn't run as root.
- [ ] I built and ran the image successfully.
- [ ] I scanned the image, or documented why Scout isn't available yet.
- [ ] I can explain which tasks belong to local Docker Engine vs Nexus registry.

## Further reading

- [Docker — Building best practices](https://docs.docker.com/build/building/best-practices/)
- [Docker — Optimise build cache](https://docs.docker.com/build/cache/optimize/)
- [Docker — Build context and .dockerignore](https://docs.docker.com/build/concepts/context/)
- [Docker — Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker Scout](https://docs.docker.com/scout/)

> **Key takeaway:** The objective isn't just to produce an image that works. It's to produce one that is repeatable, appropriately small, quick to rebuild, able to run with limited privileges, and routinely checked for known vulnerabilities.
