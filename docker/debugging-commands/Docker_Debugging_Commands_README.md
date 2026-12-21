# Docker Debugging Commands

> **DevOps Bootcamp — Docker**  
> Lecture notes based on the tutor's Redis demonstration. Commands are explained in the sequence covered in the lecture. The Redis image version used for the older container was not specified, so it is shown as a placeholder.

## Learning objectives

By the end of this lecture, you should be able to:

- Review essential Docker commands for images and containers.
- Inspect logs when an application in a container is not working.
- Give containers recognizable names.
- Open an interactive shell inside a running container to inspect files and environment variables.
- Distinguish `docker run` from `docker start`.

## 1. Review: basic Docker commands

The tutor begins by reviewing commands already covered in the previous Docker lesson.

| Command | What it does |
|---|---|
| `docker pull redis` | Downloads the Redis image from a registry such as Docker Hub. |
| `docker run redis` | Creates and starts a new container; downloads the image first if it is not available locally. |
| `docker start <container>` | Starts an existing, stopped container. |
| `docker stop <container>` | Stops a running container. |
| `docker run -d redis` | Creates and starts a container in detached mode. |
| `docker run -p 6000:6379 redis` | Publishes container port `6379` on host port `6000`. |
| `docker ps` | Shows running containers. |
| `docker ps -a` | Shows all containers, including stopped containers. |
| `docker images` | Lists images stored locally. |

### Why review images and containers?

An **image** is the packaged application and its dependencies. A **container** is an instance created from an image, with its own filesystem view, process environment, and configuration.

**Technical clarification:** `docker run` is not literally `docker pull` plus `docker start`: it creates a *new* container, whereas `docker start` starts an *existing* container. Docker will pull a missing image as part of `docker run` when needed.

The tutor also notes that `docker images` and `docker ps -a` help identify old images and containers that may eventually be cleaned up. No deletion commands are demonstrated in this lecture.

## 2. Debugging with `docker logs`

### Scenario

Two Redis containers are running, but an application cannot connect to one of them. Instead of guessing at the cause, check what the Redis process is reporting.

First list running containers:

```bash
docker ps
```

Then inspect a container's logs using its **ID**:

```bash
docker logs <container-id>
```

Or inspect them using its **name**:

```bash
docker logs <container-name>
```

**Why this helps:** Application logs can reveal startup failures, incorrect configuration, and other reported errors. The tutor demonstrates displaying the Redis container's logs to investigate its behaviour.

## 3. Assign a custom name with `--name`

By default, Docker gives containers automatically generated names. The tutor recommends choosing meaningful names when working with multiple containers so you do not need to remember their IDs.

### Older Redis version

```bash
docker run -d -p 6001:6379 --name redis-older redis:<older-version>
```

### Latest Redis version

```bash
docker run -d -p 6000:6379 --name redis-latest redis:latest
```

Replace `<older-version>` with an actual available Redis image tag. The tutor did not state that exact tag.

| Option or argument | Meaning |
|---|---|
| `-d` | Runs the container in detached mode, returning the terminal to you. |
| `-p 6001:6379` | Maps **host port 6001** to **container port 6379**. |
| `--name redis-older` | Assigns a readable name to the new container. |
| `redis:<older-version>` | Specifies the image and its chosen version tag. |

Both Redis containers can listen on port `6379` internally because they have isolated network environments. They must use **different host ports** if both publish the same container port on the same host address.

Check the result:

```bash
docker ps
```

You should see the two names and their distinct host port bindings.

**Important:** Every `docker run` command creates a *new* container. If you previously created a container with the same name, you must choose another name or manage the existing container rather than creating a duplicate.

## 4. Inspect the container from the inside with `docker exec`

Logs do not always give you enough information. You might need to check a configuration file, list directories, or inspect environment variables.

The tutor uses `docker exec` to start a terminal session inside a **running** Redis container.

```bash
docker exec -it redis-latest bash
```

Or use a container ID:

```bash
docker exec -it <container-id> bash
```

### What the command means

