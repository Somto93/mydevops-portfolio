# Build Tools & Package Manager

> **DevOps Bootcamp — Module 04**  
> Course: **TechWorld with Nana**  
> Portfolio topic: Build tools, dependency management, application artifacts, publishing, Docker, and CI/CD.

## Overview

This module explains how source code becomes a deployable **artifact**, how build tools and package managers manage dependencies, and why these processes matter in DevOps. It compares Java workflows using **Gradle/Maven** with JavaScript workflows using **npm/yarn**, then connects artifact publishing with Docker and automated pipelines.

**Learning objectives**

- Explain build tools, package managers, build artifacts, and artifact repositories.
- Set up Java/Gradle, Java/Maven, and Node.js/npm projects.
- Install dependencies, run tests, build applications, and start a packaged Java app.
- Understand JavaScript dependency management and frontend bundling.
- Explain artifact publishing and the role of Docker images.
- Map build commands into an automated DevOps CI/CD pipeline.

## 1. Build Tools, Package Managers, and Artifacts

A **build tool** automates tasks such as compiling source code, running tests, and packaging outputs. A **package manager** tracks, downloads, and installs external dependencies. Tools can combine these responsibilities: Gradle and Maven handle both builds and Java dependencies; npm manages JavaScript packages and can run project-defined build scripts.

An **artifact** is a build output that can be moved, stored, and deployed. The format depends on the application and build configuration.

| Ecosystem | Example tools | Typical artifact | Build/dependency definition |
|---|---|---|---|
| Java | Gradle, Maven | `.jar`, `.war` | `build.gradle` / `build.gradle.kts`, `pom.xml` |
| JavaScript | npm, yarn, webpack | Built frontend assets, `.zip`, `.tar`, or published npm package | `package.json` |
| Python | pip | Wheel (`.whl`), source distribution | `pyproject.toml`, requirements files |
| C/C++ | Conan | Packages/libraries | Conan recipe |
| C# | NuGet | NuGet package (`.nupkg`) | Project and package config |
| Ruby | RubyGems | `.gem` | Gemfile / gemspec |

**Important distinction:** Not every JAR bundles all dependencies. An executable Spring Boot JAR can include its runtime dependencies; a plain Java library JAR commonly does not. Likewise, a JavaScript deployment archive might contain built assets without `node_modules`.

### Artifact repository vs Git repository

- **Git repository:** Stores and versions source code and build configuration.
- **Artifact repository:** Stores versioned outputs for reuse and deployment, for example **Sonatype Nexus Repository** or **JFrog Artifactory**.
- **Container registry:** Stores Docker/OCI images, for example Docker Hub or GitHub Container Registry.

The handout describes promoting a stored artifact through **development → testing → production** rather than rebuilding different code for every environment.

## 2. Tool Setup

The lecture introduces **IntelliJ IDEA**, Java, Gradle, Maven, Node.js, and npm. It covers Windows installation guidance and macOS/Unix setup (including Homebrew for macOS).

### Check installed tooling

```bash
java -version
./gradlew --version   # In a project containing the Gradle Wrapper
mvn -version
node --version
npm --version
```

Use the versions required by each project. On Linux/WSL, install the JDK through the OS package manager and check the Gradle Java toolchain requirement. **Prefer `./gradlew` to a globally installed `gradle`** when the project includes a Gradle Wrapper.

## 3. Build a Java Artifact with Gradle

Gradle uses a project build file (often `build.gradle`) to define plugins, dependencies, tasks, and build settings. The generated artifact typically appears in `build/libs/`.

```bash
# Run from the project root
./gradlew test           # Run tests
./gradlew clean          # Remove generated build outputs
./gradlew build          # Compile, test, and package
ls -lh build/libs/       # Inspect generated JAR files
```

For troubleshooting:

```bash
./gradlew build --stacktrace
./gradlew build --warning-mode all
```

### Run the JAR

```bash
java -jar build/libs/<actual-artifact-name>.jar
```

Replace `<actual-artifact-name>` with the name returned by `ls build/libs/`. The JAR must be executable (have an appropriate entry point/manifest).

### Practical example from my exercise

I successfully built and ran the Spring Boot application with:

```bash
./gradlew clean --stacktrace
./gradlew build --stacktrace
java -jar build/libs/build-tools-exercises-1.0-SNAPSHOT.jar
```

