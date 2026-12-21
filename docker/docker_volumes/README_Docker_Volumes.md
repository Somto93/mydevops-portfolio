# Docker Volumes: Persisting MongoDB Data

> **Lecture notes and practical lab** — Learn why containers need persistent storage, compare bind mounts, anonymous volumes and named volumes, and preserve MongoDB data when Docker Compose recreates containers.
>
> **Environment for this lab:** Windows + WSL 2 Ubuntu, Docker Engine installed in WSL, Docker Compose V2, MongoDB and Mongo Express.

## Learning objectives

By the end of this lab, you should be able to:

1. Explain what happens to data stored only in a container's writable filesystem.
2. Distinguish between bind mounts (called *host volumes* in the lecture), anonymous volumes, and named volumes.
3. Mount a named volume at MongoDB's `/data/db` directory.
4. Recreate MongoDB containers with Docker Compose **without deleting their data**.
5. List and inspect volumes and identify their host-side mountpoints.
6. Identify dangerous commands that could remove persistent data.

---

## 1. Why do we need Docker volumes?

Containers have writable filesystems, but that writable layer is tied to the **individual container**. If you **remove** a MongoDB container and create a new one without persistent storage, database changes stored only in the old container's writable layer will be lost.

A simple stop and start of the **same** container does *not* normally delete that writable layer. The key risk in this lecture is **removing and recreating** containers.

A Docker volume stores data **outside the container's writable layer**, so a new container can reuse it.

```text
WITHOUT A VOLUME

MongoDB container A
  └── writable layer: database records
            │
            └── docker rm / docker compose down
                    └── container removed → records in that layer lost

New MongoDB container B
  └── starts without those records

WITH A NAMED VOLUME

MongoDB container A ──mount──► mongo-data volume
        │                              │
        └── removed                    └── records remain
                                       │
New MongoDB container B ──mount────────┘
        └── sees the existing records
```

### When does persistence matter?

- Databases such as MongoDB, MySQL and PostgreSQL.
- Stateful applications that need to retain uploaded files or other application state.
- Local development environments that should retain data after containers are recreated.

**Important:** Volumes provide persistence across container recreation on the same Docker host; they are **not automatically backups** and do not automatically replicate data to other servers.

---

## 2. How Docker mounts work

The tutor describes a host directory being connected to a container directory. In practice, a Docker **mount** makes the same underlying stored files accessible through a path inside the container. It is not a continuous file-copy or replication process.

For MongoDB, the relevant container path in this lesson is:

```text
/data/db
```

When MongoDB writes data there and that path is backed by a volume, the writes are stored in the volume. When a new MongoDB container mounts the same volume at `/data/db`, it can access that persisted data.

> **Why the path matters:** You must mount storage at the path **your application actually uses**. Mounting a volume at an unrelated path does not automatically preserve the database files.

---

## 3. Three types of storage covered in the lecture

The tutor groups three approaches under “Docker volumes.” Docker's more precise terminology distinguishes **bind mounts** from Docker-managed **volumes**.

### A. Bind mount (lecture: “host volume”)

**You choose the directory on the host.**

```bash
docker run -d \
  --name mongo-bind-demo \
  -v "$HOME/mongodb-lab-data:/data/db" \
  mongo
```

Mapping:

```text
WSL host:  /home/somto/mongodb-lab-data  (example)
Container: /data/db
```

**Why use it?** You want files in a specific, known host directory—for example, local source-code development or files you need to inspect or edit on the host.

**Trade-off:** Host directory permissions and machine-specific paths matter. For a production database, host-managed file ownership and backup arrangements require care.

> The example is illustrative, not a required step in the tutor's MongoDB Compose exercise. Do not start it alongside the main lab unless you intend to run a separate test container.

### B. Anonymous volume

Docker creates and manages a volume, but you do not assign it a reusable human-readable name.

```bash
docker run -d \
  --name mongo-anonymous-demo \
  -v /data/db \
  mongo
```

Docker can generate a volume with an opaque identifier. Anonymous volumes persist independently while they exist, but are less convenient to identify and deliberately reuse. Cleanup commands can also remove them.

### C. Named volume (the tutor's preferred approach)

**You assign a name and Docker manages the storage location.**

```bash
docker volume create mongo-data

docker run -d \
  --name mongo-named-demo \
  -v mongo-data:/data/db \
  mongo
```

Here `mongo-data` is the volume name; `/data/db` is the directory **inside the container**.

