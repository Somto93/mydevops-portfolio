# Private Docker Repository with Nexus

> **DevOps Bootcamp — Docker**  
> **Topic:** Create a private Docker image registry using Nexus Repository Manager, authenticate, tag, push, inspect and pull Docker images.

## Objective

In this lecture, the tutor uses the existing Nexus server to demonstrate a private Docker registry. The goal is to share an application image with teammates, test environments, and deployment servers rather than leaving it only on the developer's laptop. The same image-publishing commands can later be executed by Jenkins in a CI pipeline.

**Workflow:**

```text
Node.js source + Dockerfile
         |
    docker build
         v
   my-app:1.0 (local)
         |
    docker tag
         v
134.199.150.91:8083/my-app:1.0
         |
  docker login + push
         v
 Nexus docker-hosted (private registry)
         |
      docker pull
         v
Developer / test / deployment server
```

> **Environment note:** The tutor demonstrates an HTTP registry on port `8083`. The IP `134.199.150.91` comes from the learner's existing Nexus exercise, not the spoken lecture. All commands are **examples to run after completing the corresponding configuration**; this README does not claim that this specific Docker repository has already been created or that the image has been pushed.
>
> **Security warning:** Exposing a Docker registry over public, unencrypted HTTP is unsafe for credentials and artifact integrity. Use TLS/HTTPS and appropriate firewall restrictions in a real environment. The insecure-registry configuration described below is strictly a lab reproduction of the tutor's demonstration. Do not assume an SSH tunnel that worked for Nexus's web UI on port 8081 also secures requests sent to a public port 8083.

---

## 1. Why create a private Docker repository?

When you build a Docker image locally, only your machine has it. To let another developer, a tester, Jenkins, or a deployment server use the same application image, publish it to a Docker registry.

The tutor mentions other registry options such as **AWS ECR**, **GitLab's container registry**, and **GitHub's container registry**. For this exercise, the registry is hosted in **Nexus Repository Manager**, which was already introduced in the artifact repository module.

Because the company is publishing **its own images**, choose a **Docker (hosted)** repository rather than a proxy or group repository.

## 2. Create a Docker hosted repository in Nexus

1. Sign into the Nexus web interface with an administrative account.
2. Open **Settings (gear icon) → Repository → Repositories**.
3. Select **Create repository**.
4. Choose **docker (hosted)**.
5. Set the repository name to **`docker-hosted`**.
6. Select the existing blob store (called **`My store`** in the lecture).
7. Leave the other demonstration settings unchanged for now and save.
8. Open the newly created repository to inspect its settings.

**Why:** A hosted repository accepts private Docker images that your team builds and pushes. The blob store is where Nexus persists the underlying image content.

## 3. Create Docker repository access for a Nexus user

The tutor doesn't use the Nexus administrator for day-to-day Docker publishing.

1. In Nexus, go to **Settings → Security → Roles**.
2. Select **Create role → Nexus role**.
3. Name the role **`nx-docker`**.
4. Locate the **repository-view** privileges for the `docker-hosted` repository.
5. Give the role the actions needed for publishing and retrieving images; for a publishing user, these generally include **browse, read, add**, and where the repository policy requires it, **edit**.
6. Save the role.
7. Go to **Settings → Security → Users**.
8. Edit the existing Nexus publishing user, assign the `nx-docker` role, and save.

**Why:** Nexus roles determine what a user is authorized to do. Repository administration permissions are broader than those needed merely to publish or pull images. Apply **least privilege** rather than granting blanket administration privileges.

## 4. Configure the Docker registry connector on port 8083

A key detail: the main Nexus web UI and REST API use port **8081** in this lab, but the tutor exposes the Docker registry on a **different port**.

1. Open **Settings → Repository → Repositories → docker-hosted**.
2. Select **Edit**.
3. Locate **Repository Connectors**.
4. The tutor discusses path-based routing but chooses the dedicated **HTTP connector** option.
5. Enable the HTTP connector and set its port to **`8083`**.
6. Save the repository configuration.

Your Docker registry endpoint for this example becomes:

```text
134.199.150.91:8083
```

The browser and REST API still use:

```text
http://134.199.150.91:8081
```

On the Nexus Linux server, inspect listening ports:

```bash
sudo ss -lntp | grep -E ':(8081|8083)\b'
```

The tutor uses `netstat -lnpt` for this check; `ss` is a common alternative on Ubuntu.

**Expected:** Once configured and active, Nexus listens on both the web/API port and the Docker connector port.

## 5. Configure networking and firewall access

In the lecture, the tutor opens TCP port **8083** in the firewall attached to the DigitalOcean droplet:

1. Open the **DigitalOcean** dashboard.
2. Navigate to **Networking → Firewalls**.
3. Open the firewall attached to the Nexus droplet.
4. Add an **inbound TCP rule** for port **8083**.
5. Save the rule.

**Why:** Even if Nexus is listening on port 8083, the Docker client cannot reach it remotely if a firewall blocks the connection.

