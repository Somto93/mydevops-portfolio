# Deploy Nexus Repository Manager as a Docker Container on DigitalOcean

> **DevOps lab notes — TechWorld with Nana, Nexus Docker deployment lecture**  
> This README documents the workflow described in the lecture, then adds clearly marked operational notes and commands to help reproduce it safely.

## 1. Learning objectives

By the end of this lab, you should be able to:

- Explain why deploying Nexus as a container is simpler than a manual Linux installation.
- Provision a separate DigitalOcean droplet and permit only the network access required.
- Install Docker Engine on the remote Linux machine.
- Run Nexus Repository Manager from the Sonatype Docker image.
- Persist repository data using a **named Docker volume**.
- Retrieve the initial Nexus administrator password from the container.
- Inspect the running container, its effective user, exposed port, and mounted files.
- Understand how the volume survives removal and recreation of a container.

## 2. What the tutor demonstrated

Earlier in the Nexus module, we installed Nexus directly on a DigitalOcean server. That approach required several manual steps:

1. Install Java.
2. Download the Nexus archive.
3. Extract the package.
4. Create a dedicated Linux `nexus` account.
5. Set ownership and permissions on Nexus directories.
6. Configure Nexus to run under the service account.
7. Start and manage the Nexus service.

**In this lecture, the tutor instead created a fresh DigitalOcean droplet, installed Docker, and launched the Sonatype Nexus container.** The Docker image already contains the application runtime and preconfigured service-user setup, so the host only needs Docker.

| Manual Nexus deployment | Docker-based Nexus deployment |
|---|---|
| Install Java directly on the host | Runtime is packaged in the image |
| Download and unpack Nexus | Docker pulls the image |
| Configure a Linux service user | The published image is set up to use a non-root Nexus user |
| Set up application/service files manually | Docker starts and supervises the container |
| Manage the Nexus data directory | Mount `/nexus-data` to a persistent volume |

**Important:** The tutor used **another droplet** for this demonstration, not the one already running Nexus. This avoids port `8081` conflicts and avoids putting the original installation at risk.

## 3. Architecture

```text
Your workstation (Windows / WSL Ubuntu)
          |
          | SSH, TCP 22
          v
DigitalOcean droplet (Ubuntu Linux)
  |
  +-- Docker Engine
       |
       +-- Nexus 3 container
       |     - Container name: nexus
       |     - Nexus web port: 8081
       |     - In-container data path: /nexus-data
       |     - Application runs as a dedicated service user
       |
       +-- Named volume: nexus-data
             - Docker-managed storage on the droplet
             - Persists independently of the container

Browser --> http://<DROPLET_PUBLIC_IP>:8081 --> Nexus UI
```

## 4. Prerequisites

- A DigitalOcean account and a **fresh Ubuntu droplet** for the lab.
- An SSH public key attached when creating the droplet.
- A firewall that permits SSH access from your IP and, temporarily for the lab, Nexus UI access on TCP `8081` from a **restricted trusted source**.
- Docker Engine installed and running on that droplet.
- Sufficient RAM and storage for Nexus (Nexus is a Java application running inside the container).

> **Security:** The lecture opens Nexus on a public droplet over HTTP. This is suitable only for a controlled learning environment. Do not expose an administrative Nexus instance or transmit real credentials over public HTTP. Restrict firewall sources, use a VPN or SSH tunnel, or configure HTTPS through a reverse proxy for real deployments.

### Your environment vs. the tutor's

Your existing Nexus server is `134.199.150.91`, where **Nexus is already installed directly on Ubuntu** and listens on `8081`. Do **not** stop, replace, or overwrite that installation to follow this lab. Use a fresh droplet, as the tutor did. No new droplet IP is supplied in the transcript; replace the placeholder below with the IP of the new server.

Your earlier WSL SSH troubleshooting also found that this client option restored connectivity when default QoS markings caused timeouts:

```bash
ssh -o IPQoS=none root@<NEW_DROPLET_IP>
```

That option is specific to your local network issue; it was **not** part of the tutor's Docker deployment demonstration.

## 5. Provision the DigitalOcean droplet