**Why use it?** Named volumes are easier to refer to, inspect, reuse, and manage, and are a good default for persistent database data on a single Docker host.

> In the **Compose lab below**, you do **not** need to run `docker volume create` manually: Compose can create the named volume for you.

### Quick comparison

| Storage type | Example syntax | Host location chosen by | Convenient to reuse by name? |
| --- | --- | --- | --- |
| Bind mount | `-v /host/path:/data/db` | You | Host path |
| Anonymous volume | `-v /data/db` | Docker | No |
| Named volume | `-v mongo-data:/data/db` | Docker | **Yes** |

---

## 4. The tutor's Docker Compose example

In the lecture, the tutor ran **MongoDB** and **Mongo Express** with Docker Compose, created a database and a `users` collection, and used a local Node.js app to write a record. Then they recreated the containers and checked that the data survived.

Your previous Compose work also included a private Nexus-hosted Node.js image. For **this volume-specific experiment**, we'll keep the setup focused on MongoDB and Mongo Express, as in the volume demonstration.

### Prerequisites

Verify the Docker Engine and Compose plugin:

```bash
docker --version
docker compose version
docker info
```

Your earlier terminal showed that `docker compose` was initially missing. If it is still unavailable on your Ubuntu-installed Docker Engine, try:

```bash
sudo apt update
sudo apt install docker-compose-v2

docker compose version
```

> Use **`docker compose`** (space), not the older `docker-compose` command, for this lab.

### Example `mongo.yaml`

Create a working directory:

```bash
mkdir -p ~/docker-volumes-lab
cd ~/docker-volumes-lab
nano mongo.yaml
```

Paste:

```yaml
services:
  mongodb:
    image: mongo:7
    ports:
      - "27018:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    volumes:
      - mongo-data:/data/db

  mongo-express:
    image: mongo-express:1.0.2
    restart: unless-stopped
    ports:
      - "127.0.0.1:8082:8081"
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://admin:password@mongodb:27017/?authSource=admin
      ME_CONFIG_BASICAUTH_USERNAME: user
      ME_CONFIG_BASICAUTH_PASSWORD: pass
    depends_on:
      - mongodb

volumes:
  mongo-data:
    driver: local
```

**Why this example differs slightly from the video:**

- The lecture transcript does **not** include the complete original YAML or exact image tags. The file above is a practical example, **not a verbatim transcription**.
- `mongo:7` and `mongo-express:1.0.2` are example version tags; verify availability and compatibility for your lab. If you already use `techworldwithnana/mongo-express` successfully, you can retain that working image instead.
- Host port **27018** maps to MongoDB container port **27017**, matching your existing local setup.
- The Mongo Express UI uses **localhost:8082**, avoiding your earlier Nexus port 8081 conflict. Binding to `127.0.0.1` avoids exposing the demo UI on every host interface.
- `admin`, `password`, `user`, and `pass` are **throwaway demonstration credentials only**. Do not expose this setup to the internet or use these credentials for real data.

### Understanding the key YAML lines

```yaml
volumes:
  - mongo-data:/data/db
```

The left side is the **named volume** and the right side is MongoDB's **container-side database path**.

```yaml
volumes:
  mongo-data:
    driver: local
```

This top-level section declares the volume. The `local` driver means Docker manages storage on the local Docker host. Docker Compose normally prefixes the created volume with the Compose project name—for example, `docker-volumes-lab_mongo-data`.

> **Important:** `depends_on` controls startup order, not whether MongoDB is fully ready to accept connections. A production-style setup should use health checks or application retry logic.

---

## 5. Practical exercise: prove that MongoDB data persists

### Step 1 — Validate your Compose YAML

```bash
cd ~/docker-volumes-lab
docker compose -f mongo.yaml config
```

If this reports a YAML/configuration error, fix it before starting the containers.

### Step 2 — Start MongoDB and Mongo Express

```bash
docker compose -f mongo.yaml up -d
```

Check their state:

```bash
docker compose -f mongo.yaml ps
```

Read logs if needed:

```bash
docker compose -f mongo.yaml logs --tail 30 mongodb
docker compose -f mongo.yaml logs --tail 30 mongo-express
```

Open Mongo Express in your Windows browser:

```text
http://localhost:8082
```

You may be prompted for the demo web UI credentials (`user` / `pass`).

### Step 3 — Create test data

The tutor used Mongo Express to create a database, create a `users` collection, and edit a record using the Node.js application.

