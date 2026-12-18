# Publishing Java JAR Artifacts to Nexus Repository Manager

> **Source:** Lecture recording transcript supplied for the Nexus artifact-publishing lesson. This guide follows the tutor's demonstrated sequence and explanations. Where the tutor pasted configuration code without reading its exact contents aloud, the guide identifies the setting but **does not claim an exact code snippet**.
>
> **Scope:** Publishing a Gradle-built JAR and a Maven-built JAR to the existing Nexus **`maven-snapshots`** hosted repository. The transcript ends during the final Nexus verification of the Maven upload.

## Goal

Publish Java JAR artifacts from both a Gradle project and a Maven project into a central Nexus repository, using a dedicated Nexus user rather than an administrator account.

The tutor explains that Nexus already includes Maven hosted repositories named **`maven-releases`** and **`maven-snapshots`**, so no new Maven repository needs to be created for this demonstration.

---

## Part A — Create a Nexus user and assign publishing permissions

### Step 1 — Create a Nexus user

**Why:** Gradle and Maven need a username and password to authenticate to Nexus when publishing. Developers should not receive Nexus administrator credentials. A dedicated user can be given access only to the relevant repositories.

**How the tutor demonstrates it:**

1. Sign in to Nexus.
2. Navigate to **Setting → Security → Users**.
3. Observe the default **admin** and **anonymous** users.
4. Select the option to **create a new user**.
5. Fill in all required user fields. The tutor uses their own name in the demonstration.
6. Set the user status to **Active**.
7. The tutor initially mentions assigning the **anonymous** role temporarily, then creates a dedicated role for this user.

**Lecture context:** In a larger company, users would typically come from an existing company identity system via **LDAP integration**, rather than being created manually.

### Step 2 — Create a dedicated Nexus role

**Why:** Nexus uses roles to group privileges. The tutor emphasises **least privilege**: give users only the access needed for their tasks.

**How:**

1. Navigate to **Security → Roles**.
2. Choose **Create role**.
3. Select **Nexus role** as the type.
4. Give the role a name, such as **Nexus Java** (the tutor says the name can be chosen freely).
5. Review the list of available privileges.
6. Search for privileges related to **Maven snapshots**.

**What the tutor explains about privileges:**

- **Repository admin** privileges relate to management/administration of a repository.
- **Repository view** privileges relate to interacting with repository components, such as uploading or retrieving artifacts.
- Administrators might manage Nexus installations, backups and plugins, while developers typically need to upload and retrieve artifacts.

### Step 3 — Assign repository privileges to the role

**Why:** The role must allow the new user to upload a JAR and retrieve its artifact information.

**How:**

1. In the role's privilege selector, locate **repository view** privileges for **`maven-snapshots`**.
2. The tutor selects the **`*` (all actions)** privilege under repository view. The demonstration describes this as covering actions including **add, browse, delete and edit**.
3. Move the selected privilege into the role's assigned privileges.
4. Scroll down and click **Save** to create the role.

**Important distinction from the lecture:** This is the tutor's demonstrated selection; the lecture also stresses least privilege. The selected wildcard is broader than upload-only access.

### Step 4 — Assign the new role to the Nexus user

**Why:** Creating the role alone does not grant it to the user. The user must receive the role in order to use those privileges when publishing.

**How:**

1. Go back to **Security → Users**.
2. Open the newly created user for editing.
3. Remove the temporary role if it is no longer needed; the tutor says, “Let's actually move it back. We don't need it.”
4. Assign the newly created **Nexus Java** role to the user.
5. Save the user configuration.

**Result:** The dedicated Nexus user's credentials can now be supplied to Gradle and Maven for publishing to the authorised repository.

---

## Part B — Publish a Gradle JAR artifact

### Step 5 — Add Gradle's publishing plugin

**Why:** The tutor explains that the Gradle publish command is not available in this project by default. A publishing plugin adds the command and enables publishing to a Maven-format repository.

**How:**

1. Open the **Java Gradle project** in the editor.
2. Add the publishing plugin for a **Maven-formatted repository** to the Gradle build configuration.
   ### Gradle (`build.gradle`)

```groovy
plugins {
    id 'java'
    id 'groovy'
    id 'org.springframework.boot' version '4.1.0'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.example'
version = '1.0-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

apply plugin: 'maven-publish'

publishing {
    publications {
        create("maven", MavenPublication) {
            artifact("build/libs/java-react-example-$version" + ".jar") {
                extension = 'jar'
            }
        }
    }

    repositories {
        maven {
            name = 'nexus'
            url = "http://serverip:portnumber/repository/maven-snapshots/"
            allowInsecureProtocol = true
            credentials {
                username = project.repoUser
                password = project.repoPassword
            }
        }
    }
}

repositories {
    mavenCentral()
    maven { url = 'https://repo.spring.io/milestone' }
    maven { url = 'https://repo.spring.io/snapshot' }
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

dependencies {
    implementation "org.springframework.boot:spring-boot-starter-web"
    implementation "org.springframework.boot:spring-boot-devtools"

    testImplementation "org.springframework.boot:spring-boot-starter-test"
    testImplementation "org.spockframework:spock-spring:2.4-groovy-5.0"
}

tasks.withType(Test) {
    useJUnitPlatform()
    testLogging {
        exceptionFormat = 'full'
        events 'passed', 'skipped', 'failed'
    }
}
```
3. Refresh the Gradle project in the editor so Gradle can load the updated configuration.

