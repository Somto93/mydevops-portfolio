# Installing Build Tools and Plugins in Jenkins

> **Lecture notes and practical guide** | Jenkins running as a Docker container on an Ubuntu DigitalOcean server
>
> **Source:** *Installing Build Tools in Jenkins* lecture. This README documents the lecturer's walkthrough. Commands are examples to run in your own environment; successful installation on your server is **not yet verified**.

## Table of contents

1. [Why Jenkins needs build tools](#1-why-jenkins-needs-build-tools)
2. [Two ways to make tools available](#2-two-ways-to-make-tools-available)
3. [Configure Maven through Jenkins](#3-configure-maven-through-jenkins)
4. [Install Node.js and npm in the Jenkins container](#4-install-nodejs-and-npm-in-the-jenkins-container)
5. [Install the Pipeline Stage View plugin](#5-install-the-pipeline-stage-view-plugin)
6. [Restart Jenkins and verify the setup](#6-restart-jenkins-and-verify-the-setup)
7. [Key considerations for Docker-based Jenkins](#7-key-considerations-for-docker-based-jenkins)
8. [Troubleshooting](#8-troubleshooting)
9. [Summary and next steps](#9-summary-and-next-steps)

## 1. Why Jenkins needs build tools

A Jenkins job automates tasks that developers might otherwise execute manually when testing and packaging their applications.

**Example A — Java Maven application:**

```bash
mvn test       # Execute automated tests
mvn package    # Package the tested Java application, usually as a JAR
```

**Example B — Node.js application:**

```bash
npm test       # Execute tests defined in package.json
npm pack       # Package a Node.js package as a .tgz archive
```

Those commands can only run on a Jenkins agent if the required tool is available in that agent's execution environment. This is especially important when Jenkins itself runs inside Docker: packages installed on the Ubuntu *host* are **not automatically installed inside the Jenkins container**.

## 2. Two ways to make tools available

The lecture demonstrates two approaches:

| Approach | How it works | Example |
|---|---|---|
| **Jenkins-managed installation** | Configure a tool under **Manage Jenkins → Tools**; Jenkins downloads/provisions a selected version for compatible jobs. Plugins may supply additional installers or integrations. | Maven 3.9.x |
| **Installation in the runtime environment** | Install the software on the machine/container running the Jenkins job. | Node.js and npm inside the Jenkins Docker container |

> **Important distinction:** Installing a plugin alone does not necessarily install the corresponding command-line executable. A plugin may expose configuration or automatic installation mechanisms. Similarly, a tool configured on the controller isn't automatically present on every remote agent.

## 3. Configure Maven through Jenkins

The lecture uses the Jenkins web interface to configure Maven.

1. Open Jenkins in your browser.
2. Select **Manage Jenkins**.
3. Open **Tools** (called **Global Tool Configuration** in some versions).
4. Find **Maven installations** and select **Add Maven**.
5. Enter a recognizable installation name, for example `Maven-3.9`.
6. Enable **Install automatically**.
7. Choose **Install from Apache** and select an available Maven 3.9.x version compatible with the project.
8. Click **Save**.

Jenkins can then make that Maven installation available to jobs that request it, such as a pipeline that declares a Maven tool installation. The download may occur when a job first uses the tool, rather than immediately on saving.

**Expected use later in a job:**

```bash
mvn --version
mvn test
mvn package
```

## 4. Install Node.js and npm in the Jenkins container

The lecturer chooses to install Node.js and npm manually in the running Jenkins container rather than configuring the NodeJS plugin.

### Step 4.1 — Identify the container

Run this on the **DigitalOcean Ubuntu host**:

```bash
sudo docker ps -a
```

Look for the container whose image is `jenkins/jenkins:lts` (or your chosen Jenkins image). Earlier in our setup, Docker automatically named the container `nifty_allen`; use the **current** name shown by `docker ps -a`.

### Step 4.2 — Enter the container as root

```bash
sudo docker exec -u 0 -it <JENKINS_CONTAINER_NAME> bash
```

`-u 0` selects the root user inside the container so that operating-system packages can be installed. The Jenkins service normally runs as a dedicated, unprivileged user; **do not change the service to run permanently as root**.

### Step 4.3 — Identify the container distribution

Inside the Jenkins container:

```bash
cat /etc/issue
cat /etc/os-release
```

In the lecturer's demonstration, the container is based on **Debian**, so Debian/`apt` installation instructions apply. Always check the actual image before choosing package commands.

### Step 4.4 — Update packages and install curl

Inside the container:

```bash
apt-get update
apt-get install -y curl ca-certificates
```

### Step 4.5 — Configure a Node.js package source

The lecturer downloads a shell script with `curl`, executes the script to configure Node.js installation, then installs the `nodejs` package. The transcript **does not give the script's exact URL or Node.js version**.

For a reproducible Debian-based *example*, choose a supported Node.js major release that meets your project's requirements. The commands below illustrate the NodeSource approach for **Node.js 22**; this is an example rather than a verbatim lecture command:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x -o /tmp/nodesource_setup.sh
# Inspect downloaded scripts before running them, especially as root:
less /tmp/nodesource_setup.sh
bash /tmp/nodesource_setup.sh
apt-get install -y nodejs
```

> For real deployments, check current Node.js support requirements, use trusted installation sources and pin versions intentionally. An alternative is the Jenkins **NodeJS plugin** or a custom Jenkins/agent image containing the required version.

### Step 4.6 — Verify Node.js and npm

Still inside the container:

```bash
node -v
npm -v
```

Both should return version numbers. Exit the container:

```bash
exit
```

**What this accomplishes:** Node and npm are now available in that container's filesystem for jobs executed in the same environment, provided the `jenkins` user can execute them and the commands are on its `PATH`.

## 5. Install the Pipeline Stage View plugin

The lecture next installs the **Pipeline: Stage View** plugin so Jenkins can display pipeline stages and identify where a build succeeds or fails.

1. From the Jenkins dashboard, select **Manage Jenkins → Plugins**.
2. Open **Available plugins**.
3. Search for **Pipeline: Stage View** (the search may also match `Stage View`).
4. Select the plugin and choose the installation option.
5. Restart Jenkins if prompted or required.
6. After restart, check **Manage Jenkins → Plugins → Installed plugins** to confirm it is installed.

Stage View is helpful for workflows like:

```text
Checkout source → Run tests → Build JAR → Build image → Publish to Nexus → Deploy
       ✓              ✓            ✓             ✓                 ✓             ✓
```

A failed test stage, for example, makes it easier to see why later stages were not executed. The Stage View plugin **visualizes** stages; it doesn't create or run those stages on its own. Pipelines still need to define stages in a Jenkinsfile or Jenkins job configuration.

## 6. Restart Jenkins and verify the setup

The lecturer describes Jenkins restarting during/after plugin installation and demonstrates starting the stopped container using Docker.

On the **Ubuntu host**:

```bash
sudo docker ps -a
```

If the Jenkins container is stopped:

```bash
sudo docker start <JENKINS_CONTAINER_NAME>
```

If it is running and requires a restart:

```bash
sudo docker restart <JENKINS_CONTAINER_NAME>
```

Watch startup logs:

```bash
sudo docker logs --tail 60 <JENKINS_CONTAINER_NAME>
```

Verify the UI loads using the Jenkins host port you actually published. In our earlier setup, the correct default mapping was `8080:8080`, though other host ports can be used as long as they point to the Jenkins container's internal port 8080.

**Verification checklist:**

- [ ] Jenkins container appears as running in `sudo docker ps`.
- [ ] Jenkins UI is accessible at the correct host/IP and published port.
- [ ] Maven is configured under **Manage Jenkins → Tools**.
- [ ] `node -v` returns a version inside the Jenkins container.
- [ ] `npm -v` returns a version inside the Jenkins container.
- [ ] **Pipeline: Stage View** appears among installed plugins.
- [ ] A future Jenkins job can execute the necessary commands in its assigned agent environment.

## 7. Key considerations for Docker-based Jenkins

### The Jenkins named volume preserves Jenkins data, not arbitrary package installations

Our Jenkins container was launched with a named volume similar to:

```bash
-v jenkins_home:/var/jenkins_home
```

That volume retains Jenkins data such as jobs, configuration and plugins across container recreation (unless the volume is deleted). However, **Node.js installed with `apt` into a running container generally lives outside `/var/jenkins_home`**. If the container is removed and recreated from the original Jenkins image, that manual Node.js installation may disappear.

**More reproducible approach for a longer-lived environment:** Build a custom Jenkins image that includes the required build tools, or use dedicated build agents with pinned tool versions. Avoid treating interactive package changes as durable infrastructure configuration.

### Tools must be present where jobs execute

The lecture's installation works for builds executed inside that Jenkins container. If Jenkins later runs a job on a separate agent, the agent needs its own build tools, or the job must select a configured tool installation/appropriate container image.

### Keep elevated privileges temporary

Entering the container with `-u 0` grants root access for maintenance. The running Jenkins service should remain non-root where possible. Review plugins and updates carefully, and avoid storing build credentials directly in scripts or Git repositories.

## 8. Troubleshooting

| Problem | Likely explanation | What to check |
|---|---|---|
| `No such container: jenkins` | Docker assigned an automatic name or the container has been removed. | `sudo docker ps -a` and use the actual container name. |
| `permission denied` during `apt-get` | Entered the container as the default non-root Jenkins user. | Use `sudo docker exec -u 0 -it <name> bash` for installation only. |
| `node: command not found` | Node.js wasn't installed in the container where the job is running, or isn't on `PATH`. | `node -v`, `which node`, agent selection and image contents. |
| Maven not available during a job | The job hasn't selected the configured Maven installation, or Jenkins can't provision it. | Jenkins Tools configuration, pipeline tool declaration and job logs. |
| Jenkins container stopped after plugin installation | Jenkins initiated a restart, or the container stopped for another reason. | `sudo docker ps -a`, logs, then `docker start` if appropriate. |
| Stage View doesn't appear | Plugin isn't installed/enabled, or the job has no compatible Pipeline stages. | Installed plugins and Jenkinsfile stage definitions. |
| Node.js works until Jenkins container is recreated | Interactive OS package installation wasn't included in the Docker image or mounted volume. | Use a custom image or preconfigured agent. |

## 9. Summary and next steps

This lecture demonstrated:

- Why Jenkins needs build tools for Java and Node.js projects.
- Configuring Maven automatically through **Manage Jenkins → Tools**.
- Entering a Jenkins container temporarily as root with `docker exec -u 0`.
- Installing Node.js and npm inside a Debian-based Jenkins container.
- Adding **Pipeline: Stage View** and verifying it after Jenkins restarts.

**Next step in the learning sequence:** Create Jenkins jobs or pipelines that actually execute `mvn test`, `mvn package`, `npm test` and other build steps; later, connect build artifacts to the Nexus registry and deployment workflow.

**Related project:** [Docker exercise repository](https://github.com/Somto93/docker-exercise)

---

*These are lecture-based study and implementation notes. Replace placeholders, validate package/tool versions against your environment, and add screenshots or observed test results only after performing the setup yourself.*
