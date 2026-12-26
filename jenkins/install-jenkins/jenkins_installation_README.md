# Jenkins Installation on DigitalOcean Using Docker

> **Lecture notes:** Jenkins Installation — TechWorld with Nana DevOps Bootcamp  
> **Status:** Installation procedure documented from the lecture. Run the steps on your own droplet and capture the results before marking your installation verified.

## Objective

Install Jenkins on a **dedicated DigitalOcean Ubuntu server** as a Docker container, persist its configuration in a Docker named volume, unlock Jenkins, install suggested plugins, and create the first administrator account.

The lecture describes two approaches:

| Approach | What it involves |
| --- | --- |
| Install directly on Ubuntu | Install and configure Jenkins and its Java runtime and manage the service on the operating system. |
| Run Jenkins in Docker (**chosen**) | Install Docker on Ubuntu, then start Jenkins from an official Docker image. |

Using the official Docker image simplifies the initial installation, although **Jenkins still needs appropriate tools, integrations and permissions to run future CI/CD workloads**.

## Architecture

```mermaid
flowchart LR
    A[Your laptop / browser] -->|HTTPS via a secure proxy, or HTTP 8080 for lab| B[DigitalOcean Ubuntu droplet]
    B --> C[Docker Engine]
    C --> D[Jenkins container\nWeb UI: 8080]
    D -->|/var/jenkins_home| E[(Docker named volume: jenkins_home)]
    F[Trusted Jenkins agent - optional] -.->|TCP 50000, only if configured| D
```

## Prerequisites

- A DigitalOcean account and access to create droplets and firewalls.
- An SSH public key added to DigitalOcean; matching private key on your computer.
- A dedicated Ubuntu droplet with enough RAM and storage for the intended workload. The lecturer notes that **1 GB RAM is likely insufficient** for longer-term CI/CD use.
- Access to SSH port **22** from your IP.
- Access to Jenkins web UI port **8080** from a trusted IP for this training exercise.
- Basic knowledge of Docker commands, image tags and volumes.

> **Security:** In the lecture, port 8080 was opened to the internet temporarily. For your own server, restrict firewall access to your IP or place Jenkins behind HTTPS and appropriate authentication. Port **50000** is for inbound Jenkins agents; **do not expose it publicly if you are not using inbound agents**.

## Step 1 — Create a Jenkins droplet

1. In DigitalOcean, choose **Create → Droplets**.
2. Select a region close to you.
3. Choose an **Ubuntu** image.
4. Select a plan with sufficient memory for Jenkins and future builds (the lecturer deliberately chose more than the minimum).
5. Choose **SSH key** authentication and select your existing key.
6. Give the droplet a descriptive name such as **`jenkins-server`**.
7. Create the droplet and copy its public IPv4 address.

## Step 2 — Create and attach a firewall

Navigate to **Networking → Firewalls** and create a firewall named `jenkins-firewall`.

| Inbound TCP port | Purpose | Recommended source |
| --- | --- | --- |
| `22` | SSH administration | Your trusted IP(s) |
| `8080` | Jenkins setup and web UI (lab) | Your trusted IP(s) |
| `50000` | Inbound agent communication (optional) | Trusted agents only; omit for this exercise |

Attach the firewall to **`jenkins-server`**. Ensure any host firewall rules are consistent with the DigitalOcean rules.

## Step 3 — SSH into the server

Run this **on your local machine** (replace the placeholder):

```bash
ssh -i ~/.ssh/id_ed25519 root@<JENKINS_SERVER_IP>
```

If you encounter the WSL SSH connection issue that arose in the earlier Docker exercise, try:

```bash
ssh -o IPQoS=none -i ~/.ssh/id_ed25519 root@<JENKINS_SERVER_IP>
```

Use the SSH account you configured when creating the droplet if it differs from `root`.

## Step 4 — Install Docker Engine on Ubuntu

All commands from here run **on the Jenkins droplet**.

Update the package index:

```bash
sudo apt update
```