Observed result: **BUILD SUCCESSFUL**, followed by a Spring Boot **3.5.5** startup with embedded Tomcat listening on **HTTP port 8080**. The execution log showed Java **25.0.5.1** running the application. The build had previously required a **Java 17 compiler toolchain**; this illustrates that the Java version used to *run Gradle*, the compiler toolchain, and the JDK used to *run the final JAR* can differ.

To verify a running web app, open another terminal:

```bash
curl -i http://localhost:8080
```

For the step-by-step exercises and the Java code fix, see the separate [exercise repository](https://github.com/Somto93/build-tools-exercises).

## 4. Build a Java Artifact with Maven

Maven defines its project and dependencies in `pom.xml`. Its build output normally appears in `target/`.

```bash
mvn test                 # Run tests
mvn clean                # Delete previous build outputs
mvn package              # Compile, test, and package
ls -lh target/           # Inspect output
java -jar target/<executable-jar-name>.jar
```

`mvn install` additionally installs the built artifact into the **local Maven repository**, which is different from publishing it to a shared remote artifact repository.

## 5. Dependency Management

Build tools help developers use third-party libraries rather than manually copying JARs or packages into projects.

**Java workflow:**

1. Find the appropriate library and version in a repository such as Maven Central.
2. Add the dependency to `build.gradle` or `pom.xml`.
3. Run the build so Gradle/Maven resolves and downloads dependencies.
4. Test application compatibility.

**Gradle example (illustrative, not copied from the exercise project):**

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.apache.commons:commons-lang3:3.17.0'
}
```

**Maven example (illustrative):**

```xml
<dependency>
  <groupId>org.apache.commons</groupId>
  <artifactId>commons-lang3</artifactId>
  <version>3.17.0</version>
</dependency>
```

These examples demonstrate syntax; a real project's version choices should be checked for compatibility.

## 6. JavaScript: npm, yarn, and Application Builds

The handout distinguishes **package management** (npm/yarn) from **frontend transpiling/bundling** (such as webpack). In modern projects, npm may also invoke bundlers through scripts defined in `package.json`.

```bash
# Inspect the project first
ls
cat package.json

# Typical commands, if package.json defines the relevant scripts
npm install             # Install dependencies
npm test                # Run test script
npm run build           # Run build script
npm start               # Run start script
npm publish             # Publish an npm package, if configured
```

> `npm test`, `npm start`, `npm run build`, and `npm stop` only work as intended when the project provides appropriate scripts or defaults. Inspect `package.json`; don't assume every project has these commands. For reproducible CI installs with a lockfile, `npm ci` is often preferable to `npm install`.

### JavaScript deployment flow

The lecture demonstrates copying a ZIP/TAR archive to a server, unpacking it, installing dependencies, and starting the application. The precise procedure depends on whether the application is a frontend static bundle, a Node.js server, or a combined project.

**Frontend bundling:** React/JSX or other modern frontend syntax may need transpiling for the supported browser targets. A tool such as **webpack** can transform, bundle, and minify assets. Frontend and backend may be packaged **separately** or together, depending on the architecture.

**Missing `package.json` troubleshooting:** If `npm` reports `ENOENT` for `package.json`, navigate to the directory containing that file before running install/build/start commands.

## 7. Publish an Artifact

The lecture's workflow is:

1. Build a JAR, ZIP/TAR package, or another deployable artifact.
2. Publish it to an artifact repository or registry.
3. Download and deploy **the same versioned artifact** where needed.

Example ways to distribute outputs:

- Publish Maven/Gradle artifacts to a configured Nexus/Artifactory/Maven repository.
- Publish npm packages to a configured npm registry.
- Attach a JAR to a **GitHub Release** for a simple portfolio demonstration.
- Build and push a container image to a container registry.

Do not confuse `git push` (source control) with publishing build artifacts. For most projects, ignore generated directories such as `build/`, `target/`, and `node_modules/` in Git.

## 8. Build Tools and Docker

The lecture explains that **Docker images are also deployable artifacts**. A Docker image can package an application and its required runtime so the deployment server does not need a separate local Java or Node installation.

```text
Source code
    ↓
Run tests and build the application
    ↓
Create Docker image
    ↓
