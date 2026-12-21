# Build My Own Docker Image

> **DevOps Bootcamp — Docker**  
> Practical lecture notes: packaging a JavaScript/Node.js application into a Docker image.

## Objective

After developing and testing a Node.js application locally alongside MongoDB, package the application into a reusable Docker image. This reproduces the image-building part of a CI pipeline such as Jenkins: commit the application and its `Dockerfile`, build the image, and eventually push it to a container registry for testing or deployment.

**Scope:** This lecture demonstrates building and running the image locally. Pushing an image to a registry and running all services together with Docker Compose were discussed as subsequent steps, not demonstrated here.

## 1. How image building fits into CI/CD

```text
Develop and test Node.js application
              |
       Commit code to Git
              |
      Jenkins / CI checkout
              |
   Build image using Dockerfile
              |
       my-app:1.0 image
              |
     Push to image registry
              |
Testers and deployment hosts pull and run it
```

The lecturer performs the build manually on a laptop to illustrate the work a CI server could perform automatically.

## 2. What is a Dockerfile?

A `Dockerfile` is a text file containing instructions for constructing a Docker image. In this example, the application runs on Node.js, so a prebuilt Node image is a convenient base. It already contains the Node runtime.

| Instruction | What it does | When it takes effect |
|---|---|---|
| `FROM` | Selects the base image | Image build |
| `ENV` | Sets an environment variable in the image configuration | Build and running containers |
| `RUN` | Executes a command while building the image | Image build |
| `COPY` | Copies files from the build context into the image | Image build |
| `WORKDIR` | Changes the working directory for later instructions and the default container process | Build and runtime configuration |
| `CMD` | Provides the default command when a container starts | Container startup |

**Important distinction:** `RUN` runs at build time; `CMD` supplies the default startup command. `CMD` is not the same as the separate Dockerfile instruction `ENTRYPOINT`.

The default Dockerfile name is exactly **`Dockerfile`**, capital D, without a file extension.

## 3. Understand image inheritance and layers

The lecturer opened the official Node image definition to demonstrate that even official images are constructed using Dockerfiles. An Alpine-based Node image can be visualized as:

```text
Your app image: my-app:1.0
        |
Node.js runtime image: node:<version>-alpine
        |
Alpine Linux base image
```

Images can reuse unchanged layers across builds and downloads. The exact Node version used in the lecture was not stated aloud, so the examples below mark it as a value you must choose.

## 4. Create the initial Dockerfile

In the application project directory, create a file named `Dockerfile`.

The tutor's initial version conceptually followed this pattern:

```dockerfile
FROM node:<chosen-version>

ENV MONGO_DB_USERNAME=admin
ENV MONGO_DB_PWD=password

RUN mkdir -p /home/app
COPY . /home/app

CMD ["node", "server.js"]
```

**What this does:**

- `FROM` provides Node.js inside the image.
- `ENV` sets demo variables inside the image.
- `RUN mkdir` creates `/home/app` in the *image filesystem*, not on your laptop.
- `COPY . /home/app` copies files from the current build context to the image.
- `CMD` attempts to start `server.js` when the container runs.

**Security note:** The lecture used example credentials for demonstration. Do not bake real passwords into `ENV`, a Dockerfile, or a publicly shared image. Supply secrets using an approved runtime secret mechanism.

## 5. Build the image

From the directory containing the Dockerfile:

```bash
docker build -t my-app:1.0 .
```

| Argument | Explanation |
|---|---|
| `docker build` | Builds an image from a Dockerfile |
| `-t` | Sets the image name and tag |
| `my-app:1.0` | Name `my-app`, tag `1.0` |
| `.` | Uses the current directory as the build context; Docker finds `Dockerfile` there by default |

Docker fetches missing base-image layers, executes the build instructions, and produces the new image. Check it with:

```bash
docker images
```

The expected result is an image entry named `my-app` with tag `1.0`.

## 6. Run the image and identify the initial error

```bash
docker run my-app:1.0
```

The tutor encountered an error because the Node process could not locate `server.js`: the application was copied to `/home/app`, but the image did not set that location as its working directory.

**Fix:** Add `WORKDIR /home/app` before the commands that depend on that directory.

Also add `RUN npm install` to install the application's dependencies in the image rather than relying on a host-created `node_modules` directory.

## 7. Improve the Dockerfile

The lecturer then organized the project so only the application source would be copied into the image:

```text
project/
├── Dockerfile
└── app/
    ├── server.js
    ├── index.html
    ├── package.json
    └── images/
```

The tutor's final demonstrated approach is represented by:

```dockerfile
FROM node:<chosen-version>

ENV MONGO_DB_USERNAME=admin
ENV MONGO_DB_PWD=password

RUN mkdir -p /home/app
WORKDIR /home/app

COPY app/ .
RUN npm install

CMD ["node", "server.js"]
```

**Why each change matters:**

- `WORKDIR /home/app`: `node server.js` now runs from the directory containing `server.js`.
- `COPY app/ .`: copies the contents of the project's `app/` directory, rather than the entire repository.
- `RUN npm install`: installs the Node dependencies during image construction.

After these changes, the tutor rebuilt the image and saw the application start with a message indicating that it was listening on **port 3000**.

### Practical improvement beyond the lecture: reproducible dependency installation

