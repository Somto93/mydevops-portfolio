# Nexus Repository Manager REST API — Lecture Notes

> **Source:** Lecture recording/transcript provided for the Nexus REST API section. The steps and explanations below follow the tutor's sequence. The tutor described the commands on screen but did **not** dictate the complete `curl` command syntax, so the `curl` examples below are **reconstructed templates**, not verbatim quotations.

## Objective

Use the Nexus REST API to retrieve repository and artifact information programmatically instead of navigating the Nexus UI. This is useful in CI/CD pipelines and build automation, including finding artifacts and versions that can be deployed to staging or production.

## Prerequisites mentioned in the lecture

- A running Nexus Repository Manager accessible by an IP address and port.
- A Nexus user with privileges on the repository you want to inspect (or an administrator account for broader visibility).
- A terminal with `curl` or another tool capable of sending HTTP requests.
- The Nexus base URL. The tutor used **HTTP** in the lab; the server IP was shown on screen, not spoken in the transcript.

In the examples below, replace `NEXUS_HOST` with your own server's address and use the actual Nexus username. The `-u USERNAME` form prompts for the password rather than embedding it in your command history.

## Step 1 — Understand why the Nexus REST API is useful

**Why:** When teams publish new artifacts frequently, it becomes difficult to manually track repositories, components, and available versions. A CI/CD system may need to discover which artifact and version to deploy.

**What the tutor explained:** The API can return repository information, components, versions, and asset details in JSON. Scripts and pipelines can use that information to make deployment decisions.

## Step 2 — Authenticate requests using a Nexus account

**Why:** API results depend on the permissions of the account making the request. The tutor demonstrated that a user with access to `maven-snapshots` saw fewer repositories than the admin user.

**How:** Supply the Nexus user's credentials with the HTTP request. The tutor used `curl` to send requests; these examples use its basic-auth option.

```bash
# Example syntax — prompts for the Nexus password
curl -u YOUR_NEXUS_USERNAME \
  "http://NEXUS_HOST:8081/service/rest/v1/repositories"
```

**Expected behavior:** A restricted account sees only information its permissions allow; an administrator has broader access. The tutor's example returned **one repository** for the restricted user and **seven repositories** for the admin.

> **Security note (editorial):** The recording used HTTP in the lab and described supplying username/password with requests. For credentials in real environments, use HTTPS. Avoid typing passwords directly into commands where they can appear in shell history.

## Step 3 — List all repositories visible to the user

**Why:** To discover which repositories exist without manually browsing the Nexus UI.

**Endpoint stated in the recording:**

```text
GET /service/rest/v1/repositories
```

**Example request:**

```bash
curl -u YOUR_NEXUS_USERNAME \
  "http://NEXUS_HOST:8081/service/rest/v1/repositories"
```

**What to look for:** JSON entries that describe each visible repository, including its **name**, **URL**, **type**, and **format**. The tutor compared a restricted user's response with an administrator's response to demonstrate role-based access.

## Step 4 — List components in a selected repository

**Why:** To inspect the artifacts stored in one repository, such as `maven-snapshots`.

**Endpoint and query parameter stated in the recording:**

```text
GET /service/rest/v1/components?repository=maven-snapshots
```

**Example request:**

```bash
curl -u YOUR_NEXUS_USERNAME \
  "http://NEXUS_HOST:8081/service/rest/v1/components?repository=maven-snapshots"
```

**What the response contains:** A JSON `items` array containing component information. In the demonstration, the components included **`my-app`** (published using Gradle) and **`java-maven-app`** (published using Maven). Components showed their assets, including JAR files and additional metadata files.

**Permission demonstration:** The restricted user could inspect `maven-snapshots` but did not have access to other repositories. When the tutor queried `maven-releases` as admin, it returned an empty `items` list because that repository contained no components in the example.

## Step 5 — Identify a component ID and its assets

**Why:** Nexus assigns a unique component ID that can be used to retrieve exactly one component without specifying a repository name again.

**How:** Examine the JSON response from Step 4 and copy the component's `id`. The tutor showed the ID in the response and used it in the next request.

**Important data in the response:**

- Component identifiers and fields such as group, name and version.
- An `assets` list representing the files belonging to the component.
- For each asset, information such as its **download URL**, repository path and other metadata.

The tutor illustrated the Maven group `com.example` appearing as a hierarchy in the Nexus UI, with multiple artifacts grouped beneath it.

## Step 6 — Get a single component using its ID

**Why:** To retrieve the details and assets of just one component.

**Endpoint stated in the recording:**

```text
GET /service/rest/v1/components/{component-id}
```

**Example request:**

```bash
curl -u YOUR_NEXUS_USERNAME \
  "http://NEXUS_HOST:8081/service/rest/v1/components/COMPONENT_ID"
```

Replace `COMPONENT_ID` with an ID returned in Step 4.

**Expected result:** One JSON component object, with fields such as group, name, version and an array of assets. A repository query parameter is not needed for this endpoint because the component ID identifies the component.

## Step 7 — Find an asset's download URL

**Why:** The asset's `downloadUrl` is the location from which the actual JAR or other file can be retrieved.

**How:** Read the `downloadUrl` field for the desired asset in the components response (Step 4 or Step 6). The tutor demonstrated opening a download URL in the browser to inspect its contents.

**Note:** The transcript describes using the download URL but does not dictate an exact artifact-download `curl` command.

use this script in downloading the jar file 
```scripts
  wget --user=(remove the bracket and add your nexus username) --ask-password \
"http://serverip:portnumber/repository/maven-snapshots/com/example/java-maven-app/1.1.0-SNAPSHOT/java-maven-app-1.1.0-20261220.081812-1.jar" \
-O java-maven-app.jar 
```

## Step 8 — Understand the automation use case

**Why:** An automated deployment may need to select an artifact version, download it and deploy it without someone browsing Nexus manually.

**Workflow described by the tutor:**

1. Query the repositories available to the account.
2. Select a repository and list its components.
3. Read component IDs, names and versions from the response.
4. Retrieve a particular component by ID.
5. Obtain the relevant asset's download URL.
6. Fetch the artifact and deploy it to a server.

The tutor described this as a possible script or CI/CD pipeline workflow; **the recording does not contain a completed deployment script or a demonstrated latest-version selection algorithm**.

## API reference table from the recording

| Purpose | HTTP request / field | Result |
| --- | --- | --- |
| List visible repositories | `GET /service/rest/v1/repositories` | Repository names, URLs, types, formats |
| List components in a repository | `GET /service/rest/v1/components?repository=maven-snapshots` | Components and their assets |
| Retrieve one component | `GET /service/rest/v1/components/{component-id}` | One component and its assets |
| Locate an artifact file | Asset `downloadUrl` | URL for the specific file |

## Key takeaways

- Nexus REST API enables scripted and CI/CD access to artifact metadata.
- Requests are authenticated, and **user privileges affect which resources are visible**.
- The response format demonstrated was **JSON**.
- Components are made up of assets, including the main artifact and related metadata files.
- A component ID uniquely identifies the component in the tutor's example.
- `downloadUrl` helps automation fetch a selected artifact.
- The recording introduces the workflow but does not implement a complete automated download-and-deploy script.

## Lecture coverage checklist

- [x] Why the REST API matters for CI/CD automation
- [x] Authentication and permissions demonstration
- [x] Listing repositories
- [x] Listing components in one repository
- [x] Looking up one component by ID
- [x] Finding asset download URLs
- [x] Explaining possible deployment automation
- [ ] Writing and executing an end-to-end automated deployment script (not covered in this recording)
