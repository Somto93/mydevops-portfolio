# Deploying a Node.js Application with Docker Compose and a Private Nexus Registry

> **DevOps lecture notes and hands-on lab**  
> **Environment:** Windows + WSL Ubuntu, Docker Engine, Nexus Repository Manager, Node.js, MongoDB and Mongo Express  
> **Goal:** Simulate deploying a previously built and published application to a development server.

## 1. What this lecture covers

The tutor demonstrated the **deployment** stage of a basic containerized application workflow. The Node.js application had already been developed, packaged as a Docker image, and pushed to a private Nexus Docker registry. A development environment then uses **Docker Compose** to start three cooperating containers:

| Service | Source of image | Purpose | Container port |
|---|---|---|---|
| Node.js application (`my-app`) | **Private Nexus registry** | Serves the profile/application UI | `3000` |
| MongoDB (`mongodb`) | **Docker Hub** | Stores application data | `27017` |
| Mongo Express (`mongo-express`) | **Docker Hub** | Provides a browser-based database admin interface | `8081` |

**Key distinction:** In the lecture, the “development server” was *simulated locally*. Docker Compose is also useful on actual development/integration hosts, but the tutorial was not a demonstration of a complete production deployment.

### Workflow

```text
Developer updates Node.js app
          |
          v
Build Node.js Docker image (tag 1.0)
          |
          v
Push image to Nexus private Docker registry
          |
          v
Development environment logs in to Nexus
          |
          v
Docker Compose pulls:
  - Node.js image from Nexus
  - MongoDB from Docker Hub
  - Mongo Express from Docker Hub
          |
          v
Docker Compose creates a shared network and starts services
          |
          v
Testers/developers open the app and Mongo Express
```

## 2. Learning objectives

By the end of this lab, you should be able to:

1. Explain why the private image requires a **fully qualified registry address**.
2. Authenticate the Docker client to a private registry before deployment.
3. Define multiple services in a Docker Compose YAML file.
4. Explain **host ports versus container ports**.
5. Update application-to-database connections to use **Compose service names**, not `localhost`.
6. Rebuild and push the application image after application code changes.
7. Start, inspect, troubleshoot and stop a Compose-based application.
8. Explain why data disappears when a MongoDB container is recreated without persistent storage.

## 3. Prerequisites

- Docker Engine and the `docker compose` plugin available on the machine running the deployment.
- A running private Nexus Docker hosted registry with the Docker HTTP connector on port `8083`.
- A Nexus account with permission to pull images; push permission is also needed to publish them.
- A previously built Node.js app image, with the Node.js server listening on port `3000`.
- A Compose file on the machine where the application will run.

**Lab-specific registry endpoint:** `134.199.150.91:8083`  
**Illustrative image reference:** `134.199.150.91:8083/my-app:1.0`

> **Important:** `my-app:1.0` represents the repository/image/tag combination used in these notes. Check **Nexus → Browse → Docker hosted repository** to confirm the actual pushed image name and tag before deploying.

### Check Docker

```bash
docker --version
docker compose version
docker info
```

Docker Engine is not itself a browser UI. In this lab, Mongo Express is the web UI for MongoDB.

## 4. Understand Docker image names

When you write:

```yaml
image: mongo:7
```

Docker understands that the image comes from Docker Hub (equivalent to the official Docker Hub Mongo image).

But when your own image is stored in a private registry, an unqualified name such as:

```yaml
image: my-app:1.0
```

would ordinarily be resolved against Docker Hub, **not Nexus**.

Instead, specify the full registry address:

```yaml
image: 134.199.150.91:8083/my-app:1.0
```

**Breakdown:**

| Part | Meaning |
|---|---|
| `134.199.150.91` | Nexus server public IP in this lab |
| `8083` | Nexus Docker registry connector port, **not** the Nexus web UI port `8081` |
| `my-app` | Name of the image repository/path in the registry |
| `1.0` | Image tag to deploy |

A Docker registry's `/v2/` API is different from the main Nexus administrative website.

## 5. Why login is required

The private image requires permission to pull:

```bash
docker login 134.199.150.91:8083
```

Enter your **Nexus Docker registry** username and password/token, rather than your Ubuntu SSH account credentials (unless you explicitly created matching Nexus credentials).

The public official `mongo` and `mongo-express` images do **not normally require** `docker login` for ordinary pulls, though Docker Hub may apply rate limits.

> **Security:** This tutorial's Nexus connector uses **HTTP**, which is not secure transport. The Docker daemon needs an `insecure-registries` exception to talk to it. Authentication credentials and image traffic may be exposed on the network. Use disposable training credentials, restrict firewall access, and migrate to **HTTPS/TLS** for real environments.

### WSL Ubuntu: configure the local Docker daemon for the HTTP lab registry

