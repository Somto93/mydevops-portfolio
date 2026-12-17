# Module 05 — Cloud & Infrastructure as a Service (IaaS)

> **DevOps Bootcamp | TechWorld with Nana**  
> **Learning environment:** DigitalOcean, Ubuntu Linux, SSH, Gradle, Java, Node.js  
> **Documentation type:** Learning notes (concepts and demonstrations, not a claim that every lab was completed)

## Overview

Cloud computing delivers computing services—including servers, storage, databases and networking—over the internet. **Infrastructure as a Service (IaaS)** provides virtual compute, storage and networking resources on demand. Instead of buying and maintaining physical servers, teams provision rented infrastructure and manage the operating systems, deployed applications and their configurations.

The module uses **DigitalOcean Droplets** (Linux virtual machines) as practice servers. The handout contrasts DigitalOcean's beginner-friendly experience with larger cloud providers such as AWS, Azure and Google Cloud. It also introduces running development tools (for example Nexus and Jenkins) on remote machines rather than only on a laptop.

## Learning objectives

- Explain cloud computing and the IaaS model.
- Provision a Linux server on DigitalOcean.
- Set up SSH key-based access and restrict inbound SSH traffic.
- Install the runtime needed by an application.
- Build, transfer and run a packaged Java application on a remote server.
- Create a non-root Linux user and apply least-privilege access.
- Understand the foundations of future artifact repositories and automation.

## 1. Cloud service models

| Model | What the provider supplies | What you normally manage | Examples / explanation |
|---|---|---|---|
| IaaS | Virtual machines, storage, networking | OS, application, configuration and most guest security | DigitalOcean Droplets, cloud VMs |
| PaaS | Managed application platform and runtime | Application and its configuration | Deploying code without managing the underlying VM |
| SaaS | Hosted end-user application | User settings and data as applicable | Cloud-based software |
| Serverless | Managed execution environment | Function/application code and configuration | Event-driven workloads |

**Important:** Responsibilities vary by product and service. Even when a provider manages the physical infrastructure, you still need to secure access, update software and configure your application.

## 2. Key terms

- **Droplet:** DigitalOcean's Linux-based virtual machine.
- **Public IP:** Network address used to reach a VM from the internet.
- **SSH (Secure Shell):** Protocol to access a remote machine securely, normally on TCP port **22**.
- **SSH key pair:** A private key retained by the user and a public key authorized on the server.
- **Cloud firewall:** Rules that filter network traffic to/from cloud resources.
- **Inbound rule:** Controls traffic coming *into* the server.
- **Outbound rule:** Controls traffic leaving the server.
- **Artifact:** Built output, such as a Java `.jar` or Node.js `.tgz` archive.
- **`scp`:** Securely copies files over SSH.
- **Runtime:** Software needed to execute an application, such as Java or Node.js.

## 3. Cloud deployment architecture

```text
Developer workstation (WSL / IDE)
  ├── Build / package application
  └── SSH / SCP over network
             |
             v
DigitalOcean firewall
  ├── TCP 22   SSH from YOUR trusted IP
  └── App port only if external access is required
             |
             v
Ubuntu Droplet (VM)
  ├── Non-root application user
  ├── Java / Node.js runtime
  └── Application process
             |
             v
      HTTP response to client
```

**Ports must match the application's actual configuration.** The lecture's Java demo uses **7071** for browser access; your local Spring Boot project previously ran on **8080**. Do not assume these are interchangeable.

## 4. Create an Ubuntu Droplet on DigitalOcean

1. Create/sign in to a DigitalOcean account and create a project if needed.
2. Register a **public SSH key** in the DigitalOcean control panel. Never upload your private key.
3. Create a Droplet with an Ubuntu image, choosing a region and VM size appropriate to the workload.
4. Attach a cloud firewall. Restrict SSH TCP **22** to your current trusted public IP if possible.
5. Note the Droplet's public IP; keep costs and disk/RAM limits in mind.
6. Connect over SSH and update the system.

Example commands on your **local workstation**:

```bash
# Check whether an SSH public key already exists
ls -l ~/.ssh/id_ed25519.pub

# Create one only if needed
ssh-keygen -t ed25519 -C "devops-lab"

# Show the PUBLIC key to register with DigitalOcean
cat ~/.ssh/id_ed25519.pub

# Connect to a server after authorizing the key
ssh somto@<DROPLET_PUBLIC_IP>
```

On Ubuntu **after connecting**:

```bash
sudo apt update
sudo apt upgrade -y
uname -a
whoami
```

Avoid exposing credentials, SSH private keys or API tokens in screenshots and GitHub repositories.

## 5. Linux user administration and security

The handout recommends creating a separate admin user and running applications under appropriately restricted accounts rather than working as `root`.

```bash
# On the Droplet, using an account with sudo privileges
sudo adduser <NEW_USERNAME>
sudo usermod -aG sudo <NEW_USERNAME>   # Only for trusted admin users

# Verify
id <NEW_USERNAME>
```

For public-key authentication, copy a trusted SSH public key into the new account's `~/.ssh/authorized_keys`. One option from a **local machine** is:

```bash
ssh-copy-id <NEW_USERNAME>@<DROPLET_PUBLIC_IP>
```

