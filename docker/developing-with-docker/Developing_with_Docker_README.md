# Developing with Docker: Node.js, MongoDB and Mongo Express

> **DevOps Bootcamp — Developing with Docker**  
> **Lab:** Run MongoDB and Mongo Express in Docker while developing a Node.js user-profile application on the host.  
> **Source:** Lecture transcript supplied by the learner. Practical commands are adapted for Windows + WSL Ubuntu and clearly identified where the original lecture did not give exact details.

## Objective

Learn how Docker simplifies local development by providing database services without installing the database directly on the development machine. In this demo:

- A **Node.js application** serves a simple HTML/JavaScript user-profile page on port **3000**.
- A **MongoDB container** stores profile information persistently across page refreshes.
- A **Mongo Express container** provides a browser UI for inspecting databases and collections.
- The two containers communicate through a dedicated **Docker network**.

**Scope:** The tutor had already prepared the complete Node.js app; the transcript does not supply its complete `index.html`, JavaScript or backend routes. The snippets below explain the integration rather than pretend to reproduce the missing source code.

## Architecture

```text
Browser
  | http://localhost:3000
  v
Node.js app (runs locally in WSL, outside Docker)
  | mongodb://...@localhost:27017/
  v
Host port 27017  -------------------------------+
                                                 |
Docker network: mongo-network                    |
  +---------------------+                        |
  | MongoDB: mongo-db   | <----------------------+
  | Container port 27017|
  +---------------------+
             ^
             | mongo-db:27017 (Docker DNS)
  +---------------------------+
  | Mongo Express             |
  | Container port 8081       |
  +---------------------------+
             ^
             | http://localhost:8082
          Browser
```

**Why different hostnames?** Docker containers on the same user-defined network can resolve each other by container name (`mongo-db`). An application running outside Docker connects via the host's published port (`localhost:27017`).

## Prerequisites

- Docker Engine available to WSL (for example through Docker Desktop with WSL integration, or a native Docker Engine installation).
- Working `docker` command.
- Node.js and npm for the prepared user-profile app.
- A browser.

Check:

```bash
docker --version
docker ps
node --version
npm --version
```

> **Lab-only credentials:** The tutor used `admin/password` for MongoDB and `user/pass` for Mongo Express. These are insecure demonstration values. Never use them in production or expose this database publicly.

## Step 1 — Find and download the images

The tutor searched Docker Hub for MongoDB and Mongo Express. MongoDB was the official Mongo image; the tutor used a separately maintained Mongo Express image because the official image described in the lecture had been deprecated. **The transcript does not include that custom Mongo Express image name.**

For a reproducible example, the commands below use `mongo:7` and `mongo-express:latest` as an illustrative alternative, rather than claiming these exact tags were used in the lecture:

```bash
docker pull mongo
docker pull techworldwithnana/mongo-express
docker images
```

`docker pull` downloads images; `docker images` lists downloaded images.

> Image availability and supported environment variables may change. If the Mongo Express tag is unavailable or incompatible, use the currently maintained image and its corresponding documentation. Prefer fixed, tested image tags for reproducibility.

## Step 2 — Create a user-defined Docker network

```bash
docker network ls
docker network create mongo-network
docker network ls
```

`mongo-network` gives MongoDB and Mongo Express a common network where they can communicate by container name.

## Step 3 — Start the MongoDB container

```bash
docker run -d \
  -p 127.0.0.1:27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  --name mongo-db \
  --network mongo-network \
  mongo:7
```

| Option | Explanation |
|---|---|
| `-d` | Start in detached (background) mode. |
| `-p 127.0.0.1:27017:27017` | Bind host loopback port **27017** to container port **27017**. This is narrower than publishing on every host interface. |
| `-e` | Set container environment variables. |
| `MONGO_INITDB_ROOT_USERNAME` | Root username at initial database setup. |
| `MONGO_INITDB_ROOT_PASSWORD` | Root password at initial database setup. |
| `--name mongo-db` | Container name used for Docker-network DNS. |
| `--network mongo-network` | Attach the container to the custom Docker network. |
| `mongo:7` | MongoDB image and example version tag. |

Check startup:

```bash
docker ps
docker logs mongo-db
```