**Note:** The recording describes the plugin but does not contain its literal pasted configuration line.

### Step 6 — Configure Gradle `publishing`: publications

**Why:** Gradle must know **which artifact** to upload and **where the generated JAR is located**.

**How:**

1. Add a `publishing` block in the Gradle build configuration.
2. Inside it, configure a `publications` block.
3. Define a **Maven publication**.
4. Point its artifact setting at the generated JAR in **`build/libs/`**.
5. Specify the version from the version declared in the Gradle project.
6. Set the artifact extension/format to **`jar`**.

The tutor explains that the configured artifact path tells Gradle where to find the JAR after building it.

### Step 7 — Configure Gradle `publishing`: repositories

**Why:** Gradle must also know **where** to upload the JAR and **how to authenticate**.

**How:**

1. In the `publishing` block, add a `repositories` block.
2. Configure a Maven repository and name it **Nexus**.
3. Obtain the Maven snapshots repository URL from the Nexus repository detail view or its copy-URL option.
4. Configure the URL using the Nexus IP address, port, and repository path.
5. Target **`maven-snapshots`**, because the demonstrated application version ends in **`SNAPSHOT`**.
6. Add a `credentials` block referencing the dedicated Nexus user's username and password.

The tutor contrasts **snapshot versions** with release versions: for a release, remove the `SNAPSHOT` suffix and publish to **`maven-releases`** instead.

**Repository URL structure explained in the lecture:**

```text
http://<nexus-ip>:<nexus-port>/repository/maven-snapshots/
```

*This is the URL structure described by the tutor, not an actual server address from the recording.*

### Step 8 — Create `gradle.properties` for the Nexus credentials

**Why:** The Gradle build file is intended for version control, so the tutor does not want to type the username and password directly into it. The demonstration reads them from Gradle properties instead.

**How:**

1. Create a file named **`gradle.properties`** in the project, as demonstrated.
2. Add properties named **`repoUser`** and **`repoPassword`** (the tutor says “repo user” and “repo password”).
3. In the Gradle credentials block, refer to them using project properties rather than literal credentials.

**Important:** The recording does not explain how that properties file is excluded from version control or otherwise secured. Simply moving a password into another project file does **not** protect it if that file is committed or shared. Do not put real credentials in a public repository.

### Step 9 — Configure the Gradle project name

**Why:** The tutor explains that the generated JAR filename is based on the project name and version.

**How:**

1. Open **`settings.gradle`**.
2. Change the project name from **Java app** to **my-app**, as in the demonstration.
3. Keep the project version in the Gradle build configuration.

The resulting filename combines the project name, version and `.jar` extension.

### Step 10 — Allow HTTP access for this lab's Nexus repository

**Why:** The tutor's Nexus server is accessed using **HTTP instead of HTTPS**, so Gradle needs an additional setting allowing the HTTP repository connection.

**How:** Add the HTTP-allowing setting to the Gradle repository configuration, then refresh the Gradle project.

**Note:** The tutor mentions adding “this line” but does not read its exact syntax in the supplied transcript.

### Step 11 — Build the Gradle JAR

**Why:** The JAR must exist before it can be published.

**How:** From the Gradle project root, run the Gradle build command:

```bash
gradle build
```

Then inspect the generated artifact in:

```text
build/libs/
```

The tutor shows that its name and version correspond to the configured project name and version.

### Step 12 — Publish the Gradle JAR to Nexus

**Why:** The publishing plugin provides the task that uploads the configured artifact to the Nexus repository with the configured credentials.

**How:** From the Gradle project root, run:

```bash
gradle publish
```

The tutor observes a Maven publication task running, upload progress, and a successful result.

### Step 13 — Verify the Gradle artifact in Nexus

**Why:** Verify that the JAR was uploaded into the intended hosted repository.

**How:**

1. Return to the Nexus UI.
2. Switch from the administrative view to **Browse components**.
3. Open **`maven-snapshots`**.
4. Expand the **`com.example`** group path.
5. Locate the application name and version.
6. Expand the component to see the actual **`.jar`** file and its associated metadata files.

The tutor explains that Nexus stores the artifact alongside additional metadata and represents dotted group names as a nested tree.

---

## Part C — Publish a Maven JAR artifact

### Step 14 — Configure Maven's deploy plugin

**Why:** The tutor demonstrates configuring Maven's deploy plugin so Maven can push a JAR to Nexus.

**How:**

1. Open the Java Maven project.
2. Open **`pom.xml`**.
3. Add the **Maven deploy plugin** configuration shown in the lecture.
    ```xml
     <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-deploy-plugin</artifactId>
                <version>3.1.4</version>
            </plugin>
      ```

5. Refresh the Maven project so the plugin is downloaded.