Install Ubuntu's Docker Engine package (as demonstrated in the lecture):

```bash
sudo apt install -y docker.io
```

Enable Docker and start it now:

```bash
sudo systemctl enable --now docker
```

Check that Docker is available:

```bash
sudo docker --version
sudo systemctl status docker --no-pager
```

**Why no host Java installation?** The official Jenkins image contains a compatible Java runtime, so the droplet only needs the Docker runtime for this installation method.

## Step 5 — Run Jenkins in Docker

The lecture runs the official `jenkins/jenkins` image, publishes the web UI and optional agent port, starts the container in detached mode, and mounts a named volume.

This documented command adds a **container name** and **restart policy** for easier administration. The `lts-jdk21` tag is an **illustrative supported-Java-family tag** from the earlier guide; verify the current image tag against the official Jenkins image documentation when actually installing.

```bash
sudo docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk21
```

If you are **not using inbound Jenkins agents**, omit the line `-p 50000:50000`.

### Explain the command

| Argument | Meaning |
| --- | --- |
| `docker run` | Create and start a container from an image. |
| `-d` | Run in the background (detached). |
| `--name jenkins` | Give the container a predictable name. |
| `--restart unless-stopped` | Allow it to restart after server/daemon restarts unless intentionally stopped. |
| `-p 8080:8080` | Map droplet port 8080 to Jenkins container port 8080. |
| `-p 50000:50000` | Map the optional inbound-agent listener port. |
| `-v jenkins_home:/var/jenkins_home` | Persist Jenkins home outside the container using a named Docker volume. |
| `jenkins/jenkins:lts-jdk21` | Official Jenkins image with a tag. |

> The lecture refers to the communication between “master and worker” nodes. Current Jenkins terminology is generally **controller and agents**. The inbound agent port only matters for relevant agent connection methods.

## Step 6 — Verify the container

```bash
sudo docker ps
```

Inspect startup logs if needed:

```bash
sudo docker logs --tail 50 jenkins
```

After Jenkins starts, open in your browser:

```text
http://<JENKINS_SERVER_IP>:8080
```

You should reach the **Unlock Jenkins** initial setup page if network/firewall settings allow access.

## Step 7 — Retrieve the initial administrator password

Jenkins creates a first-run administrator password in its home directory. The lecture demonstrates reading it **inside the container**:

```bash
sudo docker exec -it jenkins bash
cat /var/jenkins_home/secrets/initialAdminPassword
exit
```

Or retrieve it in one command:

```bash
sudo docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Copy the password into the **Unlock Jenkins** page. **Do not commit or screenshot the password publicly.**

## Step 8 — Inspect the named volume

The container path `/var/jenkins_home` contains Jenkins configuration, job definitions, installed plugins and other persistent data.

Find the corresponding host-managed Docker volume:

```bash
sudo docker volume ls
sudo docker volume inspect jenkins_home
```

The inspect output contains the volume's **Mountpoint** on the droplet. This is the data-storage mechanism illustrated in the lecture: data written under `/var/jenkins_home` persists through container recreation if the same named volume is reused.

**Important facts:**

- A named volume is **not packaged in the Jenkins image**.
- Pushing/pulling a Docker image does **not** copy the volume's contents to another server.
- Recreating the container with the **same** `jenkins_home` volume normally preserves Jenkins data.
- Removing the volume destroys its stored data unless a backup exists.
- Persistent storage is **not a backup strategy**. Back up Jenkins home and test restores for important installations.

## Step 9 — Install suggested Jenkins plugins

1. After entering the initial password, select **Install suggested plugins**.
2. Wait for Jenkins to download and install them.
3. The lecturer points out common capabilities such as **Git**, **Pipeline**, **Gradle**, and **Credentials** integration.
4. Additional plugins can be installed later as your CI/CD projects require them.

Plugin availability and the exact default plugin list depend on the Jenkins version.

## Step 10 — Create your first administrator

1. Enter a new admin username and a strong password.
2. Supply the other requested account details.
3. Save the user.
4. Confirm the Jenkins URL and complete the setup wizard.

Jenkins should open its dashboard. It will be empty initially because no jobs have been created.

## Step 11 — Verify the installation

Use this checklist for your own installation:

- [ ] DigitalOcean droplet created and accessible using SSH.
- [ ] Docker Engine installed and active.
- [ ] Jenkins container appears in `docker ps`.
- [ ] Browser opens Jenkins setup/UI on the intended port.
- [ ] Initial administrator password retrieved securely.
- [ ] Suggested plugins installed.
- [ ] Administrator account created.
- [ ] Jenkins dashboard available.
- [ ] `jenkins_home` named volume exists and is mounted.

### Useful commands

```bash
# Running containers
sudo docker ps