The tutor said that `npm install` creates dependencies during the build and showed a generated `package-lock.json`. For real projects, it is preferable to **commit your existing `package-lock.json`**, exclude the host's `node_modules/`, and use `npm ci` to install the locked dependency versions.

For example, a production-oriented sequence could be:

```dockerfile
FROM node:<pinned-supported-version>
WORKDIR /home/app
COPY app/package*.json ./
RUN npm ci --omit=dev
COPY app/ ./
CMD ["node", "server.js"]
```

This is **additional guidance**, not the exact Dockerfile demonstrated in the lecture. It assumes the application has a valid `package-lock.json` and does not require development dependencies at runtime.

You can also use a `.dockerignore` file to avoid sending `node_modules`, secrets, `.git`, and unrelated files to the build context.

## 8. Rebuild after editing the Dockerfile

When you modify a Dockerfile, rebuild the image:

```bash
docker build -t my-app:1.0 .
```

The tutor demonstrated deleting the old container and image before rebuilding:

```bash
docker ps -a
# Stop a running container if necessary:
docker stop <container-id>
docker rm <container-id>
docker rmi my-app:1.0
```

**Clarification:** Removing the image first is not normally required. Rebuilding can update the `my-app:1.0` tag. However, any existing container still uses the image from which it was created; recreate the container to use the rebuilt image. An image cannot generally be removed while an existing container depends on it without first removing the container or using other deletion mechanisms.

## 9. Run and verify the corrected image

Start the rebuilt image:

```bash
docker run my-app:1.0
```

In another terminal, list running containers and inspect the logs:

```bash
docker ps
docker logs <container-id>
```

The tutor's successful output indicated:

```text
App listening on port 3000
```

**Note:** This demonstration did not include publishing the application port to the host. If you later need to open the app from your laptop browser, you can use a port mapping such as `-p 3000:3000`, provided your app listens on the appropriate interface inside the container.

## 10. Open a terminal inside the running container

The tutor initially tried Bash, but the chosen image did not provide it. A POSIX shell was available:

```bash
docker exec -it <container-id> /bin/sh
```

Inside the container, inspect the environment and copied files:

```bash
pwd
ls
env
cd /home/app
ls
```

The tutor verified that `/home/app` held the JavaScript application files, the installed `node_modules/`, and the package-lock file generated by the build's `npm install` step. Only the relevant `app/` contents were copied into the final image.

Exit the container shell without stopping the running app:

```bash
exit
```

## 11. `RUN` vs `CMD` — quick comparison

| `RUN` | `CMD` |
|---|---|
| Executes during `docker build` | Defines command executed when a container starts |
| Used to prepare the filesystem and install packages | Used to launch the main application |
| Example: `RUN npm install` | Example: `CMD ["node", "server.js"]` |
| Can appear multiple times | Only the last `CMD` is effective in a Dockerfile |

## 12. Where Docker Compose fits

The Node.js application previously ran on the host while MongoDB and Mongo Express ran in Docker containers. The lecturer's next step is to run **all three** as containers and manage their network, ports, and environment through Docker Compose:

```text
Docker Compose (future setup)
├── Node.js application container
├── MongoDB container
└── Mongo Express container
```

Compose configuration and publishing the image to a registry were not implemented in this lecture section.

## 13. Command reference

| Command | Purpose |
|---|---|
| `docker build -t my-app:1.0 .` | Build a tagged Docker image from the local Dockerfile |
| `docker images` | List images stored locally |
| `docker run my-app:1.0` | Create and start a container from the image |
| `docker ps` | Show running containers |
| `docker ps -a` | Show running and stopped containers |
| `docker logs <container-id>` | Inspect container output |
| `docker exec -it <container-id> /bin/sh` | Open an interactive shell in a running container |
| `docker stop <container-id>` | Stop a running container |
| `docker rm <container-id>` | Remove a container |
| `docker rmi my-app:1.0` | Remove the tagged local image when it is no longer in use |

## 14. Troubleshooting observed during the demonstration

| Issue | Cause | Resolution |
|---|---|---|
| `server.js` not found | Wrong default working directory | Add `WORKDIR /home/app`, then rebuild |
| Dependencies missing | Application packages not installed inside image | Add `RUN npm install` |
| `bash` not found in container | Selected base image does not provide Bash | Use `/bin/sh` when available |
| Cannot remove image | Existing container still references it | Stop and remove the relevant container first |
| Unnecessary files copied | `COPY .` copied the whole project context | Move runtime files into `app/` and use `COPY app/ .` |

## 15. Key takeaways

1. A Dockerfile defines how to package an application and its dependencies.
2. Building an image locally is similar to an image build performed by Jenkins or another CI service.
3. `FROM` selects the runtime foundation; `COPY` adds application files; `RUN` installs dependencies; `CMD` starts the application.
4. `WORKDIR` avoids path errors when launching the server.
5. Rebuild the image after Dockerfile changes and recreate containers to use the updated image.
6. Inspect the running container with `docker logs` and `docker exec`.
7. Docker registries let other developers and deployment servers retrieve the finished image; publishing was not part of this demonstrated segment.

---

**Source note:** Based on the supplied Docker lecture transcript. Exact Node base-image version and pasted source files were not available in spoken text; placeholder versions and reconstructed snippets are explicitly identified. Technical corrections and improved production practices are labeled separately.
