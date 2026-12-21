# Docker — Installation, Docker Hub, Images, and First Containers

> **DevOps Bootcamp — Docker Module**  
> **Source:** Lecture transcript supplied by the learner.  
> **Scope:** Installing Docker Desktop, finding PostgreSQL images on Docker Hub, running PostgreSQL containers, inspecting running containers, understanding image layers, and distinguishing images from containers.

## Learning objectives

By the end of this lesson, I should be able to:

- Explain how Docker is installed on macOS, Windows, and Linux.
- Find a publicly available image on Docker Hub.
- Use `docker run` to download an image (if needed) and start a container.
- Explain the role of `-e` and the PostgreSQL password environment variable.
- Describe Docker image layers and why they can be reused.
- Use `docker ps` to see running containers.
- Explain the difference between a Docker **image** and a **container**.
- Understand how multiple versions of an application can run in separate containers.

---

## 1. Install Docker

The tutor demonstrated installing **Docker Desktop on macOS with an Apple Silicon chip**.

### Steps demonstrated

1. Go to the Docker download page.
2. Select the download matching the device (the tutor selected the macOS Apple-chip `.dmg`).
3. Open the downloaded `.dmg`.
4. Drag the Docker application into the **Applications** folder.
5. Open Docker Desktop and accept the terms and requested permissions.
6. Keep the default settings and select **Finish**.
7. Allow the Docker engine to start.
8. Verify that Docker is running using the Docker icon in the macOS menu bar. The menu provides controls such as pausing, restarting, or quitting the engine.

### Operating-system distinction

| Platform | Installation discussed |
| --- | --- |
| macOS (Apple Silicon / Intel) | Docker Desktop; choose the correct installer |
| Windows | Docker Desktop |
| Linux | Docker Engine can run natively; Docker Desktop is also an option in some Linux environments |

**In my lab:** The tutor used macOS. This lecture segment does **not** demonstrate a Windows, WSL, or native Linux installation command, so none is represented here as part of the lecture.

**Why the Docker engine matters:** It is the component that creates and manages containers. Docker Desktop provides a convenient way to run and manage Docker on the tutor's laptop.

---

## 2. Explore Docker Hub

The tutor opened **Docker Hub**, searched for **PostgreSQL**, and selected the **official PostgreSQL image**.

- Docker Hub is a public container image registry.
- A Docker Hub **repository** can provide multiple image versions (tags).
- The tutor deliberately selected an older PostgreSQL version for the first demo.
- Public images can ordinarily be pulled without signing in; private images require authorization.

In the official image documentation, the tutor found a sample `docker run` command that configures PostgreSQL using an environment variable.

> The precise PostgreSQL version tags used in the video were **not spoken in the supplied transcript**. Replace `<version>` in the examples below with a tag you select from the official image repository.

---

## 3. Run the first PostgreSQL container

### Command pattern shown by the tutor

```bash
docker run -e POSTGRES_PASSWORD='<lab-password>' postgres:<version>
```

**Do not use the literal `<lab-password>` or `<version>` placeholders.** Replace them with a test password and a selected PostgreSQL image tag. This is a learning example; do not reuse a real password or place production credentials in shell history.

### Command breakdown

| Part | Explanation |
| --- | --- |
| `docker` | Docker command-line client |
| `run` | Creates a container from an image and starts it |
| `-e` | Sets an environment variable inside the container |
| `POSTGRES_PASSWORD=...` | Supplies the PostgreSQL initialization password expected by the official image |
| `postgres` | Image repository name |
| `:<version>` | Image tag identifying the requested version |

### What happened when the tutor ran the command?

1. Docker checked whether the requested image existed locally.
2. Because it did not, the CLI reported that it was unable to find the image locally.
3. Docker automatically fetched the image from Docker Hub (`library/postgres`).
4. Separate image layers were downloaded, visible as multiple hashes/progress entries in the terminal.
5. After downloading the image, Docker created and started the container.
6. The terminal displayed PostgreSQL startup and initialization logs.
7. PostgreSQL eventually reported that the database system was **ready to accept connections**.

**Key distinction:** `docker run` does more than download. It **creates and starts** the container, and in this foreground example the application's logs appear in the terminal.

---

## 4. Understand Docker image layers

The tutor pointed out the separate layer hashes during download.

An image is assembled from reusable layers, which can contain application files, dependencies, and filesystem changes. Some layers may be identical between two image versions.