The tutor described Docker Desktop settings. In this lab, `dockerd` has been observed running directly in WSL Ubuntu. **Confirm which daemon your Docker CLI is using before making changes**:

```bash
docker context ls
docker info --format '{{.OperatingSystem}}'
```

If Docker Engine is installed directly in WSL Ubuntu, inspect `/etc/docker/daemon.json`:

```bash
sudo cat /etc/docker/daemon.json
```

If absent or empty, the following is a minimal example:

```json
{
  "insecure-registries": ["134.199.150.91:8083"]
}
```

If the file already contains configuration, **merge this key into the existing JSON**; do not discard other settings.

Validate and restart the daemon:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
sudo systemctl restart docker
```

Restarting Docker may interrupt the running MongoDB/Mongo Express containers.

Verify the change:

```bash
docker info | grep -A 10 'Insecure Registries'
```

Expected to include `134.199.150.91:8083`.

If you are actually using **Docker Desktop's daemon**, change **Docker Desktop → Settings → Docker Engine**, not WSL's standalone `/etc/docker/daemon.json`, then Apply & Restart.

## 6. Why `localhost` must change inside the application

The tutor originally had the Node.js app connect to MongoDB on `localhost` with a mapped port while developing locally. That changes when **both applications run in separate containers**.

Inside the **Node.js container**, `localhost` refers to the **Node.js container itself**, not the MongoDB container or WSL host.

Docker Compose automatically provides networking and DNS by **service name**. If the database service is called `mongodb`, the application connects to:

```text
mongodb:27017
```

For MongoDB authentication, an illustrative URI is:

```text
mongodb://admin:password@mongodb:27017/?authSource=admin
```

The exact URI depends on the credentials and database configuration you choose.

**Crucial correction/clarification:** The service name does *not* eliminate the port requirement from a MongoDB connection string; the default MongoDB port is **27017**, and you can specify it explicitly. For container-to-container communication, use the **container port**, not a host-published port such as `27018`.

### Example Node.js change (adapt to the actual app)

The lecture mentions switching to a Docker Compose Mongo URL variable, but does **not** provide the complete source file or exact variable definition. The following is an **illustrative implementation, not a verbatim excerpt**:

```js
const mongoUrl = process.env.MONGO_URL || 'mongodb://localhost:27017';
// Pass mongoUrl to the existing MongoDB driver connection code.
```

Then the Compose file passes `MONGO_URL` with the hostname `mongodb`.

**Do not simply paste the example into an unknown Node.js codebase.** Locate the existing MongoDB client connection and update the variable it actually uses. Also confirm whether it enables database authentication.

## 7. Example `compose.yaml` for this lab

> **Example reconstructed from the tutor's explanation, not the tutor's original YAML.** The transcript specifies the three services, registry sources, the app's `3000:3000` port, and name-based database connectivity, but **does not show the full YAML**. The settings below are one practical implementation. Change names, credentials and variables as appropriate for your application.

Create a project directory on WSL Ubuntu:

```bash
mkdir -p ~/devops-labs/compose-deployment
cd ~/devops-labs/compose-deployment
nano compose.yaml
```

Example:

```yaml
services:
  mongodb:
    image: mongo:7
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_ROOT_PASSWORD}
    # MongoDB is reachable by other Compose services as mongodb:27017.
    # For this lab, do not publish its database port unless you need host access.

  mongo-express:
    image: mongo-express:1.0.2
    depends_on:
      - mongodb
    ports:
      - "127.0.0.1:8082:8081"
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://admin:${MONGO_ROOT_PASSWORD}@mongodb:27017/?authSource=admin
      ME_CONFIG_BASICAUTH_ENABLED: "true"
      ME_CONFIG_BASICAUTH_USERNAME: ${MONGO_EXPRESS_USER}
      ME_CONFIG_BASICAUTH_PASSWORD: ${MONGO_EXPRESS_PASSWORD}

  my-app:
    image: 134.199.150.91:8083/my-app:1.0
    depends_on:
      - mongodb
    ports:
      - "3000:3000"
    environment:
      # The Node.js application MUST actually read MONGO_URL for this to work.
      MONGO_URL: mongodb://admin:${MONGO_ROOT_PASSWORD}@mongodb:27017/?authSource=admin
```

### Create `.env` with lab-only credentials

```bash
nano .env
```

```dotenv
# Demo credentials only. Replace these before running.
# For this simple example, avoid reserved URL characters in MONGO_ROOT_PASSWORD
# unless you URL-encode them in the MongoDB connection string.
MONGO_ROOT_PASSWORD=replace-with-disposable-lab-password
MONGO_EXPRESS_USER=labadmin
MONGO_EXPRESS_PASSWORD=replace-with-another-disposable-password
```

Protect the file and prevent accidental Git commits:

```bash
chmod 600 .env
printf '\n.env\n' >> .gitignore
```

**Security note:** Environment variables and a local `.env` file are fine for an introductory lab but are not a production secrets-management solution. Do not commit passwords or tokens to GitHub. Mongo Express's browser login is separate from its MongoDB credentials.

### Why port `8082` instead of `8081`?

The **Mongo Express container** still listens on `8081`. For this WSL lab, the example publishes it as `127.0.0.1:8082` on the host:

```yaml
ports:
  - "127.0.0.1:8082:8081"