You can follow that workflow in the UI. For a reproducible command-line alternative, use `mongosh` **inside the MongoDB container**:

```bash
docker compose -f mongo.yaml exec mongodb \
  mongosh -u admin -p password --authenticationDatabase admin \
  --eval 'db.getSiblingDB("mydb").users.insertOne({name: "Docker Volume Test", course: "DevOps"})'
```

Verify:

```bash
docker compose -f mongo.yaml exec mongodb \
  mongosh -u admin -p password --authenticationDatabase admin \
  --eval 'printjson(db.getSiblingDB("mydb").users.find().toArray())'
```

You should see the inserted document. This substitutes for the tutor's Node.js UI update solely to demonstrate persistence; you can also run the Node.js app and perform the tutor's original steps.

### Step 4 — Remove the containers **without removing volumes**

```bash
docker compose -f mongo.yaml down
```

This removes the Compose containers and network, but normally **keeps the named volume**.

List volumes:

```bash
docker volume ls
```

Look for a volume whose name ends in `_mongo-data` (the exact name depends on the Compose project name).

### Step 5 — Recreate the containers

```bash
docker compose -f mongo.yaml up -d
```

### Step 6 — Verify the previous data survived

```bash
docker compose -f mongo.yaml exec mongodb \
  mongosh -u admin -p password --authenticationDatabase admin \
  --eval 'printjson(db.getSiblingDB("mydb").users.find().toArray())'
```

**Expected observation:** The record inserted before `down` still exists, because the recreated MongoDB container mounts the **same named volume**.

This is the core experiment from the lecture.

---

## 6. Inspect Docker volumes on your WSL Ubuntu host

### List volumes

```bash
docker volume ls
```

### Inspect a particular volume

First identify its exact name. Compose commonly uses a project prefix:

```bash
docker volume ls --format '{{.Name}}'
```

Then run (replace the example name):

```bash
docker volume inspect docker-volumes-lab_mongo-data
```

This shows fields such as `Name`, `Driver`, and `Mountpoint`.

To print just the mountpoint:

```bash
docker volume inspect docker-volumes-lab_mongo-data --format '{{.Mountpoint}}'
```

For a rootful Docker Engine installed directly in WSL Ubuntu, the path is typically similar to:

```text
/var/lib/docker/volumes/docker-volumes-lab_mongo-data/_data
```

The exact directory depends on the engine's Docker root directory and volume name. Use `docker volume inspect` rather than assuming the path.

You can also check Docker's data root:

```bash
docker info --format '{{.DockerRootDir}}'
```

**Do not manually edit or delete MongoDB's database files under `_data` while MongoDB is running.** Use MongoDB tools and proper backups to manage database content.

### Inspect the same data path from inside the container

```bash
docker compose -f mongo.yaml exec mongodb sh
```

Inside the container:

```sh
ls -la /data/db
exit
```

These are the MongoDB database files mounted from the named volume. Depending on the MongoDB storage engine and version, filenames may include WiredTiger files and other internal database data.

### Linux vs Windows vs macOS

The tutor explains that local Docker-managed data may live in different places depending on operating system and whether Docker runs in a Linux VM.

- **Your setup:** Docker Engine runs directly in **WSL Ubuntu**, so inspect volumes from the WSL Linux environment.
- **Docker Desktop on Windows/macOS:** Linux containers generally run inside a managed Linux environment; ordinary Windows/macOS host paths need not expose Docker's internal volume directory directly.
- **Native Linux Docker Engine:** Docker's rootful default data path is commonly under `/var/lib/docker/volumes`.

The video used a special technique to enter Docker's VM on macOS. **That macOS-specific command is not necessary for your WSL installation and was not supplied verbatim in the transcript.**

---

## 7. Other database storage paths mentioned in the lecture

The directory **inside the database container** varies by image and configuration.

| Database | Container storage path mentioned in the lecture |
| --- | --- |
| MongoDB | `/data/db` |
| MySQL | `/var/lib/mysql` |
| PostgreSQL | `/var/lib/postgresql/data` |

Always check the documentation for the **specific image and version** you use. In particular, PostgreSQL images and newer version layouts can differ.

---

## 8. Sharing volumes between containers

The tutor noted that the **same named volume** can be mounted into more than one container, even at different container paths:

