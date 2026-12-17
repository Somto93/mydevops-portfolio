# Cloud Basics — DigitalOcean Deployment Exercises

> **Practical repository:** `cloud-basics-exercises`  
> **Module:** 05 — Cloud & IaaS Basics (TechWorld with Nana)  
> **Status:** Work in progress. This log distinguishes observed work from steps still to verify.

## Project objective

Deploy a packaged Node.js application from a local development machine to an Ubuntu Droplet, install its runtime dependencies and start it. The module also introduces deploying a Java JAR and configuring SSH, firewalls and Linux users.

## Environment

| Component | Value |
|---|---|
| Workstation | Windows with WSL Ubuntu |
| Server | DigitalOcean Ubuntu Droplet |
| SSH account used | `somto` |
| Node.js application | `bootcamp-node-project@1.0.0` |
| Package artifact | `bootcamp-node-project-1.0.0.tgz` |
| Runtime observed | Node.js `v20.20.2`, npm `10.8.2` |
| Application start script | `node server.js` |
| Java exercise (separate project) | Gradle / Spring Boot JAR |

Do **not** put actual credentials, tokens or private keys in this README. Replace the sample placeholder IP in commands with your current Droplet public IP.

## Architecture

```text
Local workstation                        DigitalOcean Droplet
cloud-basics-exercises/app              ~/downloads/package
        |                                       ^
        | npm pack                              |
        v                                       |
bootcamp-node-project-1.0.0.tgz --- scp -------+
                                                |
                                 install dependencies → npm start
```

## Exercise 1 — Provision a cloud server and access it

The lecture demonstration covers Droplet creation, public-key SSH and firewall access.

```bash
# Connect after setting up an SSH key and firewall rule
ssh somto@<DROPLET_PUBLIC_IP>

# On the server
whoami
pwd
sudo apt update
```

**Observed:** You successfully accessed an Ubuntu Droplet as `somto` and ran commands on it. **Still to document:** Droplet configuration and evidence of your actual cloud firewall rule (especially SSH port 22).

## Exercise 2 — Build / package the Node.js application

Run in the local app folder:

```bash
cd /mnt/c/Users/somto/cloud-basics-exercises/app
npm install
npm test
npm pack
ls -lh *.tgz
```

**Observed:** You generated a `bootcamp-node-project-1.0.0.tgz` package and attempted to upload it.

### Packaging hygiene

- Keep application code, `package.json` and tests in Git.
- Typically commit `package-lock.json` to your source repository for reproducibility.
- Exclude `.idea/`, `.env`, `node_modules/`, and non-runtime test files from published artifacts if appropriate.
- `.gitignore` controls Git tracking; `.npmignore` controls files included in `npm pack`.

## Exercise 3 — Transfer the artifact using SCP

**First attempt (failed):**

```bash
scp bootcamp-node-project-1.0.0.tgz somto@<DROPLET_PUBLIC_IP>:/downloads
# scp: dest open "/downloads": Permission denied
```

**Cause:** `/downloads` is a root-level path and was not writable by the user.

**Correct approach:**

```bash
# From the local machine
ssh somto@<DROPLET_PUBLIC_IP> 'mkdir -p ~/downloads'
scp bootcamp-node-project-1.0.0.tgz somto@<DROPLET_PUBLIC_IP>:~/downloads/

# On the Droplet
ls -lh ~/downloads/
```

**Observed:** Later terminal outputs show your extracted application in `~/downloads/package`, so the archive reached the server and was unpacked. The specific successful transfer command was not captured.

## Exercise 4 — Extract and inspect the deployment package

```bash
# On the Droplet
cd ~/downloads
mkdir -p app
# Fresh extraction example (creates ~/downloads/app/package)
tar -xzf bootcamp-node-project-1.0.0.tgz -C app
cd app/package
ls -la
cat package.json
```

Your earlier extraction used `~/downloads/package`; the commands above illustrate a fresh extraction into a separate directory to avoid overwriting it.

**Observed package metadata:**

```json
{
  "name": "bootcamp-node-project",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {"test": "jest", "start": "node server.js"},
  "dependencies": {"express": "latest", "jest": "latest"}
}
```

