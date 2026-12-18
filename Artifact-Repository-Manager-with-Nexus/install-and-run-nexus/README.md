# Nexus Repository Manager — Server Installation and Setup

## Overview

This document records the steps I followed to install **Sonatype Nexus Repository Manager 3** on an Ubuntu virtual machine (DigitalOcean Droplet). Nexus will serve as a central location for storing and sharing application artifacts across teams, including npm packages and Java artifacts.

**Installation details**

| Item | Configuration |
| --- | --- |
| Server | Ubuntu Linux VM (DigitalOcean Droplet) |
| Hostname shown during setup | `ubuntu-s-4vcpu-8gb-syd1` |
| Nexus version downloaded | `3.99.2-01` |
| Installation directory | `/opt/nexus-3.99.2-01` |
| Nexus data directory | `/opt/sonatype-work` |
| Service account | `nexus` |
| Web UI port | `8081` |

> **Scope:** This README documents the manual installation and startup steps performed. Creating hosted npm/Maven repositories, team users, artifact publishing, and automating startup are separate follow-up tasks.

## 1. Navigate to `/opt`

Connect to the Ubuntu VM and work in `/opt`, a common location for manually installed third-party applications.

```bash
cd /opt
pwd
```

## 2. Download Nexus for Linux

Find the Linux download on the official [Sonatype Nexus Repository download page](https://www.sonatype.com/products/sonatype-nexus-repository), then download the selected release using `wget`:

```bash
wget https://download.sonatype.com/nexus/3/nexus-3.99.2-01-linux-x86_64.tar.gz
```

The command downloads the compressed Nexus distribution into `/opt`.

## 3. Extract the archive

```bash
tar -xzf nexus-3.99.2-01-linux-x86_64.tar.gz
```

The extracted installation directory is `nexus-3.99.2-01`. Nexus also uses a `sonatype-work` directory for application data. Confirm the directories exist before changing ownership:

```bash
ls -ld /opt/nexus-3.99.2-01 /opt/sonatype-work
```

If `sonatype-work` has not yet been created, create it before the ownership step:

```bash
mkdir -p /opt/sonatype-work
```

## 4. Create a dedicated Nexus Linux user

Instead of running Nexus as `root`, create a separate service account:

```bash
adduser nexus
```

> The commands shown assume you are logged in as `root`, as in the original installation session. If using a non-root admin account, prefix administrative commands with `sudo`.

## 5. Give the Nexus user ownership of its files

```bash
sudo chown -R nexus:nexus /opt/nexus-3.99.2-01
sudo chown -R nexus:nexus /opt/sonatype-work
```

This enables the dedicated `nexus` user to manage the application files and data directory.

## 6. Configure Nexus to run as the `nexus` user

Open the Nexus runtime configuration file:

```bash
vim /opt/nexus-3.99.2-01/bin/nexus.rc
```

Add or set:

```properties
run_as_user="nexus"
```

Save and exit (`Esc`, then `:wq` in Vim).

## 7. Switch to the Nexus account and start Nexus

```bash
su - nexus
```

Start Nexus using its supplied startup script:

```bash
/opt/nexus-3.99.2-01/bin/nexus start
```

This launches Nexus as the `nexus` Linux user.

## 8. Check the listening port

Check TCP listeners on the VM:

```bash
ss -lntp
```

Look for port **8081**, the Nexus web interface port. For a focused check:

```bash
ss -lntp | grep ':8081'
```

> A listening port verifies that a process is accepting connections locally; it does not by itself prove that the Nexus web UI is reachable from another machine.

## 9. Configure inbound firewall access

In the DigitalOcean firewall configuration, add an inbound TCP rule for **port 8081** for the Nexus VM. For better security, restrict the source to your trusted IP address or network rather than making the administration interface available to everyone.

If the VM has a separate operating-system firewall, it must also permit the intended traffic.

Open Nexus in a browser at:

```text
http://<YOUR_VM_PUBLIC_IP>:8081
```

Replace `<YOUR_VM_PUBLIC_IP>` with the Droplet's actual public IP address. Do not store admin credentials in Git.

## 10. Optional verification and next steps

To check Nexus locally from the VM:

```bash
curl -I http://127.0.0.1:8081/
```

To inspect the initial administrator password **only on the server**, consult the Nexus data directory's `admin.password` file after first startup, following the instructions shown in the web UI. Do not print passwords into documentation or commit them.

Suggested next exercises:

- Create an npm hosted repository with a dedicated blob store.
- Create a team-1 user with appropriately scoped repository permissions.
- Publish the Node.js application tarball to Nexus.
- Create a Maven hosted repository for Java artifacts.
- Create a team-2 user with appropriately scoped permissions and publish a JAR.
- Retrieve the latest published artifact from Nexus on a deployment server and automate the fetch-and-start workflow.

## Installation command recap

```bash
# Run from an admin/root shell
cd /opt
wget https://download.sonatype.com/nexus/3/nexus-3.99.2-01-linux-x86_64.tar.gz
tar -xzf nexus-3.99.2-01-linux-x86_64.tar.gz
adduser nexus
mkdir -p /opt/sonatype-work
chown -R nexus:nexus /opt/nexus-3.99.2-01
chown -R nexus:nexus /opt/sonatype-work
vim /opt/nexus-3.99.2-01/bin/nexus.rc
# Set: run_as_user="nexus"
su - nexus
/opt/nexus-3.99.2-01/bin/nexus start
ss -lntp
```

**Outcome documented:** Nexus was manually started from its extracted installation directory, the listening-port check was performed, and an inbound firewall rule for port 8081 was opened. Browser access, persistent startup after reboot, and hosted repositories should be verified separately.