**Note:** The tutor pastes this configuration on screen; its exact XML is not spoken in the transcript.

### Step 15 — Configure `distributionManagement` in `pom.xml`

**Why:** Maven needs to know the remote repository that will receive the snapshot artifact.

**How:**

1. Add a **`distributionManagement`** section in `pom.xml`.
   ```xml
   <distributionManagement>
        <snapshotRepository>
            <id>nexus-snapshots</id>
            <url>http://http://serverip:portnumber/repository/maven-snapshots</url>
        </snapshotRepository>
    </distributionManagement>
    ```
3. Configure a **`snapshotRepository`**. 
4. Set its URL to the existing Nexus **`maven-snapshots`** repository. <url>http://http://serverip:portnumber/repository/maven-snapshots</url>
5. Set a repository **ID**, demonstrated as **`nexus-snapshots`**. <id>nexus-snapshots</id>
   ```xml
   <distributionManagement>
        <snapshotRepository>
            <id>nexus-snapshots</id>
            <url>http://http://serverip:portnumber/repository/maven-snapshots</url>
        </snapshotRepository>
    </distributionManagement>
    ```

The tutor explains that the repository ID distinguishes repositories when several are configured. A release repository would use its own corresponding configuration.

### Step 16 — Create Maven's user-level `settings.xml` with server credentials

**Why:** Maven needs the dedicated Nexus user's login details to authenticate when deploying. The tutor explains that the Maven settings are kept in the user's home-directory `.m2` folder and can be used across Maven projects.

**How:**

1. In the terminal, navigate to the hidden **`ls ~/.m2/`** directory and cd into it **`cd ~/.m2/**`.
2. Observe that its `repository/` subdirectory contains locally downloaded Maven dependencies.
3. At the **same level as** `repository/`, create a file named exactly **`settings.xml`**.
4. In that file, add a `settings` configuration containing `servers`.
5. Add the Nexus server entry with an **ID matching the ID** in `pom.xml` (`nexus-snapshots` in the demonstration).
6. Add the dedicated Nexus user's username and password to the server entry.
7. Save the file.

**Key relationship:** The matching IDs connect Maven's target repository configuration in `pom.xml` to its credentials in `~/.m2/settings.xml`.

```xml
   
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0
          https://maven.apache.org/xsd/settings-1.2.0.xsd">

    <servers>
        <server>
            <id>nexus-snapshots</id>
            <username>YOUR_NEXUS_USERNAME</username>
            <password>YOUR_NEXUS_PASSWORD</password>
        </server>
    </servers>

</settings>
```

### Step 17 — Build the Maven JAR

**Why:** Maven first packages the Java project into an artifact before uploading it.

**How:** From the Maven project root, run:

```bash
mvn package
```

The tutor observes a successful build and locates the JAR under:

```text
target/
```

The JAR name is based on Maven's **`artifactId`** and **`version`**; the tutor also points out the **`groupId`** in `pom.xml`.

### Step 18 — Deploy the Maven JAR to Nexus

**Why:** The Maven deploy command publishes the JAR to the repository set in `distributionManagement`, using credentials from `settings.xml`.

**How:** From the Maven project root, run:

```bash
mvn deploy
```

The tutor points out the Maven deploy plugin in the task output. No username, password or repository URL is passed on the command line because these were configured earlier.

### Step 19 — Verify the Maven artifact in Nexus

**Why:** Confirm that the second Java project appears alongside the Gradle artifact.

**How:**

1. Return to Nexus **Browse components**.
2. Open **`maven-snapshots`**.
3. Expand the **`com.example`** group path.
4. Locate the Maven application's artifact and version next to the Gradle application's artifact.
5. Expand the Maven component and its version to inspect the uploaded JAR.

The tutor explains that both applications appear under the same `com.example` group because they share the same group ID, which Nexus renders as a nested path.

---

## Commands explicitly spoken in the lecture

| Task | Command | Result/location |
|---|---|---|
| Build Gradle JAR | `gradle build` | `build/libs/` |
| Publish Gradle JAR | `gradle publish` | Nexus `maven-snapshots` |
| Build Maven JAR | `mvn package` | `target/` |
| Publish Maven JAR | `mvn deploy` | Nexus `maven-snapshots` |

## What the recording confirms

- Nexus's default Maven snapshots and releases hosted repositories are used; no additional Maven repository is created.
- A dedicated Nexus user and role are created rather than using administrator credentials.
- The role demonstrated uses a repository-view wildcard privilege, although the tutor also discusses least privilege.
- Gradle publishing uses a plugin plus configured publications, repositories, and credentials.
- Maven publishing uses the deploy plugin, `distributionManagement`, and matching server credentials in `~/.m2/settings.xml`.
- The tutor shows successful publishing and browsing of both the Gradle and Maven artifacts.

## Not provided verbatim in the transcript

The tutor says some plugin and build configuration blocks are pasted into the editor from linked Git repositories, but the supplied audio transcript does **not** contain their full literal contents. Therefore this document intentionally does not invent their exact source code or pretend that file screenshots are available. The original linked exercise repository/configuration can be used to recover those exact snippets separately.