Push image to container registry
    ↓
Pull and run the same image in deployment environments
```

A Docker image does **not** eliminate the application build step: for a Java application, a JAR may still be created inside a multi-stage image build or copied into the runtime image. The lecture emphasizes precisely this point.

**Illustrative commands** (require a suitable Dockerfile and Docker installation):

```bash
docker build -t my-java-app:1.0 .
docker run --rm -p 8080:8080 my-java-app:1.0
```

## 9. Why Build Tools Matter for DevOps

A DevOps engineer needs to identify the correct build, test, package, and publication commands and put them into an automated pipeline.

```text
Commit source → Install/resolve dependencies → Test → Build/package
              → Publish artifact/image → Deploy → Verify
```

| Pipeline stage | Java/Gradle example | Java/Maven example | Node.js example |
|---|---|---|---|
| Resolve dependencies | During Gradle tasks | During Maven goals | `npm ci` |
| Test | `./gradlew test` | `mvn test` | `npm test` |
| Package | `./gradlew build` | `mvn package` | `npm run build` (if configured) |
| Produce Docker image | `docker build ...` | `docker build ...` | `docker build ...` |
| Publish image | `docker push ...` | `docker push ...` | `docker push ...` |

Tools mentioned in the lecture include **Jenkins** and **Docker**. CI/CD moves these repeatable actions from manual developer machines to controlled build runners. Local builds remain useful for development and troubleshooting.

## 10. Troubleshooting Notes from My Practical

| Symptom | Cause / investigation | Fix / next check |
|---|---|---|
| `remote origin already exists` | Git already has a remote named `origin` | Inspect `git remote -v`; use `git remote set-url origin ...` if needed |
| `src refspec dev does not match any` | Local branch missing or no initial commit | Check `git branch`, `git status`, commits, then push the correct branch |
| Gradle missing-method error | Possible version/plugin incompatibility from system Gradle | Prefer project `./gradlew` and inspect `--stacktrace` |
| `Cannot find a Java installation ... languageVersion=17` | Gradle Java toolchain requires JDK 17 | Install a suitable JDK 17 and ensure Gradle detects it |
| Java compile error near `public void init()` | Missing closing brace for `main()` | Close `main()` before declaring another method |
| `javax.annotation.PostConstruct` with Spring Boot 3 | Jakarta namespace is used | Import `jakarta.annotation.PostConstruct` |
| `Unable to access jarfile` | Wrong filename/path | List `build/libs/` and use the real JAR path |
| `ENOENT ... package.json` | Wrong working directory | Find `package.json`, then run npm from that directory |

## 11. Module Checklist

The course checklist covers the following topics. Check them off as you complete the demonstrations; viewing the lecture notes alone does not establish that every hands-on task is complete.

- [ ] Introduction to build and package manager tools
- [ ] Install required build tools (and follow installation guidance for the OS)
- [x] Build a Java Gradle artifact — verified in practical terminal output
- [ ] Build a Java Maven artifact
- [ ] Add a new dependency to a project
- [x] Run a packaged Java application — verified in practical terminal output
- [ ] Build a JavaScript application
- [ ] Review tools for other programming languages
- [ ] Publish an artifact to a repository
- [ ] Review build tools with Docker
- [ ] Review build tools in DevOps/CI/CD

## 12. References and Further Reading

**Course material**

- TechWorld with Nana — *04: Build Tools & Package Manager, Key Takeaways* (31-page lecture handout).
- TechWorld with Nana — *04: Build Tools & Package Manager, Module Checklist* (6-page checklist).
- [Bootcamp exercise repository](https://gitlab.com/twn-devops-bootcamp/latest/04-build-tools/build-tools-exercises)

**Tools and repositories**

- [Gradle installation](https://gradle.org/install/)
- [Maven installation](https://maven.apache.org/install.html)
- [Node.js downloads](https://nodejs.org/en/download/)
- [Maven Central browser](https://mvnrepository.com/)
- [npm registry](https://www.npmjs.com/)
- [Homebrew](https://brew.sh/)

---

**Key takeaway:** The DevOps engineer's responsibility is not merely to run `build`. It is to understand how a project resolves dependencies, tests code, produces deployable artifacts, publishes versioned outputs, and repeats that process reliably through CI/CD.