```

This avoids confusion with the **Nexus administrative UI**, which uses `8081` on the remote DigitalOcean machine, and avoids any local `8081` port conflict.

| Mapping | Interpretation |
|---|---|
| `3000:3000` | Node.js app: host port 3000 → container port 3000 |
| `127.0.0.1:8082:8081` | Mongo Express: localhost-only host port 8082 → container port 8081 |
| No MongoDB `ports` in example | Other containers can still reach `mongodb:27017`; MongoDB is not exposed directly to the host |

**Note:** The sample only runs if the private image exists at the exact named location and the app reads the configured Mongo URL. Mongo Express may need a restart if MongoDB is not ready when it first starts; `depends_on` alone does not guarantee database readiness.

## 8. Rebuild and republish the updated application image

The tutor changed the application code to use the Docker Compose database hostname, then **rebuilt the image with tag `1.0` and pushed it to Nexus**.

From the directory containing the application's `Dockerfile` and appropriate build context:

```bash
docker build -t my-app:1.0 .
```

Tag for Nexus:

```bash
docker tag my-app:1.0 134.199.150.91:8083/my-app:1.0
```

Authenticate if needed:

```bash
docker login 134.199.150.91:8083
```

Push the updated image:

```bash
docker push 134.199.150.91:8083/my-app:1.0
```

**Why rebuild?** Docker images are snapshots. Editing the Node.js source code does not modify an existing image or already-running container.

**Tagging caveat:** Reusing `1.0` is what the tutorial demonstrates. In team environments, immutable tags (such as build numbers or commit hashes) are usually preferable to prevent confusion over which image was deployed.

## 9. Deploy with Docker Compose

On the **development environment**, make sure `compose.yaml` and `.env` are present, and log in to the private registry:

```bash
docker login 134.199.150.91:8083
```

Validate the Compose configuration:

```bash
docker compose -f compose.yaml config --quiet
```

> Do not paste the unredacted output of `docker compose config` into chat or public issues: it may expand and display environment secrets.

Pull the images:

```bash
docker compose -f compose.yaml pull
```

Start the entire stack:

```bash
docker compose -f compose.yaml up -d
```

The lecture uses the `docker compose -f ... up` flow. `-d` is added here as an **optional practical convenience** to leave containers running in the background. Without `-d`, Compose streams logs in the current terminal.

Inspect services:

```bash
docker compose -f compose.yaml ps
docker ps
```

Watch logs:

```bash
docker compose -f compose.yaml logs -f
```

Or examine one service:

```bash
docker compose -f compose.yaml logs --tail 50 my-app
docker compose -f compose.yaml logs --tail 50 mongodb
```

### Test in a browser

For the **local WSL deployment**:

| Service | URL |
|---|---|
| Node.js application | `http://localhost:3000` |
| Mongo Express | `http://localhost:8082` |

If deploying on an actual remote server, `localhost` refers to that remote server from its own perspective. Access it through an appropriately secured server address or SSH tunnel; don't expose a database administration UI publicly without authentication and TLS.

## 10. Important Docker Compose concepts

### Compose networking

All three services are normally attached to the same project-specific default network. The app talks to MongoDB using the service name:

```text
my-app → mongodb:27017
mongo-express → mongodb:27017
```

It does **not** need the host IP, and the MongoDB port need not be published to the host.

### `depends_on` versus readiness

`depends_on` controls startup order but does not, by itself, mean MongoDB is ready to accept connections. Apps should retry database connections or a more advanced Compose setup can use health checks.

### Images and containers

- **Image:** Packaged software used to create containers.
- **Container:** A running or stopped instance of an image.
- **Registry:** A place from which Docker pulls and to which it pushes images.
- **Compose file:** A declarative definition for running a group of related containers.

### Host port versus container port

The container port is where the process listens **inside its own container**. The host port is where a user or external client connects **on the machine running Docker**.

## 11. Troubleshooting

### A. `http: server gave HTTP response to HTTPS client`

**Cause:** Docker is trying HTTPS while the Nexus lab registry uses HTTP.

**Check:**

```bash
docker info | grep -A 10 'Insecure Registries'
```

**Fix:** Ensure the *active Docker daemon* lists `134.199.150.91:8083`, restart that daemon after changing configuration, and retry login. Use HTTPS/TLS for real deployments.