The tutor's sequence:

1. In DigitalOcean, select **Create → Droplets**.
2. Choose an Ubuntu image and a plan with suitable resources.
3. Attach the **existing SSH key**.
4. Create the droplet.
5. Rename it to something recognisable, such as `docker-nexus`.
6. Associate the relevant cloud firewall with the new droplet.
7. Allow TCP `22` for SSH and TCP `8081` for Nexus, restricted to trusted source IPs.
8. Copy the new public IP address.

SSH from the local workstation:

```bash
ssh root@<NEW_DROPLET_IP>
```

Once connected, subsequent Linux commands run **on the DigitalOcean droplet**, not on your local WSL machine.

> **Note:** DigitalOcean may provide a preconfigured `root` SSH account, as shown in the lecture. In hardened deployments, prefer a non-root administrative user with `sudo` and SSH keys.

## 6. Install and check Docker Engine

The transcript describes updating the package manager and installing Docker; it does not include the full literal installation command. The following is a **reproducible Ubuntu example**, not a verbatim tutor command:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Verify the installation:

```bash
docker --version
sudo systemctl status docker --no-pager
sudo docker info
```

If logged in as `root`, `sudo` is not required. The `docker.io` package is a convenient lab choice; production hosts may use Docker's official package repository and supported installation process.

**Why no host Java installation?** The Nexus container image packages the Java runtime and Nexus application together. The Docker **host** does not need to install Java separately for this workload.

## 7. Pull and run the Nexus image

The tutor located the Sonatype Nexus 3 image on Docker Hub, read its documentation, and used a named volume to preserve the repository's data.

### 7.1 Create a named volume

```bash
docker volume create nexus-data
```

`nexus-data` is a human-readable volume name. Docker manages the underlying directory; it does not belong to one particular container.

### 7.2 Start the Nexus container

```bash
docker run -d \
  -p 8081:8081 \
  --name nexus \
  -v nexus-data:/nexus-data \
  sonatype/nexus3
```

| Part | Meaning |
|---|---|
| `docker run` | Create and start a container |
| `-d` | Run in detached/background mode |
| `-p 8081:8081` | Publish host port `8081` to container port `8081` |
| `--name nexus` | Give the container a memorable name |
| `-v nexus-data:/nexus-data` | Attach the persistent volume at Nexus's in-container data directory |
| `sonatype/nexus3` | Use the Sonatype Nexus Repository Manager image |

If the image is not yet present locally, Docker automatically pulls it.

**Versioning note (additional best practice):** The unqualified image name shown by the tutor resolves to its default tag and can change over time. For reproducible deployments, choose and pin a tested supported image tag or digest. Do not assume that the version inside your existing manually installed Nexus is the same as the image's default tag.

## 8. Verify startup and inspect the port

```bash
docker ps
```

The `nexus` container should appear with port mapping similar to `0.0.0.0:8081->8081/tcp`.

Nexus may take time to finish initialising after the container starts. Check its logs:

```bash
docker logs --tail 100 nexus
docker logs -f nexus
```

Press `Ctrl+C` to stop following logs without stopping the container.

Check whether the host is listening on port `8081`:

```bash
sudo ss -lntp | grep ':8081'
```

The tutor installed a `netstat` utility for the same purpose. On modern Ubuntu, `ss` is normally already available and serves the same diagnostic role.

Optional localhost HTTP test on the droplet:

```bash
curl -I http://127.0.0.1:8081/
```

Then access the web interface from a browser:

```text
http://<NEW_DROPLET_IP>:8081
```

If the browser cannot connect, distinguish between container startup issues, the droplet's firewall, and DigitalOcean's cloud firewall. Do not open all ports to the internet as a troubleshooting shortcut.

## 9. Retrieve the initial administrator password

Nexus writes an initial administrator password to a file in its persistent data directory. Once startup has progressed far enough, run:

```bash
docker exec nexus cat /nexus-data/admin.password
```

If the file is not yet available, inspect the Nexus startup logs and try again after initialization.

In the Nexus browser interface:

1. Select **Sign in**.
2. Enter username `admin`.
3. Paste the initial password from the file.
4. Follow the first-login wizard and change the administrator password.
5. Review and configure the remaining security options as appropriate for the lab.

**Keep the password out of screenshots, shell transcripts shared publicly, source code, and GitHub READMEs.**

## 10. Check which user runs Nexus inside the container

The tutor inspected the container and noted that the image uses a `nexus` service user rather than a root application process.

Run:

```bash
docker exec -it nexus bash
```

Inside the container:

```bash
id
whoami
ls -ld /nexus-data
exit
```

Or check the user without opening an interactive shell:

```bash
docker exec nexus id
```

A `$` prompt can suggest a non-root shell, but **`id` is a more reliable check**. Running an application as a dedicated non-root user is a useful security practice, though it is not a replacement for proper host and container security.

The tutor also used Docker Hub's image layer/history view to identify the equivalent `USER nexus` instruction in the published image.

## 11. Find where Docker stores the volume

List volumes:

```bash
docker volume ls
```

Inspect the named volume:

```bash
docker volume inspect nexus-data
```

The result contains fields such as `Name`, `Driver`, and `Mountpoint`. For the default Linux Docker Engine with the local volume driver, the mountpoint is commonly:

```text
/var/lib/docker/volumes/nexus-data/_data
```

**Use `docker volume inspect` to obtain the actual path rather than assuming a fixed location.** Docker Desktop may keep this storage inside its own Linux VM rather than directly in the Windows or macOS host filesystem.

View the host-side data directory (on the **droplet**):

```bash
sudo ls -lah /var/lib/docker/volumes/nexus-data/_data
```

The tutor described this as the counterpart to the Nexus data/work directory in the original manual installation. It contains Nexus-managed configuration and runtime/repository data.

**Caution:** Do not manually delete or edit live Nexus database files or repository storage inside this directory. Consult Nexus backup procedures before copying it for disaster recovery.

## 12. Inspect the same files inside the container

The named volume is mounted into `/nexus-data` in the container:

```bash
docker exec nexus ls -lah /nexus-data
```

Or enter the container:

```bash
docker exec -it nexus bash
ls -lah /nexus-data
exit
```

The same underlying mounted data is visible from both sides:

```text
Docker host:      nexus-data named volume
                         |
                         | mount
                         v
Nexus container:  /nexus-data
```

**Technical clarification:** Docker does not continually duplicate files between two separate directory copies. The volume is *mounted* at the container path, so processes using that path access the persistent storage directly.

## 13. Demonstrate persistence when recreating the container

The lecture explains that persistent data remains if a Nexus container is removed and recreated with the **same** named volume. To test this safely, use a throwaway lab instance, not a valuable production repository.

First confirm that Nexus has completed setup and that you understand which volume is in use:

```bash
docker inspect nexus --format '{{json .Mounts}}'
docker volume inspect nexus-data
```

Stop and remove the container (without deleting the volume):

```bash
docker stop nexus
docker rm nexus
```

Verify that the volume still exists:

```bash
docker volume ls
```

Create a replacement with the original mapping:

```bash
docker run -d \
  -p 8081:8081 \
  --name nexus \
  -v nexus-data:/nexus-data \
  sonatype/nexus3
```

After Nexus starts, previously persisted data should still be present.

**Critical distinctions:**

- `docker stop nexus` stops the container; it does **not** delete its data.
- `docker rm nexus` removes that container; the **named volume persists**.
- `docker volume rm nexus-data` can permanently delete persistent data and should **not** be part of this persistence test.
- `docker system prune --volumes` and certain destructive cleanup workflows can remove unused volumes; always inspect effects before using them.
- Containers and volumes are different resources with different lifecycles.

## 14. Troubleshooting

