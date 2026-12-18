# Nexus Repository Manager — Create a User and Assign a Publishing Role

> **DevOps Bootcamp | Artifact Repository Manager with Nexus**  
> Topic: Publishing Java artifacts from Maven and Gradle to a Nexus Maven hosted repository.

## Objective

Create a dedicated Nexus account for the Java project team, assign it a repository-specific publishing role, and use that account (not the Nexus administrator) when publishing a JAR with Maven or Gradle.

## What the tutor explained

- Nexus normally includes **`maven-releases`** and **`maven-snapshots`** hosted repositories. The exercise can use an existing hosted Maven repository rather than creating another one.
- Before Maven or Gradle can publish a JAR, the tool needs the **repository URL** and **credentials**.
- Developers should not receive the Nexus administrator username/password. Instead, create a dedicated Nexus user with only the permissions needed for the project's repository.
- Associate permissions with a **role**, then assign that role to the **user**.

### Nexus permissions and users: the relationship

```text
Maven hosted repository (e.g. maven-snapshots)
           ↑
Specific privileges (browse, read, add; edit if needed)
           ↑
Custom role (e.g. java-publisher)
           ↑
Nexus user (e.g. java-deployer)
           ↑
Maven / Gradle authenticates to publish a JAR
```

## Step 1 — Open Nexus Security → Users

Sign in to the Nexus web console with an administrative account used only for setup. In the left navigation, select **Settings → Security → Users**.

![Screenshot of Nexus Settings, Security section, and Users navigation](images/nexus-security-users.webp)

*Screenshot 1 — The tutor navigates to **Security → Users**. The page is loading in the captured frame.*

## Step 2 — Create a repository-specific role

Under **Settings → Security → Roles**, choose **Create role** (typically a Nexus role), then configure a separate publishing role.

| Field | Suggested lab example |
|---|---|
| Role ID | `java-publisher` |
| Name | `Java Artifact Publisher` |
| Description | Publish Java artifacts to the selected Maven hosted repository |
| Scope | Prefer the specific Maven hosted repository (e.g. `maven-snapshots`) |

Select **Edit Privileges**. For snapshot publishing, look for these repository-view permissions:

```text
nx-repository-view-maven2-maven-snapshots-browse
nx-repository-view-maven2-maven-snapshots-read
nx-repository-view-maven2-maven-snapshots-add
```

The `edit` permission may be required for replacing or updating existing artifacts where the repository's deployment policy permits it. Do not grant `delete` or broad administrative permissions unless justified.

For a release repository, replace `maven-snapshots` in the privilege names with `maven-releases`. The exact available permissions depend on your Nexus configuration.

### What the tutor's role screenshot shows

![Nexus role details showing ID nx-java, name nexusjar, description indicating Maven read access, and one privilege selected](images/nexus-role-details.webp)

*Screenshot 2 — Role details: **ID `nx-java`**, displayed **Name `nexusjar`**, description **“Grants read access to all Maven repositories”**, and **1 privilege selected**.*

**Important distinction:** This screenshot does **not** demonstrate that the role can publish. Its description indicates read access and the selected privilege is not expanded. For the exercise, confirm that the role assigned to your publishing user actually includes **`add`** for the target repository. Instead of modifying an existing/built-in role, it is safer to create a new custom role for the team.

## Step 3 — Create a Nexus user for the Java team

Go back to **Settings → Security → Users** and choose **Create local user** (wording may vary by Nexus version).

| Field | Example |
|---|---|
| User ID | `java-deployer` |
| First/last name | Java / Publisher |
| Email | Team-controlled email address |
| Password | Strong unique password or token |
| Status | Active |
| Assigned role | `java-publisher` |

Save the user. Do **not** paste passwords, tokens, or administrator credentials into screenshots, Git repositories, or README files.

## Step 4 — Confirm the target Maven repository URL

Open **Settings → Repository → Repositories**, then copy the URL of the **hosted** repository. Typical lab URLs look like:

```text
http://<NEXUS_HOST>:8081/repository/maven-snapshots/
http://<NEXUS_HOST>:8081/repository/maven-releases/
```

Use `*-SNAPSHOT` versions in `maven-snapshots` and release versions such as `1.0.0` in `maven-releases`. Use **HTTPS** when deploying outside an isolated lab.

## Step 5 — Configure the build tool to authenticate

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

Store credentials outside the project, such as in `~/.gradle/gradle.properties` (never commit this file):

```properties
nexusUsername=java-deployer
nexusPassword=YOUR_SECRET
```

Publish from the project directory:

```bash
./gradlew clean build
./gradlew publish
```

> This publishes the **standard Java component**. If the exercise uses a Spring Boot executable `bootJar`, configure publication of that artifact explicitly rather than assuming `components.java` publishes the executable JAR.

### Maven (`pom.xml`)

```xml
<distributionManagement>
  <snapshotRepository>
    <id>nexus-snapshots</id>
    <url>http://NEXUS_HOST:8081/repository/maven-snapshots/</url>
  </snapshotRepository>
</distributionManagement>
```

Create/edit `~/.m2/settings.xml` **outside the Git repository**:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0">
  <servers>
    <server>
      <id>nexus-snapshots</id>
      <username>java-deployer</username>
      <password>YOUR_SECRET</password>
    </server>
  </servers>
</settings>
```

The `<id>` in `settings.xml` must match the repository ID in `pom.xml`. Publish with:

```bash
mvn deploy
```

For release publication, configure a matching `<repository>` entry pointing to `maven-releases` instead.

## Step 6 — Verify permissions and publication

1. Try publishing with the dedicated `java-deployer` user, not `admin`.
2. In Nexus, open **Browse → maven-snapshots** (or `maven-releases`).
3. Confirm the group, artifact ID, version, and JAR/POM assets appear.
4. If publishing fails with **401**, check credentials; for **403**, check role privileges, repository scope, and deployment policy. If the artifact is missing, confirm the publication type, version, URL and build output.

## Progress checklist

- [ ] Confirm existing Maven hosted repository and copy its URL
- [ ] Create a custom Java publishing role
- [ ] Assign repository-specific browse/read/add privileges
- [ ] Create the Java project user and assign the role
- [ ] Configure Maven or Gradle credentials securely
- [ ] Build and publish the JAR
- [ ] Verify the artifact in Nexus Browse

**Status:** These screenshots document the tutor's UI walkthrough. They do not establish that the full publishing role, new user, or JAR upload has been completed in my own Nexus instance.

## Lessons learned

- **Roles** group privileges; **users** are assigned roles.
- **Authentication** proves who the user is; **authorization** determines which repositories/actions are allowed.
- Nexus can centrally host versioned Maven artifacts built with **Gradle** or **Maven**.
- Use **least privilege** and never share the Nexus administrator credentials with a development team.

---

**Attribution:** Notes based on the TechWorld with Nana Nexus publishing lecture explanation and the two supplied screenshots. Example role/user names and configuration snippets are implementation guidance, not values verified from the tutor's screens.