**Improvement recommended:** Put Jest in `devDependencies`; use tested, reproducible package versions rather than floating `latest` tags. Generate a lockfile in the original source project. This does not by itself prove the cause of the earlier npm errors.

## Exercise 5 — Install dependencies and run the application

**Commands attempted on the server:**

```bash
npm start
npm install
npm ci --omit=dev
npm install --omit=dev
```

**Observed errors:**

```text
Error: Cannot find module 'ms'
npm error Invalid Version:
Error: Cannot find module 'express'
```

The npm debug log showed the error during Arborist dependency-tree deduplication:

```text
@jest/types@30.5.1 → @types/yargs@17.0.35
TypeError: Invalid Version:
  at Node.canDedupe(...)
  at PlaceDep.pruneDedupable(...)
```

The log **does not identify the exact package with the invalid version**. It does show dependency installation was incomplete, which explains later missing-module errors.

### Recommended recovery workflow

1. Correct `package.json` **in the source repository**, with `express` as a runtime dependency and `jest` under `devDependencies`.
2. Install dependencies and generate a valid lockfile on your development machine; test there.
3. Build a new artifact (`npm pack`).
4. Upload and extract into a clean directory on the Droplet.
5. Install runtime dependencies with a reproducible process; verify that `npm start` works.

Example diagnostics:

```bash
cat package.json
node -v
npm -v
npm ls express
ls -l package-lock.json
npm start
```

**Current verified outcome:** The `npm start` invocation did not start successfully in the last shared terminal output. Mark the deployment as complete only after it runs and you receive a successful HTTP response.

## Exercise 6 — Verify the service

Once dependencies install and the app starts:

```bash
# On the server, use the actual configured port
ss -ltnp
curl -i http://localhost:<APP_PORT>/
```

If it must be publicly reachable, configure the DigitalOcean firewall for that **specific** port, then test from a trusted client. Avoid unnecessarily exposing development servers.

## Exercise 7 — Linux user and security checklist

- [x] Connected to the server with a non-root `somto` account (observed in terminal output).
- [ ] Verified the DigitalOcean inbound SSH firewall restricts source IP.
- [ ] Verified SSH public-key-only access works for the account.
- [ ] Verified least-privilege permissions for the app process.
- [ ] Verified required application port is open and HTTP responds.
- [ ] Documented installed supported runtime version.

## Exercise status summary

| Activity | Status | Evidence |
|---|---|---|
| Access Ubuntu Droplet | Observed | SSH user and remote shell prompts |
| Package Node.js app | Observed | `.tgz` artifact and deployment attempts |
| Transfer and extract package | Observed indirectly | `~/downloads/package` and `server.js` run |
| Run Java JAR on Droplet | Not verified from shared logs | Lecture checklist only |
| Install Node.js runtime | Verified | Node `v20.20.2`, npm `10.8.2` |
| Resolve npm dependency install | Not yet verified | `Invalid Version` errors |
| Run Node.js application | Not yet verified | Missing `express` error |
| Confirm browser access | Not yet verified | Requires successful app start and port configuration |

## Relevant Git and deployment commands

```bash
# Inside the repository on your workstation
git status
git add .
git commit -m "Document Cloud and IaaS deployment exercises"
git push -u origin HEAD
```

# Cloud & IaaS Basics — Exercises

This directory documents my hands-on cloud infrastructure exercises using DigitalOcean, Linux, SSH, SCP, and Node.js deployment.

## Source Code

The complete application source code and practical exercises are available in my separate GitHub repository:

[Cloud Basics Exercises](https://github.com/Somto93/cloud-basic-exercise)

## Technologies Used

- DigitalOcean
- Ubuntu Linux
- SSH and SCP
- Node.js and npm
- Git and GitHub

Generated deployment archives can be distributed via a release or artifact repository; the normal Git repository is for source code and configuration.

## References

- TechWorld with Nana — *05 - Cloud Basics & IaaS Handout* (provided).
- TechWorld with Nana — *05 - Cloud & IaaS Basics Checklist* (provided).
- Source project used in your practical deployment: `cloud-basics-exercises/app`.