```yaml
services:
  service-a:
    image: alpine
    command: ["sh", "-c", "sleep infinity"]
    volumes:
      - shared-data:/app/shared

  service-b:
    image: alpine
    command: ["sh", "-c", "sleep infinity"]
    volumes:
      - shared-data:/srv/files

volumes:
  shared-data:
```

Both paths refer to the same underlying volume. However, **sharing a database's raw data directory between two independent database processes is generally unsafe** unless that database/storage solution explicitly supports it. Share volumes only when the applications and file access patterns are compatible.

---

## 9. Troubleshooting

### `docker: unknown command: docker compose`

Compose V2 is not available to your Docker CLI. On your Ubuntu Docker installation, check:

```bash
sudo apt update
sudo apt install docker-compose-v2
docker compose version
```

### `bind: address already in use`

A local container or another process already occupies the specified host port.

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
sudo ss -lntp | grep -E ':27018|:8082'
```

Change the **host** side of the port mapping or stop the conflicting service. Do not change MongoDB's internal port unless the database configuration requires it.

### Mongo Express cannot connect to MongoDB

Use the Compose service name, not `localhost`:

```text
mongodb://admin:password@mongodb:27017/?authSource=admin
```

Remember that `localhost` inside the Mongo Express container means **the Mongo Express container itself**, not the MongoDB container. Also check MongoDB readiness and logs:

```bash
docker compose -f mongo.yaml logs --tail 50 mongodb
docker compose -f mongo.yaml logs --tail 50 mongo-express
```

### Data disappeared after recreation

Check the following:

1. Was the named volume mounted at the correct database path (`/data/db`)?
2. Did you run `docker compose down -v`, `docker volume rm`, or `docker volume prune`?
3. Did the **Compose project name** or volume name change, causing Docker to create a different volume?
4. Did you switch Docker contexts or Docker Engines?
5. Did you change image/database settings or point the application at another database?

Inspect the volumes and Compose configuration:

```bash
docker volume ls
docker compose -f mongo.yaml config
```

### `permission denied` when inspecting Docker storage

Docker's internal storage directories are generally owned by root. Prefer `docker volume inspect` or `docker compose exec` over directly manipulating `/var/lib/docker`.

---

## 10. Commands that can delete data: use caution

| Command | Effect |
| --- | --- |
| `docker compose down` | Removes the Compose containers/network; **normally retains named volumes** |
| `docker compose down -v` | Removes Compose-managed named volumes and anonymous volumes attached to containers; **data can be lost** |
| `docker volume rm NAME` | Removes the specified volume if not in use; **data is deleted** |
| `docker volume prune` | Removes unused volumes according to Docker's current pruning behaviour/options; **data can be deleted** |
| `docker compose up -d` | Creates/starts services and reuses matching volumes |

**Never run volume-deletion commands against important databases unless you have verified backups and intend to destroy the data.**

---

## 11. Practical verification checklist

- [ ] `docker compose version` works.
- [ ] The Compose YAML validates with `docker compose config`.
- [ ] MongoDB and Mongo Express start.
- [ ] MongoDB has a named volume mounted at `/data/db`.
- [ ] A test record is created in `mydb.users`.
- [ ] `docker compose down` removes the containers but retains the named volume.
- [ ] `docker compose up -d` recreates the containers.
- [ ] The test record is still present.
- [ ] `docker volume inspect` shows the named volume's actual mountpoint.

## 12. Key takeaways

1. A container's writable layer survives a **stop/start** but is lost when that container is **removed**.
2. A **volume** keeps data independently of a particular container.
3. A **bind mount** references a chosen host path; a **named volume** is managed by Docker and referenced by name.
4. MongoDB's volume must be mounted at its actual data path, `/data/db`, for the setup shown in this lesson.
5. Compose declares volumes at the **top level** and attaches them to services using the service-level `volumes` field.
6. `docker compose down` generally preserves named volumes; `docker compose down -v` can delete them.
7. Persistence is **not** a substitute for database backups.

---

## Further reading

- [Docker: Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker: Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Docker Compose: Volumes reference](https://docs.docker.com/reference/compose-file/volumes/)
- [Docker Compose CLI: `down`](https://docs.docker.com/reference/cli/docker/compose/down/)
- [Docker Compose CLI: `up`](https://docs.docker.com/reference/cli/docker/compose/up/)

---

*Adapted from the Docker Volumes lecture transcript supplied in this conversation. Where the original transcript omitted full commands or YAML, examples are clearly provided as supplementary lab material rather than exact tutor quotations.*