**Security:** If reproducing this exercise, restrict access to trusted source IP addresses instead of broadly exposing an HTTP registry to the internet. For any non-lab environment, prefer HTTPS.

## 6. Activate the Docker Bearer Token Realm

The Docker client needs an authentication mechanism supported by Nexus.

In the Nexus UI:

1. Go to **Settings → Security → Realms**.
2. Find **Docker Bearer Token Realm** under the available/inactive realms.
3. Move it to **Active Realms**.
4. Click **Save**.

**Why:** This realm enables Nexus's Docker registry authentication flow. It is analogous to activating the **npm Bearer Token Realm** during the earlier npm publishing exercise, but it is a separate realm for Docker.

### Where does Docker store login information?

The tutor points to the Docker client configuration file:

```text
~/.docker/config.json
```

Docker can store registry authentication information there or delegate credential storage to a credential helper. The file should be treated as sensitive: depending on the configuration, it may contain encoded credentials rather than a securely encrypted token.

Do **not** commit it to GitHub or paste its contents into your README.

## 7. Configure an HTTP registry for the lab

By default, Docker expects secure registry transport. The tutor's Nexus example uses **HTTP**, so the Docker daemon needs an explicit **insecure registry** exception.

### Docker Desktop on Windows or macOS

1. Open **Docker Desktop**.
2. Go to **Settings → Docker Engine**.
3. Add the registry endpoint to the JSON configuration, **preserving all existing settings**.
4. Select **Apply & Restart**.

or
on the terminal
```sudo cat /etc/docker/daemon.json```
if not available
```sudo mkdir -p /etc/docker```
```sudo nano /etc/docker/daemon.json```
add 
```
{
  "insecure-registries": [
    "134.199.150.91:8083"
  ]
}
```
Example JSON entry:

```json
{
  "insecure-registries": ["134.199.150.91:8083"]
} 
```
to add multiple entries
```
{
  "insecure-registries": [
    "134.199.150.91:8080",
    "134.199.150.91:8083"
  ]
}
```

> The code above illustrates the setting, **not** a complete replacement for an existing Docker Engine configuration. Merge the key into the JSON already present.

Restart Docker
```
sudo systemctl restart docker
```
### Docker Engine installed directly on Linux

Edit the Docker daemon's configuration at:

```text
/etc/docker/daemon.json
```

Merge the same `insecure-registries` entry into the existing JSON and restart Docker using the procedure appropriate for your system.

**Windows + WSL note:** If your WSL Docker CLI talks to **Docker Desktop's engine**, change this setting in Docker Desktop, not only in WSL's `/etc/docker/daemon.json`. If you installed a separate Docker Engine inside WSL, configure that engine instead.

> **This is a lab-only workaround.** An exception allowing HTTP does not secure login details or image transfers. Configure an HTTPS registry for actual use.

## 8. Log in to the Nexus Docker registry

Once the connector, access rights, realm, and client configuration are ready:

```bash
docker login 134.199.150.91:8083
```

When prompted, enter the **Nexus user** authorized for `docker-hosted` and the corresponding password.

**Expected output:**

```text
Login Succeeded
```

**Why:** Private registries require authentication before a user can push protected images. In CI, Jenkins would use a dedicated service credential rather than an interactive human login.

For the particular HTTP demonstration, credentials would cross an unencrypted network connection: do **not** use production secrets in this lab arrangement.

## 9. Understand Docker image naming and tags

For an image hosted outside Docker Hub, the name generally includes its registry location:

```text
REGISTRY_HOST:PORT/IMAGE_NAME:TAG
```

For example:

```text
134.199.150.91:8083/my-app:1.0
```

- `134.199.150.91` — Nexus server address.
- `8083` — Docker registry connector port.
- `my-app` — Name of the application image.
- `1.0` — Image tag/version.

The tutor contrasts this with Docker Hub shorthand:

```bash
docker pull mongo
```

Docker interprets an unqualified name using the default Docker Hub registry, conceptually equivalent to pulling `docker.io/library/mongo:latest`.

**Why tag an image again?** If you try `docker push my-app:1.0`, Docker does not know that you mean your private Nexus registry. Including the registry hostname and port tells Docker where to push.

## 10. Tag the locally built application image

This step builds on the preceding **Build My Own Docker Image** lesson.

Check the local image:

```bash
docker images
```

The tutor's example image is:

```text
my-app:1.0
```

Create a registry-qualified tag:

```bash
docker tag my-app:1.0 134.199.150.91:8083/my-app:1.0
```

Verify again:

```bash
docker images
```

**Expected:** Two names may now appear for the same underlying image:

```text
my-app                       1.0
134.199.150.91:8083/my-app   1.0
```

`docker tag` creates another reference to the image; it doesn't rebuild the application or duplicate all image layers.

## 11. Push the image to Nexus

Use the complete registry-qualified image name:

```bash
docker push 134.199.150.91:8083/my-app:1.0
```

Docker uploads the image's layers and manifest to the `docker-hosted` registry. In the output, some layers may be uploaded while already-existing layers can be reused.

**Expected result:** A successful push with a manifest digest in the final output.

## 12. Verify the image in the Nexus UI