# Jenkins logs
sudo docker logs --tail 100 jenkins

# Jenkins container's storage
sudo docker inspect jenkins --format '{{json .Mounts}}'

# Named-volume details
sudo docker volume inspect jenkins_home

# Restart Jenkins
sudo docker restart jenkins

# Stop Jenkins without deleting the data volume
sudo docker stop jenkins

# Start it again
sudo docker start jenkins
```

## Troubleshooting guide

| Symptom | Possible cause | What to check |
| --- | --- | --- |
| `docker: command not found` | Docker Engine missing | Install `docker.io`; verify with `sudo docker --version`. |
| `permission denied` connecting to Docker daemon | Current user lacks daemon access | Use `sudo docker ...`; do not casually grant untrusted users Docker access. |
| Jenkins browser page cannot be reached | Firewall rule missing, incorrect IP or container not running | `sudo docker ps`, `sudo docker logs jenkins`, DigitalOcean firewall, host port mappings. |
| `bind: address already in use` | Another service occupies host port 8080 | `sudo ss -lntp \| grep ':8080'`; choose an available host port or remove the conflict. |
| Jenkins setup asks for initial password | Expected first-run behaviour | Read `/var/jenkins_home/secrets/initialAdminPassword` from container. |
| Jenkins configuration disappears after recreation | Volume was not reused or was removed | Check `docker inspect` mounts and `docker volume ls`; restore backup if needed. |
| Jenkins container exited | Startup or resource issue | `sudo docker ps -a` and `sudo docker logs jenkins`; check RAM, disk and permissions. |

If you use a different host port, for example `-p 9090:8080`, open and browse to port `9090` instead of `8080`.

## Key concepts learned

1. **Dedicated automation server:** Jenkins runs separately from the developer's workstation.
2. **Containerised installation:** The official image reduces host setup requirements.
3. **Port mapping:** Host port 8080 provides browser access; port 50000 is optional for inbound agents.
4. **Named volumes:** Jenkins data survives container recreation when the same volume is mounted.
5. **Bootstrap security:** Initial admin password, plugin installation and a permanent administrator account complete first-time setup.
6. **Plugins:** Jenkins integrates with Git, Gradle, Docker, artifact repositories and deployment targets through plugins, tools and credentials.

## What's next?

The lecture has **not yet configured a Jenkins build pipeline**. Next topics can include:

- Configuring source-code access to GitHub or GitLab.
- Installing/configuring Gradle and other build tools for Jenkins workloads.
- Preparing test environments (such as a MySQL container).
- Configuring credentials for a Nexus Docker registry.
- Automating Java tests, JAR builds, Docker image creation, publishing and deployment.

In our earlier Docker exercise, these activities were performed manually. Jenkins is intended to orchestrate them as an automated pipeline once the necessary integrations and permissions are in place.

## Related project

**Docker, Nexus and DigitalOcean exercise repository:**  
[github.com/Somto93/docker-exercise](https://github.com/Somto93/docker-exercise)

```bash
git clone git@github.com:Somto93/docker-exercise.git
```

---

**Documentation scope:** Derived from the Jenkins installation lecture shared in chat, with clearly indicated operational/security additions. No claims are made here that Jenkins has already been installed or tested on your own new droplet.
