# Artifact Repository Manager with Nexus — Exercises 1–9

**DevOps Bootcamp · Module 6**  
**Environment:** Nexus Repository Manager on a DigitalOcean Ubuntu droplet; Node.js application in WSL; Java artifacts published to Nexus.

## Objective

Centralise artifacts from different projects in Nexus so teams can publish, store and retrieve Node.js packages and Java JAR files. Configure separate repositories and users, test publishing, retrieve an artifact through the Nexus REST API, and automate downloading and running an application.

> **Note:** The exercise brief refers to fetching and running a **Node.js application** in Exercises 8–9, while the supplied solution and the practical work documented here download and execute a **Java JAR**. The sections below describe the Java approach actually used; automating npm package extraction and starting Node.js would require a different script.
>
> **Security:** The lab Nexus URL uses public HTTP. Avoid submitting credentials directly over unencrypted public HTTP. For authenticated operations, prefer HTTPS or an SSH tunnel. Never commit passwords or authentication tokens.

## Exercise 1 — Install Nexus on a server

**Task:** Install and run Nexus Repository Manager on a server.

**My approach:** I followed the installation and service setup documented in my existing guide:

[Install and Run Nexus on a Cloud Server](https://github.com/Somto93/mydevops-portfolio/tree/dev/Artifact-Repository-Manager-with-Nexus/install-and-run-nexus)

Nexus ran on my DigitalOcean Ubuntu droplet on port `8081`. During troubleshooting, I verified that the server responded with `HTTP/1.1 200 OK` and identified itself as **Nexus/3.99.2-01 (COMMUNITY)**.

## Exercise 2 — Create an npm hosted repository

**Task:** Create a hosted npm repository with a new blob store for the Node.js project.

**My approach:** I used the Nexus web interface to create the blob store and hosted npm repository.

1. Sign in to the **Nexus UI**.
2. Open **Settings (gear icon) → Repository → Blob Stores** and create a new blob store.
3. Open **Settings → Repository → Repositories → Create repository**.
4. Choose **npm (hosted)**, set the repository name to `npm-repo`, and assign the newly created blob store.
5. Save the repository.

**Lab repository URL:** `http://134.199.150.91:8081/repository/npm-repo/`

## Exercise 3 — Create a user for team 1

**Task:** Create a Nexus user who can access the npm repository.

**My approach:** I followed my documented process for configuring Nexus users and roles:

[Nexus User Setup and Role Assignment](https://github.com/Somto93/mydevops-portfolio/tree/dev/Artifact-Repository-Manager-with-Nexus/nexus-user-setup-and-role-assignment)

In Nexus, user and role administration is under **Settings → Security → Roles** and **Settings → Security → Users**. The account used for package publishing should have the repository privileges it needs rather than relying on the administrator account.

## Exercise 4 — Build and publish an npm tar package

**Task:** Package the Node.js project and publish it to the hosted npm repository, testing the team's access.

**Application:** `bootcamp-node-project@1.0.0` from the earlier Cloud & IaaS Basics work.

### Package the project

From my WSL terminal, in the Node.js application directory:

```bash
cd /mnt/c/Users/somto/cloud-basics-exercises/app
npm pack
```

This creates a versioned `.tgz` package. Before publishing, inspect the files with `npm pack --dry-run`. I noticed an older `.tgz` archive was being included inside the package, so I could exclude it with `*.tgz` in `.npmignore`.

### Troubleshooting npm authentication

I encountered several issues while connecting npm to Nexus:

| Error / observation | What I found and how I addressed it |
| --- | --- |
| `ENYI` / web login not supported | Used `npm login --auth-type=legacy` instead of the default login flow. |
| `E401` / `BASIC realm="Sonatype Nexus Repository Manager"` | Login or token authentication was rejected. I checked the registry URL and local npm authentication settings. |
| `E429` / too many requests | The Nexus server log showed `AuthRateLimiterServiceImpl`, including `attempt=4` and `retryAfter=30s`; repeated attempts were being rate-limited. |
| Registry URL problems | Used the **plain repository URL**, not Markdown link syntax or a repository URL with the tarball filename appended. |
| Different registry hostnames | npm stored credentials for a specific registry address. The public IP and `localhost` required matching authentication configuration. |

I first checked that Nexus itself was reachable:

```bash
curl -I --max-time 10 http://134.199.150.91:8081/
```

This returned `HTTP/1.1 200 OK`, proving network reachability but **not** successful authentication.

I then checked Nexus authentication logs on the Nexus server:

```bash
sudo grep -Ei 'AuthRateLimiter|429|authentication' \
  /opt/sonatype-work/nexus3/log/nexus.log | tail -n 20
```

The critical configuration change was to enable the npm token realm in the Nexus UI:

1. Sign in to **Nexus UI** with an administrative account.
2. Go to **Settings (gear icon) → Security → Realms**.
3. Find **npm Bearer Token Realm** under available realms.
4. Move/add it to **Active Realms**.
5. Click **Save**.

The server log subsequently showed the active realm `NpmToken`:

```text
RealmConfigurationData{realmNames=[NexusAuthenticatingRealm, NpmToken, NexusAuthorizingRealm]}
```

### Use an SSH tunnel and refresh npm login

Because Nexus is installed on the **remote DigitalOcean server**, not on my local WSL computer, I could forward the server's Nexus port over SSH.

In one WSL terminal (replace `SSH_USER` with the account used to SSH into the droplet):

```bash
ssh -o ExitOnForwardFailure=yes -N \
  -L 8081:127.0.0.1:8081 SSH_USER@134.199.150.91
```

I kept that SSH session open, then used a **second** WSL terminal:

```bash
curl -I http://localhost:8081/

npm login --auth-type=legacy \
  --registry=http://localhost:8081/repository/npm-repo/

npm whoami --registry=http://localhost:8081/repository/npm-repo/
```

I checked for the presence of a saved token key (without printing its secret value):

```bash
grep -E '(_authToken|_auth|username)' ~/.npmrc | cut -d= -f1
```

It showed a token entry scoped to `//localhost:8081/repository/npm-repo/`. After enabling the npm Bearer Token Realm and reauthenticating, I confirmed that the authentication issue was resolved.

### Publish the package

With the SSH tunnel active and npm authentication working:

```bash
cd /mnt/c/Users/somto/cloud-basics-exercises/app
npm publish --registry=http://localhost:8081/repository/npm-repo/
```

Or publish the tarball created with `npm pack`:

```bash
npm publish ./bootcamp-node-project-1.0.0.tgz \
  --registry=http://localhost:8081/repository/npm-repo/
```

**Verification:** Inspect **Nexus → Browse → npm-repo** and confirm the package and version appear. The conversation confirms the **authentication issue** was resolved; a successful final publish output has not been provided for independent verification.

[Full npm Publishing Troubleshooting Notes](https://github.com/Somto93/mydevops-portfolio/blob/dev/Artifact-Repository-Manager-with-Nexus/Nexus_NPM_Publishing_Troubleshooting.md)

## Exercise 5 — Create a Maven hosted repository

**Task:** Create a Maven hosted repository for Java artifacts.

**My approach:** My Java artifact work used the `maven-snapshots` hosted repository in Nexus. This repository is commonly provided by default, so I reused it rather than documenting the creation of a separate one.

**Repository URL:** `http://134.199.150.91:8081/repository/maven-snapshots/`

**Note:** Reusing the default hosted repository satisfies the publishing workflow, but it is not the same as proving that a *new* Maven hosted repository was created.

## Exercise 6 — Create a user for team 2

**Task:** Create a Nexus user and role for the Java team's Maven repository.

**My approach:** I documented the role-and-user setup for Java artifact publishing here:

[Nexus User Setup and Role Assignment — Java Publishing](https://github.com/Somto93/mydevops-portfolio/blob/dev/Artifact-Repository-Manager-with-Nexus/nexus-user-setup-and-role-assignment/README.md)

The workflow is **Settings → Security → Roles** to configure repository privileges, then **Settings → Security → Users** to create/assign a user. For Maven publishing, the role needs the appropriate access (especially `add`, along with `read` and `browse`) on the target hosted repository.

## Exercise 7 — Build and publish the Java JAR

**Task:** Build the Java project and publish its JAR to Nexus using the Java team's credentials.

**My approach:** I followed and documented the Gradle and Maven publishing configurations, including separating credentials from build files.

[Publishing Java JAR Artifacts to Nexus](https://github.com/Somto93/mydevops-portfolio/blob/dev/Artifact-Repository-Manager-with-Nexus/nexus-user-setup-and-role-assignment/README_Nexus_Java_Artifact_Publishing.md)

The documented build and publication commands include:

**Gradle:**

```bash
./gradlew clean build
./gradlew publish
```

**Maven:**

```bash
mvn package
mvn deploy
```

The `maven-snapshots` repository contained a `com.example/java-maven-app/1.1.0-SNAPSHOT` artifact, whose timestamped JAR download URL I used in the later download exercise. Configure build-tool credentials outside Git and verify published assets under **Nexus → Browse → maven-snapshots**.

## Exercise 8 — Download from Nexus and start the application

**Task:** Create a Nexus user for deployment access, retrieve artifact download information through the Nexus REST API, download the application artifact to a DigitalOcean droplet, and run it.

**My approach:** I used the workflow documented in my REST API guide:

[Nexus REST API — Artifact Discovery and Download](https://github.com/Somto93/mydevops-portfolio/blob/dev/Artifact-Repository-Manager-with-Nexus/nexus-rest-api/README_Nexus_REST_API.md)

Nexus REST API component metadata can be requested using a user with permission to read the repository:

```bash
curl -u somto \
  'http://134.199.150.91:8081/service/rest/v1/components?repository=maven-snapshots'
```

The returned JSON contains components and their assets, including `downloadUrl`. Once I had the URL for my Java Maven JAR, I downloaded it using `wget`:

```bash
wget --user=somto --ask-password \
  'http://134.199.150.91:8081/repository/maven-snapshots/com/example/java-maven-app/1.1.0-SNAPSHOT/java-maven-app-1.1.0-20261220.081812-1.jar' \
  -O java-maven-app.jar
```

The intended next step is to start the downloaded executable JAR:

```bash
java -jar java-maven-app.jar
```

**Security note:** The commands above reflect the lab URL, but authenticated requests to a public HTTP endpoint expose credentials. Use HTTPS or secure port forwarding for actual deployments.

## Exercise 9 — Automate artifact retrieval and startup

**Task:** Create an executable shell script on the droplet that reads Nexus artifact metadata, extracts a JAR download URL, downloads the JAR and starts the application.

The following is the **Java JAR automation script from the supplied exercise solution**, formatted as a `.sh` file. Replace all placeholders before use. It demonstrates the instructor's sequence, but the raw `items` query does not guarantee that the selected JAR is the latest when multiple components or pages exist.

```bash
#!/bin/bash

# Save the artifact details in a JSON file
curl -u {user}:{password} -X GET \
  'http://{nexus-ip}:8081/service/rest/v1/components?repository={repo-name}&sort=version' \
  | jq '.' > artifact.json

# Grab the download URL from the saved artifact details using jq
artifactDownloadUrl=$(jq -r '.items[].assets[].downloadUrl | select(endswith(".jar"))' artifact.json)

# Fetch the artifact using wget
wget --http-user={user} --http-password={password} \
  "$artifactDownloadUrl" -O java-app.jar

# Run the Java application
java -jar java-app.jar
```

Save this as `deploy.sh` on the DigitalOcean droplet, then make it executable and run it:

```bash
chmod +x deploy.sh
./deploy.sh
```

**Important limitations:** The script is reproduced from the provided answer, so it uses inline password placeholders, may match multiple JARs, and does not handle paginated Nexus results. For a real deployment, use HTTPS, secure credential handling, error checks, and deterministic selection of the intended latest artifact. It automates a **Java application**, not the npm tarball extraction and Node.js startup specified in the exercise wording.

## What I learned

- Nexus centralises npm packages and Maven/Gradle-built Java artifacts.
- Blob stores hold artifact data; repository configuration controls how packages are organised and accessed.
- Teams should use dedicated Nexus users and roles instead of sharing administrator credentials.
- npm authentication required the **npm Bearer Token Realm** in this lab; Nexus logs helped identify why `E401` and `E429` occurred.
- Nexus REST API responses expose component and asset metadata, including `downloadUrl`, enabling scripted retrieval.
- An automation script must select the correct artifact and avoid embedding credentials in a public repository.

---

**Portfolio repository:** [Somto93/mydevops-portfolio — `dev` branch](https://github.com/Somto93/mydevops-portfolio/tree/dev/Artifact-Repository-Manager-with-Nexus)