Look for a message indicating MongoDB is listening for connections on port **27017**.

## Step 4 — Start Mongo Express

Mongo Express must know how to reach the database and must have its own web-login configuration. These are **two different credential sets**:

1. **MongoDB credentials** (`admin/password`) allow Mongo Express to connect to the database.
2. **Mongo Express UI credentials** (`user/pass`) protect access to the browser interface.

```bash
docker run -d \
  -p 127.0.0.1:8082:8081 \
  -e ME_CONFIG_MONGODB_URL='mongodb://admin:password@mongo-db:27017/?authSource=admin' \
  -e ME_CONFIG_BASICAUTH_USERNAME=user \
  -e ME_CONFIG_BASICAUTH_PASSWORD=pass \
  --name mongo-express \
  --network mongo-network \
  mongo-express:latest
```

**Why host port 8082?** The tutor accessed Mongo Express on host port **8081**, but the learner has also used **8081** for a Nexus SSH tunnel. Using **8082:8081** avoids that possible conflict while leaving Mongo Express's container port unchanged.

**Why `mongo-db` rather than `localhost`?** From inside the Mongo Express container, `localhost` refers to Mongo Express itself. The name `mongo-db` resolves to MongoDB over `mongo-network`.

**Why `authSource=admin`?** The root user created by the official Mongo image authenticates against the `admin` database.

Check status and logs:

```bash
docker ps
docker logs mongo-express
```

## Step 5 — Open Mongo Express in your browser

Visit:

```text
http://localhost:8082
```

For this demonstration, sign in with:

```text
Username: user
Password: pass
```

The tutor browsed the default databases, then used the UI to create a new application database.

## Step 6 — Create a database and collection

In Mongo Express:

1. Create a database called **`user-account-db`** (example name; the tutor describes it as the user account database).
2. Open the database.
3. Create the **`users`** collection.
4. Confirm the collection is initially empty.

A **MongoDB collection** is broadly comparable to a table in a relational database, but its documents are JSON-like records rather than fixed relational rows.

## Step 7 — Connect the prepared Node.js app to MongoDB

The tutor's Node.js application runs **outside Docker**, so it uses the host port:

```text
mongodb://admin:password@localhost:27017/?authSource=admin
```

In the Node.js project, the MongoDB client package may be installed with:

```bash
npm install mongodb
```