### B. `pull access denied`, `unauthorized` or `authentication required`

**Possible causes:** No login; expired login; wrong Nexus username/token; insufficient repository permissions; wrong image path or tag.

```bash
docker login 134.199.150.91:8083
docker pull 134.199.150.91:8083/my-app:1.0
```

Also check the Docker Bearer Token Realm in Nexus and the account's role permissions. Do not expose credentials while collecting logs.

### C. Docker tries to pull `my-app` from Docker Hub

**Cause:** Image was written as `my-app:1.0` instead of a fully qualified Nexus name.

**Fix:**

```yaml
image: 134.199.150.91:8083/my-app:1.0
```

### D. Node.js cannot connect to MongoDB

**Possible cause:** Application uses `localhost` from within its own container, or the configured environment variable doesn't match the application code.

**Fix:** Connect to `mongodb:27017` and verify authentication. Rebuild and repush the image after code changes.

```bash
docker compose -f compose.yaml logs --tail 100 my-app
docker compose -f compose.yaml logs --tail 100 mongodb
```

Also check readiness; MongoDB may need a few moments to initialise.

### E. `port is already allocated`

**Cause:** Another local service is already using the same published host port.

```bash
docker ps
sudo ss -lntp | grep -E ':3000|:8082'
```

Change the **host-side** port in Compose, then start the stack again.

### F. Container starts but the application doesn't respond

Verify that the Node.js process listens on `0.0.0.0:3000` inside the container, rather than binding only to `127.0.0.1` inside the container. Check logs and published ports.

### G. MongoDB data disappears after recreating containers

The tutor explicitly pointed out that the demonstrated setup lacks durable storage. When the MongoDB container is **removed and recreated**, its container-local data may be lost.

A plain restart of the *same* container does not necessarily erase data; the critical distinction is **restarting versus recreating/removing**.

The tutor said **Docker volumes** will be covered in later lessons. This README preserves that sequence rather than treating volumes as part of the demonstrated deployment. In a future improved configuration, a named volume would be mounted to MongoDB's data directory (`/data/db`).

### H. `docker compose` command not found

Check:

```bash
docker compose version
```

The modern command is `docker compose` (space). Some older tutorials use `docker-compose` (hyphen); don't assume both variants are installed.

## 12. Clean up safely

Stop and remove only the Compose containers and their network:

```bash
docker compose -f compose.yaml down
```

The lecture did not introduce persistent named volumes, and this example does not mount one. **Do not assume MongoDB data will survive container removal/recreation.**

To pull the newest published version of the chosen image tag and redeploy:

```bash
docker compose -f compose.yaml pull my-app
docker compose -f compose.yaml up -d my-app
```

## 13. Lecture recap: from development to deployment

1. Develop a Node.js application, using MongoDB locally during development.
2. Package the application in a Docker image.
3. Publish the image to a private Nexus Docker repository.
4. Simulate a development/integration server that has access to Docker and a Compose YAML file.
5. Log in to Nexus before pulling the private application image.
6. Use a fully qualified Nexus image reference; pull public MongoDB and Mongo Express images from Docker Hub.
7. Replace the application's `localhost` MongoDB connection with a Compose service-name connection.
8. Rebuild and repush the image because application source code changed.
9. Start all three containers with `docker compose -f compose.yaml up` (or `up -d`).
10. Test the running application and inspect Mongo Express.
11. Observe that database storage is not persistent when the MongoDB container is recreated; plan to study volumes next.

## 14. Practice exercises

- [ ] Confirm that `docker compose version` works.
- [ ] Confirm the current Docker daemon recognises the Nexus lab registry.
- [ ] Verify that the image exists in Nexus with the chosen tag.
- [ ] Explain why the app must use `mongodb` rather than `localhost` from inside its container.
- [ ] Create and validate a Compose file for the three services.
- [ ] Authenticate to Nexus and pull the private app image.
- [ ] Bring up the Compose project and view the logs.
- [ ] Access the app on port `3000` and Mongo Express on host port `8082`.
- [ ] Explain why `docker compose down` may cause data loss without volumes.

---

## Source fidelity / assumptions

**Directly covered in the provided lecture transcript:** deploying a previously published application; private image versus public Docker Hub images; registry login; Compose deployment of Node.js, MongoDB and Mongo Express; port 3000; Docker Compose service-name networking; rebuilding and republishing after source changes; testing and noting missing MongoDB persistence.

**Added here as hands-on examples or lab adaptations:** complete `compose.yaml`; demo `.env` values; specific image version examples (`mongo:7`, `mongo-express:1.0.2`); sample Node.js `MONGO_URL` code; explicit `docker build`/tag/push commands; local Mongo Express host port `8082`; WSL Docker daemon configuration; debugging commands and security guidance. These examples must be matched to your actual app and Nexus configuration before executing.