| Part | Explanation |
|---|---|
| `docker exec` | Runs a command in an existing running container. |
| `-i` | Keeps standard input open, so you can type commands. |
| `-t` | Allocates a pseudo-terminal for an interactive shell experience. |
| `redis-latest` | The running container to inspect. |
| `bash` | Starts the Bash shell inside the container, if installed. |

The prompt changes to indicate you are inside the container. The tutor then demonstrates inspecting the container's own filesystem and environment.

```bash
pwd
ls
cd /home
ls
env
```

These commands let you:

- `pwd`: print the current working directory.
- `ls`: list files and directories.
- `cd /home`: change into the `/home` directory.
- `env`: list environment variables, useful for checking configuration.

Be careful when inspecting environment variables: they may contain passwords or tokens. Do not copy sensitive values into logs, screenshots, GitHub, or chat.

To leave the container shell:

```bash
exit
```

This exits your interactive shell; it does **not** normally stop the Redis service that was already running in the container.

### Lightweight images may not include Bash

The tutor explains that many containers are built on lightweight Linux images, so familiar commands such as `curl` may not be installed. Some containers do not have `bash`, either.

A practical alternative **when `sh` is available** is:

```bash
docker exec -it redis-latest sh
```

The exact tools available depend on the container image.

## 5. The difference between `docker run` and `docker start`

This is the final concept the tutor emphasizes.

### `docker run`: create a new container

```bash
docker run -d -p 6000:6379 --name redis-latest redis:latest
```

This creates a new Redis container and saves the settings chosen at creation time:

- Image and image version.
- Container name.
- Host-to-container port binding.
- Detached-mode behaviour for the initial invocation.
- Any additional settings supplied when it was created.

### `docker stop`: stop that container

```bash
docker stop redis-latest
```

### `docker start`: restart the same container

```bash
docker start redis-latest
```

The container retains the name, port mapping, and other configuration established when it was created. You do not need to type all the `docker run` options again.

View stopped containers with:

```bash
docker ps -a
```

| `docker run` | `docker start` |
|---|---|
| Creates a **new** container from an image. | Starts an **existing** stopped container. |
| Takes the image name as an argument. | Takes an existing container name or ID. |
| Allows you to configure initial settings such as `--name` and `-p`. | Reuses the saved container configuration. |
| Example: `docker run -d --name redis-latest redis` | Example: `docker start redis-latest` |

## 6. Practical troubleshooting workflow

This short workflow is derived from the tutor's demonstration:

1. **Find the container:** `docker ps` (or `docker ps -a` if it has stopped).
2. **Inspect its output:** `docker logs <container-name>`.
3. **Open its shell if more investigation is needed:** `docker exec -it <container-name> bash` (or `sh`, if available).
4. **Inspect its environment:** check relevant files, directories, and environment variables without disclosing secrets.
5. **Exit the shell:** `exit`.
6. **Restart an existing stopped container if appropriate:** `docker start <container-name>`.

## 7. Command quick-reference

```bash
# List running containers
docker ps

# Include stopped containers
docker ps -a

# Show downloaded images
docker images

# Inspect logs by name
docker logs redis-latest

# Create a new named Redis container with a host-port binding
docker run -d -p 6000:6379 --name redis-latest redis:latest

# Create a second named container (choose an actual older tag)
docker run -d -p 6001:6379 --name redis-older redis:<older-version>

# Get a shell in a running container
docker exec -it redis-latest bash

# Stop an existing container
docker stop redis-latest

# Restart the same container
docker start redis-latest
```

> **Note:** The commands above are examples to run in a suitable Docker lab. The `--name` values must be unique among existing containers, and the `<older-version>` placeholder must be replaced before execution.

## 8. Key takeaways

- `docker logs` helps diagnose problems by displaying an application's container logs.
- You can refer to containers by **name or ID** in many Docker commands.
- `--name` makes multiple containers easier to manage.
- `docker exec -it` lets you investigate a running container interactively.
- Container filesystems and environment variables are distinct from the host's view.
- Lightweight container images often omit utility programs.
- **`docker run` creates a new container; `docker start` starts an existing one.**

---

**Source:** Docker debugging commands lecture transcript supplied by the learner. Additional technical clarifications are explicitly identified where relevant.