1. Return to the Nexus web interface.
2. Open **Browse**.
3. Select **`docker-hosted`**.
4. Locate the **`my-app`** image and its **`1.0`** tag.
5. Expand the content to inspect the image manifests and associated assets.

### Components, assets, and manifests

The tutor explains that Docker images are stored differently from simpler packages:

- **Image/component:** The named Docker image available in the registry.
- **Manifest:** Describes an image and points to the content needed to retrieve it.
- **Layers/assets:** The underlying image content stored by Nexus; layers can be shared between images when they are identical.

Nexus also exposes metadata such as image details, architecture, size, and build history where available.

## 13. Pull the image from the private registry

After logging in from an authorized Docker client:

```bash
docker pull 134.199.150.91:8083/my-app:1.0
```

**Why:** A developer, tester, or deployment server can download the exact version of the image that was published. The target machine also needs network access, trust/transport configuration, and any necessary credentials.

## 14. Query Nexus using the REST API

The tutor also demonstrates querying Nexus to see information about images in the Docker repository.

Use the **Nexus web/API port (8081)**, not the Docker registry connector (8083):

```bash
curl -u YOUR_NEXUS_USERNAME \
  "http://134.199.150.91:8081/service/rest/v1/components?repository=docker-hosted"
```

`curl -u YOUR_NEXUS_USERNAME` prompts for the password, avoiding a literal password in shell history. The result is JSON describing the components and assets visible to that Nexus account. If the repository contains many components, the API may return a continuation token requiring further requests.

**Security:** This command follows the tutor's HTTP lab pattern. For sensitive data or actual credentials, use an HTTPS endpoint or another approved encrypted transport.

## 15. How this fits into Jenkins CI/CD

The tutor's laptop demonstration simulates steps that a Jenkins pipeline can automate:

1. Checkout application code and its Dockerfile from Git.
2. Build the Docker image.
3. Authenticate to the private Docker registry using securely stored Jenkins credentials.
4. Tag the image with the private registry endpoint and version.
5. Push the image to Nexus.
6. Allow testing or deployment systems to pull the published image.

An illustrative command sequence is:

```bash
# Build from the application source directory
docker build -t my-app:1.0 .

# Create a Nexus-qualified tag
docker tag my-app:1.0 134.199.150.91:8083/my-app:1.0

# Authenticate securely in an approved TLS-enabled setup
# (interactive login is shown in this lecture)
docker login 134.199.150.91:8083

# Publish
docker push 134.199.150.91:8083/my-app:1.0
```

**Important:** Jenkins should not hardcode registry passwords in a Jenkinsfile or place them in command arguments. Use Jenkins credentials management and an approved HTTPS registry.

## 16. Common troubleshooting checks

| Symptom | What to check |
|---|---|
| Docker cannot connect to `:8083` | Docker connector enabled, correct port, Nexus listening, firewall routing |
| `docker login` fails | Nexus user/role permissions, Docker Bearer Token Realm, correct registry endpoint |
| `http: server gave HTTP response to HTTPS client` | The lab HTTP endpoint was not configured as an insecure registry in the **active Docker engine** |
| `denied` during push | Publishing privileges on `docker-hosted`; correct user and image destination |
| `docker push my-app:1.0` goes to wrong registry | Tag image with `HOST:PORT/NAME:TAG` and push that complete name |
| Image not visible in Nexus | Confirm push succeeded, repository is `docker-hosted`, and inspect Browse/components |
| Docker Desktop config change has no effect | Apply and restart the Docker engine; verify the CLI is using that engine |

## 17. Quick command reference

| Command | Purpose |
|---|---|
| `docker images` | List local Docker images |
| `docker login HOST:PORT` | Authenticate to private registry |
| `docker tag SOURCE TARGET` | Add a registry-qualified image name |
| `docker push HOST:PORT/my-app:1.0` | Publish image to Nexus |
| `docker pull HOST:PORT/my-app:1.0` | Download image from Nexus |
| `sudo ss -lntp` | Check ports listening on the Nexus server |
| `curl -u USER '.../service/rest/v1/components?repository=docker-hosted'` | Query Nexus image metadata |

## 18. Learning outcomes

By the end of this lecture, you should be able to explain:

- Why an image registry is necessary once an image needs to be shared beyond a developer's computer.
- Why **Docker (hosted)** is the right Nexus repository type for images built by the team.
- How a Nexus user, role, repository connector, and **Docker Bearer Token Realm** work together.
- Why Docker needs the registry hostname and port included in a private image name.
- How `docker tag`, `docker push`, and `docker pull` work.
- How layers, assets, and manifests appear in Nexus.
- How Jenkins could automate the same process.
- Why the HTTP/insecure-registry configuration from the lecture must not be treated as a production security pattern.

---

### Scope and evidence

This README is based on the supplied **Private Docker Repository** lecture transcript. The tutor's actual command outputs and exact role privilege selection were not provided as text. The server IP is adapted from the learner's earlier Nexus setup. These are documented implementation steps, **not evidence that each step has already been executed in the learner's environment**.
