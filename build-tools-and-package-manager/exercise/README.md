# Build Tools and Package Manager — Gradle Exercises

## Project overview

This project is part of the **Build Tools and Package Manager** module of the TechWorld with Nana DevOps Bootcamp. The exercises demonstrate cloning a Java Spring Boot application, running tests, building a JAR artifact with Gradle, and launching the packaged application with command-line arguments.

**Original exercise repository:** https://gitlab.com/twn-devops-bootcamp/latest/04-build-tools/build-tools-exercises

**My GitHub repository:** https://github.com/Somto93/build-tools-exercises

**Environment used:** Ubuntu on WSL2, Gradle Wrapper (Gradle 9.8.0), Spring Boot 3.5.5. The project build requires a Java 17 toolchain; in a later successful run the packaged application started using Java 25.

> Run the commands below **from the Gradle project root** (the folder containing `gradlew` and `build.gradle`). In my earlier terminal session, this was `/mnt/c/Users/somto/IdeaProjects/build-tools-exercises`. The separate portfolio folder `/mnt/c/Users/somto/mydevops-portfolio/build-tools-and-package-manager/exercise` may be used to document the exercises, but is not automatically the Gradle project root.

## Exercise 0 — Clone the project and create my own Git repository

Clone the starter project (if you have not already cloned it):

```bash
git clone https://gitlab.com/twn-devops-bootcamp/latest/04-build-tools/build-tools-exercises.git
cd build-tools-exercises
```

Create a GitHub repository named `build-tools-exercises` through GitHub, then configure `origin` to point to your repository. If `origin` already exists, update it instead of adding a second remote:

```bash
git remote -v
git remote set-url origin git@github.com:Somto93/build-tools-exercises.git
```

To use a development branch (create it only if it doesn't exist):

```bash
git branch
git switch -c dev
```

If `dev` already exists, run `git switch dev` instead. Push once you have a commit:

```bash
git push -u origin dev
```

**Note:** The starter repo may already contain Git history. If you need an entirely independent history, initialise a fresh repository carefully rather than assuming `git clone` creates a new project history. Do not remove `.git` unless that is your deliberate goal.

## Exercise 1 — Attempt to build the JAR artifact

```bash
./gradlew build
```

The exercise expects this first build to fail because of a test compilation error. Review the error before fixing it.

## Exercise 2 — Fix the test and run tests

In the relevant test source file, change the string value `"true"` to the boolean value `true` as instructed by the exercise.

Then run:

```bash
./gradlew test
```

Using `./gradlew` (the project wrapper) avoids depending on a different, system-installed Gradle version.

## Exercise 3 — Clean and rebuild the application

Commands successfully run during this exercise:

```bash
./gradlew clean --stacktrace
./gradlew build --stacktrace
```

Both commands returned `BUILD SUCCESSFUL` in the terminal output. Alternatively, run them together:

```bash
./gradlew clean build
```

The resulting JAR artifact is located in the `build/libs/` directory.

```bash
ls -lh build/libs/
```

## Exercise 4 — Start the packaged application

Run the JAR that Gradle generated:

```bash
java -jar build/libs/build-tools-exercises-1.0-SNAPSHOT.jar
```

**Observed result:** Spring Boot 3.5.5 started successfully; embedded Tomcat listened on port `8080` and the log reported `Started Application`.

To test it from another terminal:

```bash
curl -i http://localhost:8080
```

To view the home page, visit http://localhost:8080. Stop the process with `Ctrl+C`.

## Exercise 5 — Start the application with two parameters

Add the following inside the `main` method in `src/main/java/com/example/Application.java`, after `SpringApplication.run(...)`:

```java
Logger log = LoggerFactory.getLogger(Application.class);
try {
    String one = args[0];
    String two = args[1];
    log.info("Application will start with the parameters {} and {}", one, two);
} catch (Exception e) {
    log.info("No parameters provided");
}
```

Ensure the `main` method has its closing `}` before the `@PostConstruct` method. In Spring Boot 3, use `import jakarta.annotation.PostConstruct;` rather than `javax.annotation.PostConstruct;`.

Rebuild and start the JAR with two sample parameters:

```bash
./gradlew clean build
java -jar build/libs/build-tools-exercises-1.0-SNAPSHOT.jar somto obinwa
```

The application should log the two arguments. **The provided terminal history does not yet show a successful two-parameter run**, so this step is documented as a command to execute and verify, not a completed result.

## Troubleshooting and lessons learned

- **`remote origin already exists`**: inspect `git remote -v`, then use `git remote set-url origin ...` if the URL needs updating.
- **`src refspec dev does not match any`**: verify the local `dev` branch exists and has at least one commit before pushing.
- **Gradle/JDK mismatch**: the build needed a Java 17 toolchain on WSL2; install JDK 17 if Gradle cannot find it. The Java version used to launch the packaged JAR can differ from the compiler toolchain.
- **Java compilation error**: a missing `}` before `@PostConstruct` caused a compilation failure; the import should use Jakarta for Spring Boot 3.
- **`Unable to access jarfile`**: use the correct filename and path under `build/libs/`, not a `.java` filename or a JAR name without its directory path.
- **Deprecation warnings**: Gradle 9.8.0 reported features that will be incompatible with Gradle 10. Warnings did not prevent the successful build.

## Publishing the exercise to GitHub

From the Git repository root, first review your changes:

```bash
git status
git remote -v
git branch --show-current
```

Ensure generated files are ignored in `.gitignore`:

```gitignore
.gradle/
build/
*.class
```

Commit the README and source changes (after confirming they are in this repository and do not include secrets):

```bash
git add README.md src/ build.gradle settings.gradle gradlew gradlew.bat gradle/wrapper/ .gitignore
git commit -m "Complete Gradle build tools exercises"
git push -u origin dev
```

If some named paths do not exist in your project, stage the actual files from `git status` instead. Use the branch you actually intend to publish; the example above assumes `dev`.

**Artifact publishing:** Normally, keep generated files in `build/` out of Git commits. To share an executable JAR, attach it to a **GitHub Release** or have a CI workflow publish the artifact.