### Why layers help

Suppose I have already downloaded one PostgreSQL version and later start another:

```text
PostgreSQL image A          PostgreSQL image B
├── shared layer 1          ├── shared layer 1  (reused)
├── shared layer 2          ├── shared layer 2  (reused)
└── version-specific layer  └── new version-specific layer (downloaded)
```

Docker can reuse layers with identical content instead of transferring them again. This saves **download time, network bandwidth, and local storage**. Reuse is conditional: layers that actually differ still need to be fetched.

---

## 5. Inspect containers with `docker ps`

In a new terminal tab, the tutor ran:

```bash
docker ps
```

This lists **currently running containers** and shows information such as:

- Container ID
- Image and tag
- Command or entry point
- When the container was created
- Runtime status
- Exposed/published ports, when configured
- Container name

The tutor confirmed that the first PostgreSQL container was running.

**Extra clarification:** `docker ps -a` includes stopped containers too. This additional command is useful context; it was **not demonstrated** in the provided lecture segment.

---

## 6. Docker image vs Docker container

This distinction was a major teaching point.

| Image | Container |
| --- | --- |
| Packaged application artifact | An instance created from an image |
| Contains application files, dependencies, and image configuration | Has its own runtime state and environment |
| Can be pulled, stored, tagged, and shared | Can be started, stopped, inspected, and removed |
| Example: `postgres:<version>` | A PostgreSQL container created using that image |

**Simple analogy:** An **image** is like a reusable template; a **container** is an instance created from that template.

**Precision note:** A stopped container is still a container. It does not become an image when stopped; the tutor's “image vs running container” explanation is a useful first intuition, but technically container objects may exist in stopped states.

---

## 7. Run two PostgreSQL versions simultaneously

The tutor launched a second PostgreSQL container using a different image tag:

```bash
docker run -e POSTGRES_PASSWORD='<lab-password>' postgres:<other-version>
```

The second run demonstrated that:

1. Docker searched for the second image locally.
2. It downloaded layers that were not already present.
3. Layers shared with the first PostgreSQL image could be reused.
4. The second PostgreSQL container started independently of the first.
5. Running `docker ps` showed **two PostgreSQL containers**, each based on a different image version.

The tutor emphasized that separate container environments make it easy to run different versions of the same application without installing each version directly on the host.

> **Port clarification:** The lecture did not yet cover port mapping. Two containers may run independently without host port conflicts, but if both are later published onto the host, they must not claim the same host IP/port combination. Port mapping is covered later in the Docker module.

---

## Commands demonstrated

| Command | Purpose |
| --- | --- |
| `docker run -e POSTGRES_PASSWORD='<lab-password>' postgres:<version>` | Pull the image if needed, create and start a PostgreSQL container |
| `docker ps` | List running containers |
| `docker run -e POSTGRES_PASSWORD='<lab-password>' postgres:<other-version>` | Start a second PostgreSQL version in another container |

**Not demonstrated in this segment:** `docker pull`, `docker stop`, `docker rm`, volume persistence, background mode (`-d`), host port publishing (`-p`), Dockerfiles, and Docker Compose. Those should be documented as separate lessons when covered.

---

## Key takeaways

1. The tutor installed and started Docker Desktop on macOS; Linux can run Docker Engine natively.
2. Docker Hub hosts images that can be downloaded and run with Docker CLI commands.
3. `docker run` automatically pulls a missing image before creating and starting a container.
4. `-e` passes environment variables, as shown by `POSTGRES_PASSWORD`.
5. Docker images consist of layers; identical layers can be reused between images.
6. **Image ≠ container:** an image is a reusable package; a container is an instance created from it, whether running or stopped.
7. `docker ps` lists running containers.
8. Different versions of the same application can run in separate containers on one machine.

## Learning checklist

- [x] Follow the tutor's Docker Desktop installation walkthrough
- [x] Identify the official PostgreSQL image on Docker Hub
- [x] Understand the `docker run` example and environment-variable syntax
- [x] Understand image downloading and layer reuse
- [x] Understand `docker ps`
- [x] Explain image vs container
- [x] Follow the two-version PostgreSQL demonstration
- [ ] Verify the commands in my own Docker environment (not confirmed in the supplied transcript)

---

**Documentation note:** This README records the **lecture demonstration**, not a claim that I personally installed Docker or executed these commands. Exact image tags and credentials were not provided in the narration and have deliberately not been invented.