**Illustrative connection code** (not the tutor's exact original source):

```javascript
const { MongoClient } = require('mongodb');

const uri = 'mongodb://admin:password@localhost:27017/?authSource=admin';
const client = new MongoClient(uri);

async function getUsersCollection() {
  await client.connect();
  return client.db('user-account-db').collection('users');
}
```

The transcript describes two HTTP operations in the tutor's prepared backend: one retrieves the saved profile, and the other inserts or updates it. It does **not** contain the complete HTTP route handlers or browser-side code.

### Illustrative database operations

Retrieve a profile:

```javascript
const users = await getUsersCollection();
const profile = await users.findOne({});
console.log(profile);
```

Insert or update a profile:

```javascript
const users = await getUsersCollection();
await users.updateOne(
  { email: 'test@example.com' },
  { $set: { name: 'Jones', email: 'test@example.com' } },
  { upsert: true }
);
```

These snippets are learning examples and do **not** alone provide a functioning profile page. In a real app, identify the profile by a stable user ID rather than an email that may change, and reuse/manage MongoDB connections rather than creating a new connection for every request.

## Step 8 — Test the full workflow demonstrated by the tutor

With the tutor's prepared Node.js application running on port **3000**:

1. Open **`http://localhost:3000`**.
2. Change the displayed profile's name or email.
3. Click **Save Profile**.
4. Open Mongo Express at **`http://localhost:8082`**.
5. Open **`user-account-db` → `users`** and look for the inserted or updated document.
6. Refresh the profile webpage.
7. Confirm that the saved data is retrieved from MongoDB rather than being lost on refresh.

This is the main learning outcome: **the Node.js app now has a database-backed persistence layer**.

## Step 9 — Debug with container logs

The tutor demonstrated using logs to confirm startup and inspect what happened when the Node.js app connected to MongoDB.

```bash
# Read all MongoDB logs
docker logs mongo-db

# Read only recent log lines
docker logs --tail 20 mongo-db

# Follow new messages live
docker logs -f mongo-db
```

While `docker logs -f mongo-db` is open, make a profile update in the browser and inspect new connection activity. Press **Ctrl+C** to stop streaming logs; the MongoDB container continues running.

## Command reference

| Command | Purpose |
|---|---|
| `docker pull mongo:7` | Download MongoDB image. |
| `docker pull mongo-express:latest` | Download example Mongo Express image. |
| `docker images` | List locally available images. |
| `docker network ls` | List Docker networks. |
| `docker network create mongo-network` | Create a shared network for the containers. |
| `docker run -d ...` | Create and start a configured container in the background. |
| `docker ps` | Show running containers. |
| `docker logs mongo-db` | Inspect database logs. |
| `docker logs --tail 20 mongo-db` | Show the latest 20 log lines. |
| `docker logs -f mongo-db` | Stream database logs. |

## Troubleshooting

| Symptom | Diagnostic steps |
|---|---|
| `Cannot connect to the Docker daemon` | Check Docker Desktop/WSL integration or Docker Engine service. |
| `port is already allocated` | Check host-port conflicts; use another host port such as **8082**. |
| Mongo Express cannot connect | Confirm both containers run, share `mongo-network`, and Mongo Express uses hostname `mongo-db`. |
| MongoDB authentication fails | Confirm credentials, container initialization, and `authSource=admin`. |
| Mongo Express webpage does not load | Inspect `docker ps`, `docker logs mongo-express`, and `http://localhost:8082`. |
| Node.js cannot reach MongoDB | Check the host connection URL `localhost:27017`, MongoDB status, and WSL/Docker integration. |
| Changes disappear after refresh | Check that the app's save and load routes really interact with `users` collection. |

## Important distinction: browser persistence vs container persistence

The lecture demonstrates preserving data **across browser refreshes** using MongoDB. That is not the same as preserving database files when a Docker container is **deleted and recreated**.

For long-lived local development, add a named Docker volume mounted at MongoDB's data directory (`/data/db`). This volume recommendation is an **additional practical improvement**, not a step demonstrated in the supplied lecture.

## Security notes for a real project

- Never commit database credentials into source code or README files.
- Avoid using MongoDB's root account for a web application's normal database access.
- Use environment-based secret handling appropriate to the deployment.
- Prefer loopback-only host port bindings for local databases.
- Do not deploy the demonstration Mongo Express UI publicly with `user/pass` credentials.
- Pin and test image versions rather than relying indefinitely on mutable `latest` tags.

## What the tutor demonstrated vs. what was adapted

| Item | Lecture | This guide |
|---|---|---|
| MongoDB and Mongo Express as Docker containers | Demonstrated | Reproduced |
| Custom `mongo-network` | Demonstrated | Reproduced |
| MongoDB root environment variables | Demonstrated | Reproduced with lab values |
| Mongo Express database connection and UI auth | Demonstrated | Reproduced with example public image |
| Mongo Express image name | Not supplied verbatim | `mongo-express:latest` as a substitute |
| Exact MongoDB version | Not supplied verbatim | `mongo:7` as an example |
| Full application source | Prepared off-screen | Only illustrative MongoDB driver snippets |
| Host port for Mongo Express | **8081** in lecture | **8082** to avoid a possible Nexus tunnel conflict |
| Logs and live log streaming | Demonstrated | Reproduced |
| Named volume | Not covered | Recommended improvement only |

## Learning outcomes

By the end of this lab you should understand:

1. How to use Docker to run database dependencies while developing an application locally.
2. How to create a Docker network and allow containers to communicate via their names.
3. The difference between a container's internal port and a published host port.
4. How environment variables configure containers at startup.
5. How a locally running Node.js app connects to a MongoDB container.
6. How Mongo Express makes it easier to inspect stored documents.
7. How to inspect startup, connection and error logs with `docker logs`.
8. Why database-backed persistence is needed for data to survive page refreshes.

---

**Documentation status:** Based on the lecture transcript and an executable illustrative walkthrough. Commands and sample code have not been executed against the learner's WSL machine in this conversation.
