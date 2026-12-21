# Docker Basic Commands — Images, Containers, and Port Binding

> **DevOps learning notes**  
> **Lecture:** Basic Docker Commands  
> **Demonstration application:** Redis

## Objective

Learn the practical commands needed to download Docker images, create and manage containers, run different application versions, and make a containerized service accessible through host-to-container port mapping.

This README follows the supplied lecture transcript. Where the instructor did not state an exact Redis image tag, a placeholder is used instead of inventing one.

## 1. Docker Image vs Docker Container

An **image** is the packaged application artifact. A **container** is an instance created from that image, with its own runtime environment.

A container provides an isolated view of resources such as:

- **Filesystem:** where the application can store files, logs, and configuration (subject to container storage and volume configuration).
- **Environment variables:** settings the application receives while running.
- **Networking:** an isolated network environment with ports on which processes can listen.

A container is not simply an image. Multiple containers can be created from one image, and containers can exist in a stopped state.

**In this lecture:** The instructor uses Redis to demonstrate the distinction. A Redis image downloaded from Docker Hub is not yet a running Redis server. Running the image creates and starts a container.

## 2. Docker Hub and Image Tags

[Docker Hub](https://hub.docker.com/) hosts images, including official Redis images.

```bash
docker pull redis
```

**What it does:** Downloads the `redis:latest` image if needed. Image layers are downloaded and stored locally.

```bash
docker images
```

**What it does:** Lists local images. The instructor points out details such as the repository/image name, tag, image ID, and image size.

### Tags and versions

```bash
docker pull redis:<tag>
```

- `redis` is the image name.
- `<tag>` identifies a selected image tag or release.
- If no tag is specified, Docker uses the tag `latest` by default. **`latest` is a tag, not a guarantee that the image is the newest or the best version for your application.**

The instructor illustrates using both the default Redis image and an older Redis version; the exact older tag was not spoken.

## 3. Create and Start a Container

```bash
docker run redis
```

**What it does:** Creates a new container from the Redis image and starts it.

If the image is not available locally, Docker first downloads it and then starts the container.

The instructor shows Redis startup output directly in the terminal because this runs in **attached mode** by default. Pressing `Ctrl+C` in the demonstration stops the Redis process and container.

**Clarification:** `docker run` is conceptually closer to **create + start**, not `docker pull` + `docker start` of an existing container. The instructor uses the latter as an informal explanation of its combined behavior.

## 4. List Running and Stopped Containers

### Show running containers

```bash
docker ps
```

Shows running containers, including their container IDs, image names, commands, status, and port information.

### Show all containers

```bash
docker ps -a
```

Shows running **and stopped** containers. This is useful when you need to find an old container ID and restart it later.

## 5. Attached Mode vs Detached Mode

### Attached mode

```bash
docker run redis
```

The terminal displays the application output and remains attached to the process.

### Detached mode

```bash
docker run -d redis
```

- `-d` stands for **detached**.
- Docker starts the container in the background and returns its container ID.
- **The container continues running**; only your terminal is detached from it.

Check its state with:

```bash
docker ps
```

## 6. Stop and Restart an Existing Container

Find the running container ID:

```bash
docker ps
```

Stop it:

```bash
docker stop <container-id>
```

List all containers, including the stopped one:

```bash
docker ps -a
```

Restart the **same** container:

```bash
docker start <container-id>
```

You can generally use a unique leading portion of a container ID rather than typing its entire value.

### `docker run` vs `docker start`

| Command | What happens |
| --- | --- |
| `docker run redis` | Creates a **new** container and starts it. |
| `docker start <container-id>` | Starts an **existing, stopped** container. |

The instructor notices several containers in the listing because each new `docker run` command created another container.

## 7. Run Different Versions of Redis

You can run containers from different Redis image tags on the same machine:

```bash
docker run -d redis

docker run -d redis:<older-tag>
```

If the second image isn't available locally, Docker downloads its missing layers. Layers identical to those already stored locally can be reused.

Both Redis containers can internally listen on port **6379** without conflicting because they have separate container network environments.

## 8. Understand Host and Container Ports

The instructor explains that a running container may listen on an internal port, but that does **not** automatically make the service available through a port on your laptop.

For the Redis example:

- **Container port:** `6379` (the Redis process listens here inside each container).
- **Host port:** The port on your laptop used to reach the service from the host.

Docker can bind a host port to a container port when the container is created.

### Port mapping syntax

```bash
docker run -p HOST_PORT:CONTAINER_PORT IMAGE
```

Here `-p` is short for `--publish`.

### First Redis container

```bash
docker run -d -p 6000:6379 redis
```

This maps:

```text
Laptop / host port 6000
           |
           v
Redis container port 6379
```

### Second Redis container

```bash
docker run -d -p 6001:6379 redis:<older-tag>
```

This maps:

```text
Laptop / host port 6001
           |
           v
Other Redis container port 6379
```

### Both containers together

```text
                     YOUR LAPTOP

Host port 6000 -----------------> Redis container A :6379

Host port 6001 -----------------> Redis container B :6379
```

Both containers listen on **6379 inside their respective environments**. Their **host-side ports must be different** when published on the same host IP address.

Verify the mappings:

```bash
docker ps
```

### Why not use `6000:6379` for both?

If the first container already occupies host port 6000, attempting to publish a second container on that same host IP and port results in a **port already allocated / address in use** error. Choose another available host port, such as 6001.

**Clarification:** Without `-p`, a container may still communicate with other containers on an appropriate Docker network. The key point of this demonstration is host-to-container accessibility.

### Optional local-only binding

For a Redis service used solely by tools on your laptop, a more restrictive bind can be helpful:

```bash
docker run -d -p 127.0.0.1:6000:6379 redis
```

This binds the host-facing port to loopback rather than generally exposing it on every host interface. This is a **practical security clarification**, not a command demonstrated in the lecture.

## 9. Docker Command Reference

| Command | Purpose |
| --- | --- |
| `docker pull redis` | Download the default Redis image. |
| `docker pull redis:<tag>` | Download a selected Redis image tag. |
| `docker images` | List local Docker images. |
| `docker run redis` | Create and start Redis in attached mode. |
| `docker run -d redis` | Create and run Redis in detached mode. |
| `docker ps` | List running containers. |
| `docker ps -a` | List all containers, including stopped ones. |
| `docker stop <container-id>` | Stop a running container. |
| `docker start <container-id>` | Start an existing stopped container. |
| `docker run -d redis:<tag>` | Create a container from a specific Redis version. |
| `docker run -d -p 6000:6379 redis` | Map host port 6000 to container port 6379. |
| `docker run -d -p 6001:6379 redis:<tag>` | Run another Redis version through host port 6001. |

## 10. Important Takeaways

1. **Image vs container:** The image is the artifact; the container is an instance created from it.
2. **Docker Hub stores images**, not running containers.
3. **Tags select image versions**. Omitting a tag usually means the `latest` tag.
4. **`docker run` creates a new container**; **`docker start` reuses an existing container**.
5. **`docker ps` shows running containers**; **`docker ps -a` also includes stopped ones**.
6. **`-d` means detached**, not stopped.
7. **`-p HOST:CONTAINER` publishes a container port on the host**.
8. Two Redis containers can both listen on internal port **6379**, as long as conflicting host bindings are avoided.

## 11. Practice Checklist

- [ ] Download Redis using `docker pull redis`.
- [ ] Inspect local images with `docker images`.
- [ ] Start a Redis container in attached mode.
- [ ] Start a Redis container in detached mode.
- [ ] Stop a container and locate it with `docker ps -a`.
- [ ] Restart the existing stopped container using `docker start`.
- [ ] Start two Redis versions in separate containers.
- [ ] Bind them to different host ports (`6000` and `6001`).
- [ ] Confirm the container statuses and port mappings with `docker ps`.

---

**Source:** Notes based on the user's supplied *Basic Docker Commands* lecture transcript. Commands reflect the demonstrations unless explicitly marked as clarifications or examples; exact Redis version tags not stated by the tutor have been left as placeholders.
