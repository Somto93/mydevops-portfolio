# Dockerise and Deploy a Java Application with MySQL, phpMyAdmin and Nexus

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white) ![Java](https://img.shields.io/badge/Java-Spring%20Boot-6DB33F?logo=springboot&logoColor=white) ![Nexus](https://img.shields.io/badge/Registry-Sonatype%20Nexus-1B1C30)

**Exercises 0–8 | TechWorld with Nana DevOps Bootcamp**

**Exercise repository:** [Somto93/docker-exercise](https://github.com/Somto93/docker-exercise)  
**Clone (SSH):** `git clone git@github.com:Somto93/docker-exercise.git`  
**Original lab:** [TechWorld with Nana Docker exercises](https://gitlab.com/twn-devops-bootcamp/latest/07-docker/docker-exercises.git)

## Project overview

The goal of this project was to take a database-backed Java application from local testing to a **working deployment on a remote DigitalOcean Ubuntu server**. I ran MySQL and phpMyAdmin in containers, packaged the Java JAR into a Docker image, used Nexus as a private Docker registry, and orchestrated all three application services with Docker Compose.

**Outcome:** **Exercises 7 and 8 passed**: the remote deployment worked and the application was accessible after the required port/firewall configuration. Along the way, I troubleshot database configuration, Compose environment variables, Docker port collisions, private registry authentication, and HTTP/HTTPS registry access.

### Architecture

```text
Local developer machine (Windows + WSL Ubuntu)
   |
   |  Build JAR -> Docker build -> Docker push
   v
Nexus Docker hosted registry (training endpoint: 134.199.150.91:8080)
   |
   |  Docker pull / Compose up
   v
DigitalOcean Ubuntu VM
   +-- Java application container ---- host TCP 9090 -> container 8080
   |       |
   |       +-- DB_SERVER=mysql (Compose internal DNS)
   +-- MySQL container ------------- container 3306, localhost-bound host port
   |       +-- named volume mysql-data (persistent database files)
   +-- phpMyAdmin container -------- host 127.0.0.1:8084 -> container 80
           +-- PMA_HOST=mysql

Remote phpMyAdmin access: local browser -> SSH tunnel -> server 127.0.0.1:8084
```

> **Training environment note:** The public IP, `134.199.150.91`, and HTTP Nexus registry endpoint are the endpoints used during this exercise; they are not a recommendation for production. Use TLS, restricted firewall rules, least-privilege users and managed secrets for a real deployment.

## Prerequisites

- Git, WSL Ubuntu or a Linux shell, and a working Java/Gradle toolchain compatible with the project's build.
- Docker Engine and Docker Compose (`docker compose`).
- SSH access to an Ubuntu server (here the account was `nexus` on DigitalOcean).
- A Docker hosted registry in Nexus and a user with appropriate push/pull permissions.
- Familiarity with `.env` files; **do not commit passwords or secrets**.

> **Note on commands:** Some local commands use `docker`, while server commands use `sudo docker`. Use whichever is appropriate for your permissions. Actual project paths, the executable JAR name and the Java runtime version must match your checkout.

---

## Exercise 0 — Clone the repository and create my own

**Goal:** Obtain the exercise code and create an independent repository to track the work. The app reads database host, name and credentials from environment variables, avoiding secrets in Java source and allowing per-environment configuration.

```bash
# Original exercise code
git clone https://gitlab.com/twn-devops-bootcamp/latest/07-docker/docker-exercises.git
cd docker-exercises

# Inspect the existing remote
git remote -v

# Retain a reference to the original source
git remote rename origin upstream

# Link my GitHub repository (create it first if necessary)
git remote add origin git@github.com:Somto93/docker-exercise.git

# Push an existing branch (or create one with: git switch -c dev)
git switch dev
git push -u origin dev
```

My exercise repository is **[github.com/Somto93/docker-exercise](https://github.com/Somto93/docker-exercise)**. Git branch and remote commands depend on whether the branch or remote already exists; `git branch -a` and `git remote -v` help check.

**Application database variables:**

| Variable | Meaning | Example in the lab |
| --- | --- | --- |
| `DB_USER` | Java application database user | `root` (lab only) |
| `DB_PWD` | Java application database password | Loaded from environment |
| `DB_SERVER` | Database host | `127.0.0.1` locally, `mysql` in Compose |
| `DB_NAME` | Database/schema name | `mydata` |
| `MYSQL_ROOT_PASSWORD` | MySQL container root password | Loaded from `.env` |
| `MYSQL_DATABASE` | Database to create on initial setup | `mydata` |

**Key lesson:** The application code does not need to change between environments when connection settings are supplied externally.

---

## Exercise 1 — Run MySQL locally; build and test the Java JAR

**Goal:** Test the Java application with a local MySQL container without installing a MySQL server directly in WSL.

### Start MySQL

```bash
docker run -d \
  --name mysql \
  -p 127.0.0.1:3306:3306 \
  -e MYSQL_ROOT_PASSWORD='YOUR_LOCAL_DB_PASSWORD' \
  -e MYSQL_DATABASE=mydata \
  mysql

docker ps
docker logs mysql --tail 50
```

`MYSQL_ROOT_PASSWORD` and `MYSQL_DATABASE` are required for initial database setup. For reproducible deployments, pin a supported MySQL image version instead of using the floating `mysql` tag. The lab's floating image was later observed starting MySQL **26.10.0**.

### Configure Java and build the JAR

```bash
export DB_USER=root
export DB_PWD='YOUR_LOCAL_DB_PASSWORD'
export DB_SERVER=127.0.0.1
export DB_NAME=mydata

./gradlew clean build
ls -lh build/libs/
java -jar build/libs/docker-exercises-project-1.0-SNAPSHOT.jar
```

The above JAR filename is the one used for this exercise. Test the running application's actual HTTP port in a browser and create/edit an entry to verify persistence.

### Problems encountered and fixes

| Problem | Root cause | Fix |
| --- | --- | --- |
| Docker `-p` argument was passed after `mysql` | Docker options after the image name were treated as container command arguments | Put `-p`, `-e`, `--name` **before** the image name |
| `UnknownHostException: db` | The Java JAR ran in WSL, not on the Compose network where service DNS works | Use `DB_SERVER=127.0.0.1` with MySQL port published locally |
| MySQL root authentication failed | Wrong or inconsistent DB credentials | Use the configured `MYSQL_ROOT_PASSWORD`; distinguish Ubuntu `sudo` password from MySQL password |
| `Unknown database 'mydata'` | The expected database was absent | Create `mydata` or initialize MySQL with `MYSQL_DATABASE=mydata` on a fresh data directory |

**Verification:** MySQL logs showed it was ready for connections. The exercise also required a browser-based Java application test; when documenting screenshots, include a working data modification.

---

## Exercise 2 — Run phpMyAdmin as a container

**Goal:** Manage and inspect MySQL data using a browser-based UI without installing phpMyAdmin on the host.

For individually launched containers, use a shared Docker network:

```bash
docker network create app-network
# If the MySQL container already exists:
docker network connect app-network mysql

docker run -d \
  --name phpmyadmin \
  --network app-network \
  -p 127.0.0.1:8084:80 \
  -e PMA_HOST=mysql \
  phpmyadmin
```

Open `http://localhost:8084` **on the computer running those containers** and authenticate with the MySQL credentials. The Docker hostname `mysql` resolves because the containers share a user-defined network.

**Problem encountered:** When deploying remotely, phpMyAdmin originally tried to publish host port `8083`, but that port was already occupied. Docker reported `failed to bind host port ... 8083/tcp: address already in use`. **Fix:** Publish to `127.0.0.1:8084:80` instead.

Apache also emitted a `Could not reliably determine the server's fully qualified domain name` warning. The logs then showed normal Apache startup; the hostname warning itself was not the application blocker.

---

## Exercise 3 — Manage MySQL and phpMyAdmin with Docker Compose

**Goal:** Start both services together and persist MySQL data in a named volume.

The initial Compose configuration included the two services and a `mysql-data` volume. We later expanded the same file for Java in Exercise 6. See the [complete Compose configuration](#exercise-6--add-java-to-docker-compose) below.

Create `.env` in the same deployment directory, **without committing it**:

```dotenv
MYSQL_ROOT_PASSWORD=REPLACE_WITH_A_PRIVATE_PASSWORD
MYSQL_DATABASE=mydata
```

```bash
chmod 600 .env
printf '\n.env\n' >> .gitignore

docker compose --env-file .env config --quiet
docker compose --env-file .env up -d
docker compose ps
```

The named volume mounts at `/var/lib/mysql`. Compose recreates containers while retaining the named volume, unless the volume is explicitly deleted. **Avoid `docker compose down -v` if you want to keep your data.**

### Problem encountered: Compose reported missing variables

```text
The "MYSQL_ROOT_PASSWORD" variable is not set.
The "MYSQL_DATABASE" variable is not set.
```

On the remote server, shell variables were not available when running `sudo docker compose`; one variable had also been assigned without `export`. We created `/home/nexus/.env` and supplied it explicitly:

```bash
sudo docker compose \
  --env-file /home/nexus/.env \
  -f /home/nexus/docker-compose.yaml \
  config --quiet
```

**Verified fix:** The validation command completed with **no output and no warnings**. We also removed the obsolete top-level `version:` key from the Compose file.

---

## Exercise 4 — Dockerise the Java application

**Goal:** Create a Docker image containing the executable Spring Boot JAR. **Security enhancement:** run the application as a dedicated non-root user.

### Dockerfile

```dockerfile
FROM eclipse-temurin:25-jre

WORKDIR /app

# Create a non-root user
RUN groupadd --system appgroup && \
    useradd --system --gid appgroup appuser

# Copy the built Spring Boot JAR
COPY --chown=appuser:appgroup \
    build/libs/docker-exercises-project-1.0-SNAPSHOT.jar app.jar

# Run the application as a non-root user
USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

> The Dockerfile above assumes the executable JAR filename shown and a Java 25-compatible build. Confirm the project's Gradle Java toolchain and choose a compatible JRE for the actual application.

### Why use a non-root user?

- `groupadd --system` and `useradd --system` create a dedicated application group and user.
- `COPY --chown=appuser:appgroup` makes the copied JAR owned by the application user.
- `USER appuser` stops the Java process from running as root inside the container, reducing privileges if the app is compromised.

### Build the image locally

```bash
./gradlew clean build
docker build -t java-app:1.0-SNAPSHOT .
docker images | grep java-app
```

**Key lesson:** The JAR is needed **when building the image**. Once built and pushed, you do **not** copy the JAR separately to the remote server: the Docker image contains it.

---

## Exercise 5 — Push the Java image to a private Nexus Docker registry

**Goal:** Host the Java image in Nexus so the remote Docker Engine can pull it.

1. Configure a **Docker (hosted)** repository in Nexus with an HTTP connector (the lab endpoint was port `8080`).
2. Activate the **Docker Bearer Token Realm** as required and grant the repository user appropriate access.
3. Tag the image with the registry address and version.
4. Log in and push.

```bash
docker tag java-app:1.0-SNAPSHOT \
  134.199.150.91:8080/java-app:1.0-SNAPSHOT

docker login 134.199.150.91:8080
docker push 134.199.150.91:8080/java-app:1.0-SNAPSHOT
```

**Image reference used during the exercises:** `134.199.150.91:8080/java-app:1.0-SNAPSHOT`.

**Important distinction:** A Nexus web interface and a Docker Registry API endpoint are not interchangeable. The containerised Nexus web interface was observed with the mapping **host `8082` → container `8081`**. The Java image tag specifically referenced the HTTP registry on **host `8080`**. To verify a registry endpoint, use `curl -i http://HOST:PORT/v2/` (a `401` with the expected auth challenge can be a healthy private registry response).

### Registry challenges

- `docker login ...:8081` → `404 Not Found`: this was a web endpoint, not the expected Docker Registry API.
- HTTPS client vs HTTP registry → configure a training-only insecure registry on **the Docker Engine that performs the pull/push**.
- `no basic auth credentials` → authenticate to the correct registry and repository; when running remote commands with `sudo docker`, use `sudo docker login` so credentials are associated with that context.

**Security note:** An HTTP registry is unsuitable for sensitive or production credentials. Prefer TLS and scoped, disposable lab credentials for this exercise.

---

## Exercise 6 — Add Java to Docker Compose

**Goal:** Manage MySQL, phpMyAdmin and Java in a single deployment and keep credentials outside the committed YAML.

### Complete `docker-compose.yaml`

```yaml
services:
  mysql:
    image: mysql
    container_name: mysql
    restart: unless-stopped
    ports:
      - "127.0.0.1:3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  phpmyadmin:
    image: phpmyadmin
    container_name: phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: mysql
    ports:
      - "127.0.0.1:8084:80"
    depends_on:
      mysql:
        condition: service_healthy

  java-app:
    image: 134.199.150.91:8080/java-app:1.0-SNAPSHOT
    container_name: java-app
    restart: unless-stopped
    ports:
      - "9090:8080"
    environment:
      DB_USER: root
      DB_PWD: ${MYSQL_ROOT_PASSWORD}
      DB_SERVER: mysql
      DB_NAME: ${MYSQL_DATABASE}
    depends_on:
      mysql:
        condition: service_healthy

volumes:
  mysql-data:
    driver: local
```

> The registry port (`8080` in the `image:` name) is **not** the Java application's external port (`9090`). This example uses the database root account only to match the lab. For a real deployment, create a restricted application DB user and pin supported image versions.

**Why `DB_SERVER: mysql`?** Compose services share a network and can resolve each other by service name. Use `mysql` inside the Java container; use `127.0.0.1` only when connecting to a published host port from the host itself.

**Why a health check?** Compose waits for the MySQL health condition before creating dependent services. The health check reduces startup races but is not a substitute for application-level reconnect/retry logic. A stronger production health check would authenticate and verify the configured database.

---

## Exercise 7 — Deploy the full stack on DigitalOcean — **PASSED** ✅

**Goal:** Configure the server's Docker Engine, authenticate to Nexus, correct the frontend backend URL, copy Compose, supply variables and start the three containers.

### 1. Configure the HTTP registry on the **remote** Docker Engine

The local WSL Docker daemon and the DigitalOcean Docker daemon do **not** share configuration. On DigitalOcean, `/etc/docker/daemon.json` was initially configured with the wrong port, `8081`. The image was stored at `134.199.150.91:8080`.

```json
{
  "insecure-registries": ["134.199.150.91:8080"]
}
```

Merge this setting into any existing daemon configuration; do not overwrite unrelated settings.

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
sudo systemctl restart docker
sudo docker info | grep -A 10 'Insecure Registries'
```

Restarting Docker interrupted running lab containers. We inspected them using `sudo docker ps -a` and restarted the Nexus container with `sudo docker start nexus`; Compose services were brought up again with `docker compose up -d`. We later added `restart: unless-stopped` to the Compose services.

### 2. Authenticate and test pulling the Java image

```bash
sudo docker login 134.199.150.91:8080
sudo docker pull 134.199.150.91:8080/java-app:1.0-SNAPSHOT
```

**Observed errors and remedies:**

| Error | Diagnosis | Resolution |
| --- | --- | --- |
| `http: server gave HTTP response to HTTPS client` | Docker attempted HTTPS against an HTTP registry | Add the **correct `:8080` endpoint** to remote daemon `insecure-registries`; restart Docker |
| `pull access denied ... no basic auth credentials` | The private registry required login | `sudo docker login 134.199.150.91:8080` |
| Container exited after Docker daemon restart | Running containers were interrupted | Restart Nexus, rerun Compose; add restart policies |

### 3. Correct the frontend backend URL

The exercise application's `index.html` originally used `localhost` for requests to the Java backend. In another user's browser, `localhost` refers to **their own machine**, not the DigitalOcean server.

Update the exact request URL in `index.html` to use the deployed server address and public application port, for example:

```javascript
// Illustrative replacement; preserve the real API path used in index.html
const backendOrigin = "http://134.199.150.91:9090";
```

Then rebuild the JAR and image and push a new tag. Update the Compose `image:` value if the tag changes. When the frontend and backend share one origin, relative URLs are generally preferable to a hardcoded server IP.

### 4. Copy the Compose file from WSL

```bash
scp -o IPQoS=none -i ~/.ssh/id_ed25519 \
  docker-compose.yaml \
  nexus@134.199.150.91:/home/nexus/

ssh -o IPQoS=none nexus@134.199.150.91
```

**Additional SSH challenge:** WSL-to-remote SSH/SCP sessions had previously timed out. Setting `IPQoS=none` resolved the connection problem in our environment.

### 5. Set server environment variables and deploy

Create `/home/nexus/.env` on the remote host:

```dotenv
MYSQL_ROOT_PASSWORD=REPLACE_WITH_A_PRIVATE_PASSWORD
MYSQL_DATABASE=mydata
```

```bash
chmod 600 /home/nexus/.env

sudo docker compose \
  --env-file /home/nexus/.env \
  -f /home/nexus/docker-compose.yaml \
  config --quiet

sudo docker compose \
  --env-file /home/nexus/.env \
  -f /home/nexus/docker-compose.yaml \
  up -d

sudo docker compose -f /home/nexus/docker-compose.yaml ps
sudo docker logs java-app --tail 50
```

### Challenge: Java port collision

At first, the Java service mapped `8080:8080`, but host port `8080` was already in use by the registry. Docker reported:

```text
failed to bind host port 0.0.0.0:8080/tcp: address already in use
```

**Fix:** Publish Java on an available host port, while keeping its internal listener on 8080:

```yaml
ports:
  - "9090:8080"
```

**Result:** **Exercise 7 passed.** The application stack was successfully deployed on the server after correcting the registry credentials/configuration and port collisions.

---

## Exercise 8 — Open firewall ports and verify browser access — **PASSED** ✅

**Goal:** Allow access to the deployed Java application while keeping database management services private.

### Public Java application

In **DigitalOcean → Networking → Firewalls**, add an appropriate inbound **TCP 9090** rule for the droplet (ideally restricted to trusted source IPs for lab use). If UFW is enabled, its firewall rules must also allow the intended access.

The application URL for the final example mapping is:

**`http://134.199.150.91:9090`**

This URL assumes the Java service listens on container port 8080 and the Compose host mapping is `9090:8080`. Use the actual path required by your application.

### Why MySQL and phpMyAdmin did not open from the public IP

We had opened host firewall ports `3306` and `8084`, but the Compose file deliberately used loopback-only port bindings:

```yaml
# MySQL
- "127.0.0.1:3306:3306"

# phpMyAdmin
- "127.0.0.1:8084:80"
```

These services can be reached from the **server itself**, not directly through the droplet's public IP. Opening a firewall port does not override a loopback-only Docker bind. MySQL is not a website and cannot be opened in an HTTP browser.

**Recommended secure solution:** Access phpMyAdmin via SSH tunnelling from a **separate local WSL terminal**:

```bash
ssh -o IPQoS=none \
  -L 8084:127.0.0.1:8084 \
  nexus@134.199.150.91
```

Keep the tunnel open and visit **`http://localhost:8084`** in the local browser. To connect a desktop MySQL client, optionally tunnel `3307:127.0.0.1:3306` and connect the client to `127.0.0.1:3307`.

On the server, confirm the services:

```bash
sudo docker compose -f /home/nexus/docker-compose.yaml ps
curl -I http://127.0.0.1:8084
sudo docker exec -it mysql mysql -u root -p
# Within MySQL: SHOW DATABASES;
```

**Result:** **Exercise 8 passed.** The application was accessible through the configured firewall/application port. We also identified why loopback-only MySQL and phpMyAdmin ports were not publicly exposed and documented secure access methods. Close unnecessary public firewall rules for ports 3306 and 8084.

---

## Troubleshooting quick reference

| Symptom | Likely explanation | What fixed it |
| --- | --- | --- |
| Missing `${MYSQL_*}` warnings | `sudo` stripped exported variables | `--env-file /home/nexus/.env` |
| Obsolete `version:` warning | Modern Compose ignores the old key | Remove top-level `version:` |
| `UnknownHostException: db` | Wrong DB host from host-run JAR | Use `127.0.0.1` locally; `mysql` in Compose |
| `Unknown database 'mydata'` | DB wasn't created | Create DB or initialise fresh MySQL with `MYSQL_DATABASE` |
| Cannot publish phpMyAdmin on 8083 | Host port already used | Bind phpMyAdmin to `127.0.0.1:8084:80` |
| Nexus login returns 404 on 8081 | Wrong endpoint, not Docker Registry API | Use actual registry connector at `:8080` |
| Docker tries HTTPS against HTTP | Insecure registry not configured on **that** daemon | Add `134.199.150.91:8080` to daemon config |
| Pull lacks basic auth credentials | Not authenticated to private registry | Run `sudo docker login` on server |
| Java fails to bind 8080 | Registry already occupies host port | Map Java host `9090` to container `8080` |
| MySQL/phpMyAdmin inaccessible over public IP | `127.0.0.1` host binding | SSH tunnel rather than opening DB services publicly |
| Containers stop after daemon restart | Restart interrupted them | `docker start nexus`; `docker compose up -d`; restart policies |
| SSH/SCP times out from WSL | Network packet handling/IPQoS issue in our environment | `ssh/scp -o IPQoS=none` |

## Lessons learned

1. **Keep secrets and deployment-specific values outside source code.** The same Java image can work in different environments through environment variables. A `.env` file helps in labs; use proper secret management in production.
2. **Distinguish image-registry ports, host ports and container ports.** The registry at `:8080` and the Java app listening on container port 8080 do not mean both services can publish host port 8080 simultaneously.
3. **Use Compose internal DNS** for service-to-service traffic (`mysql`), rather than trying to reach the database through `localhost` from within another container.
4. **Persist databases in named volumes** and avoid removing volumes unintentionally.
5. **Use a non-root application user** in the Java image and avoid unnecessary internet exposure of MySQL/phpMyAdmin.
6. **Verify progressively:** validate Compose → pull image → start services → inspect logs → test backend/UI → check firewall/browser access.
7. **Be aware of distinct Docker Engines.** Local WSL Docker configuration is not automatically transferred to the remote DigitalOcean daemon.

## Final status

| Exercise | Status |
| --- | --- |
| 0 — Clone repository and use environment variables | Documented |
| 1 — Local MySQL and Java JAR | Completed lab workflow; troubleshooting documented |
| 2 — phpMyAdmin GUI | Completed lab workflow; port troubleshooting documented |
| 3 — Compose with MySQL and phpMyAdmin | Configuration validated and services started |
| 4 — Dockerise Java | Dockerfile and non-root-user implementation documented |
| 5 — Nexus Docker image registry | Image publishing/retrieval workflow and troubleshooting documented |
| 6 — Add Java to Compose | Three-service configuration documented |
| **7 — Deploy full stack remotely** | **PASSED (user-confirmed)** |
| **8 — Open ports and test browser access** | **PASSED (user-confirmed)** |

---

**Repository:** [Somto93/docker-exercise](https://github.com/Somto93/docker-exercise)  
**Original training exercise:** [TechWorld with Nana Docker exercises](https://gitlab.com/twn-devops-bootcamp/latest/07-docker/docker-exercises.git)

*The commands and troubleshooting notes document this specific training setup. Do not copy sample passwords, floating versions, public HTTP registry settings or internet-facing database rules into a production environment without adapting the security design.*