| Symptom | Checks / likely causes |
|---|---|
| `docker: command not found` | Install Docker on the **new droplet**, not only in local WSL. |
| `permission denied ... docker.sock` | User lacks access to the daemon. In a lab, use `sudo docker ...`; avoid indiscriminately adding users to the powerful `docker` group. |
| Port `8081` already allocated | Another process (possibly the original Nexus) owns the port. Use a fresh droplet as in the lecture, or explicitly change the host-side published port if appropriate. |
| Browser cannot load Nexus | Check `docker ps`, startup logs, `ss`, cloud firewall and host firewall. |
| Nexus container exits | Check `docker logs nexus`, available disk space/memory and volume permissions. |
| `admin.password` not found | Nexus may still be starting, or the initial setup may already have been completed. Verify logs and volume contents. |
| Data appears missing after recreation | Confirm you mounted the **same existing volume** to `/nexus-data` and used an appropriate compatible image version. |
| Can't see `/var/lib/docker/volumes` on Windows | This lab's Docker Engine runs on a remote Linux droplet; its volume exists **there**, not on your WSL machine. |

### Helpful diagnostic commands

```bash
docker ps -a
docker logs --tail 100 nexus
docker inspect nexus
docker volume ls
docker volume inspect nexus-data
df -h
free -h
sudo ss -lntp | grep ':8081'
```

## 15. Security and reliability notes (additional guidance)

The lecture's core goal is a fast container deployment. A real long-running Nexus service also needs:

- **HTTPS**, preferably behind a reverse proxy, rather than publicly exposing administration over HTTP.
- Network access limited to intended administrators and clients.
- Strong administrator credentials and appropriately scoped repository accounts.
- A tested **backup and recovery** strategy for Nexus data. A named volume is persistence, **not a backup**.
- Monitoring for memory, disk capacity, Docker health and Nexus logs.
- Controlled image upgrades, with version compatibility and data backup checks before replacing the container.
- A suitable restart policy and an explicit plan for server reboots. The tutor's basic `docker run -d` command does not itself ensure container restart after reboot.

### Optional reboot resilience

For a personal lab in which automatic restart is desirable, you can add a restart policy at creation time:

```bash
docker run -d \
  --restart unless-stopped \
  -p 8081:8081 \
  --name nexus \
  -v nexus-data:/nexus-data \
  sonatype/nexus3
```

This is an **extra example**, not a claim that the tutor demonstrated `--restart`.

## 16. Lab verification checklist

- [ ] Created a separate DigitalOcean droplet for Docker-based Nexus.
- [ ] Attached an SSH key and restricted firewall access appropriately.
- [ ] Installed Docker Engine and verified it is running.
- [ ] Created named volume `nexus-data`.
- [ ] Started the `sonatype/nexus3` container with `-p 8081:8081` and `-v nexus-data:/nexus-data`.
- [ ] Verified the running container with `docker ps` and reviewed startup logs.
- [ ] Accessed the Nexus UI and completed first-time login.
- [ ] Verified the effective in-container user with `id`.
- [ ] Inspected the volume's mountpoint using `docker volume inspect`.
- [ ] Confirmed Nexus data is visible at `/nexus-data` inside the container.
- [ ] Understood how to recreate the container without deleting the persistent volume.

## 17. Key takeaways

1. **Docker simplifies installation:** Nexus and its runtime arrive in an image, so there is no separate Java installation on the host.
2. **Ports must be published:** `-p 8081:8081` makes the container's HTTP service reachable on the droplet.
3. **Persistent storage is essential:** `nexus-data:/nexus-data` keeps Nexus data independent of container replacement.
4. **The published image includes its service-user configuration:** Inspect the effective identity instead of assuming the container uses root.
5. **The Docker host owns the volume:** In this lab, that host is the *new DigitalOcean droplet*, not your local WSL Ubuntu.
6. **Containerisation is not an automatic backup or security solution:** Production deployments still need proper network protection, upgrades, monitoring and recovery planning.

---

### Lecture vs. supplementary content

**From the supplied lecture:** separate droplet, SSH/firewall setup, installing Docker, official Sonatype image, named volume `nexus-data`, Nexus container with port `8081`, initial admin password, non-root service user, image layer inspection, volume inspection and host/container data comparison.

**Added for reproducibility and safety:** example Ubuntu installation commands, detailed CLI verification, SSH WSL workaround, `ss` / `curl` checks, optional restart policy, recreation demonstration commands, troubleshooting matrix and production-security notes. These additions are explanations and examples, **not verbatim tutor commands**.