Test logging in as the new user **before** disabling root or password-based login. App/service users generally should **not** belong to the `sudo` group.

## 6. Build and deploy a Java JAR

The lecture workflow is **build → copy → run**.

### On the workstation

```bash
cd /path/to/java-project
./gradlew clean build
ls -lh build/libs/

# Transfer the actual executable JAR filename
scp build/libs/<APP_FILE>.jar somto@<DROPLET_PUBLIC_IP>:~/
```

### On the Droplet

```bash
sudo apt update
sudo apt install -y openjdk-17-jre-headless  # Example; match the app's Java requirements
java -version
ls -lh ~/*.jar
java -jar ~/<APP_FILE>.jar
```

Check the application's port and confirm it's reachable. Open the required inbound port only to the audiences that need it. For the lecture's **7071** example, use `http://<DROPLET_PUBLIC_IP>:7071` only after verifying the app is listening on that port and the necessary firewall rules are configured.

**Java note:** A toolchain required for compiling a project (such as Java 17) and a runtime used to launch its JAR may differ, provided the resulting artifact is compatible with that runtime.

## 7. Deploy a packaged Node.js application (supplemental practical context)

This extends the lecture's Java example using the Node.js `.tgz` application from the Cloud Basics exercises.

### Build/package locally

```bash
cd /path/to/cloud-basics-exercises/app
npm install
npm test
npm pack
```

### Transfer and extract

```bash
# Local workstation
scp bootcamp-node-project-1.0.0.tgz somto@<DROPLET_PUBLIC_IP>:~/downloads/

# Remote server
mkdir -p ~/downloads/app
cd ~/downloads
 tar -xzf bootcamp-node-project-1.0.0.tgz -C ~/downloads/app
cd ~/downloads/app/package
```

Install production dependencies and run:

```bash
# When a committed lockfile is available in the deployed app:
npm ci --omit=dev

# Otherwise, after confirming package.json is valid:
npm install --omit=dev
npm start
```

An archive produced by `npm pack` normally extracts to a `package/` folder and may omit `package-lock.json`. In a production pipeline, include a reproducible dependency-install strategy; a `.tgz` alone does not usually include `node_modules`.

## 8. Common troubleshooting

| Symptom | Likely explanation | Check or remedy |
|---|---|---|
| `scp: Permission denied` when using `/downloads` | Root-level folder isn't writable by normal user | Transfer to `~/downloads/` instead; ensure directory exists |
| SSH asks for key passphrase | SSH private key is encrypted | Enter passphrase; this is not itself a failure |
| App starts locally but not reachable remotely | App port, bind address or firewall isn't configured | Check listener, service port and cloud/OS firewall |
| `Cannot find module 'express'` | Runtime dependencies were not installed successfully | Inspect `package.json`; finish a clean production install |
| npm `Invalid Version:` | Version metadata or npm dependency-tree resolution problem | Read debug log, inspect lockfile/dependency metadata; don't assume a package is at fault |
| `java -jar ...` says file unavailable | Incorrect path or file name | Run `ls -lh build/libs/`; use exact relative/absolute path |

## 9. Security and operating practices

- Restrict port **22** to a trusted source IP; use SSH keys.
- Use a dedicated non-root account for application processes.
- Apply least privilege to users and service accounts.
- Patch packages and runtimes; prefer supported versions.
- Expose only necessary application ports.
- Never commit `.env` secrets, credentials or private keys.
- Use service supervision (for example `systemd`) for a production-like deployment, rather than relying on an interactive terminal session.
- Shut down unnecessary Droplets to avoid unexpected charges.

## 10. Module checklist (mark when verified)

Based on the **Cloud & IaaS Basics Module Checklist**:

- [ ] Watched Introduction to Cloud & IaaS
- [ ] Watched DigitalOcean setup lesson
- [ ] Created DigitalOcean account and Droplet
- [ ] Configured firewall for SSH TCP 22, restricted to my IP
- [ ] Connected to Droplet with SSH
- [ ] Installed Java on Droplet
- [ ] Watched application deployment lesson
- [ ] Built JAR with Gradle
- [ ] Copied JAR to the Droplet
- [ ] Ran Java application on Droplet
- [ ] Configured application port 7071 if used in the lecture demo
- [ ] Watched Linux user administration lesson
- [ ] Created a Linux user
- [ ] Configured sudo access only where appropriate
- [ ] Configured SSH authorization for the new user

## 11. Learning outcomes / DevOps relevance

The main lesson is that a build artifact is only one part of deployment. A DevOps engineer must also know **where the artifact will run**, how to securely connect to the environment, what runtime and ports it needs, and how to verify that a service is healthy. Later modules extend this workflow with **Nexus** for artifact storage and **CI/CD** for automated deployments.

## References

- TechWorld with Nana — *05 - Cloud Basics & IaaS Handout* (14 pages, supplied course material).
- TechWorld with Nana — *05 - Cloud & IaaS Basics Checklist* (3 pages, supplied course material).
- [DigitalOcean documentation](https://docs.digitalocean.com/)
- [Ubuntu Server documentation](https://ubuntu.com/server/docs)
- [OpenSSH manual](https://www.openssh.com/manual.html)
