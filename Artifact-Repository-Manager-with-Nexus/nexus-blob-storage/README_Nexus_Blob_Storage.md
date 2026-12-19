# Nexus Repository Manager — Blob Storage

> **DevOps Bootcamp lecture notes** | Topic: Nexus Blob Stores  
> **Source:** Tutor's recording/transcript supplied for this module.  
> **Scope:** This guide follows the tutor's demonstration and explanations. It is not a record that every step has been carried out on my own server.

## Objective

Understand **where Nexus stores uploaded artifacts**, how to inspect its default blob store on the server, how to create a new file blob store, and how to select it when creating a repository.

## What is a blob store, and why do we need it?

When a Java JAR file is published to Nexus, the uploaded artifact and its associated assets need somewhere to be stored. Nexus uses a **blob store** as its internal storage mechanism for the binary parts of artifacts. According to the tutor:

- Blob stores can use local storage on the server running Nexus (in the demonstration, a DigitalOcean Droplet), or cloud-based storage.
- One blob store can serve multiple repositories or repository groups.
- Nexus creates a **default** blob store when it starts, and the existing repositories can use it.
- The Nexus administration UI reports storage usage, blob count, available space, type, and state.

## Step 1 — Open the blob store list in Nexus

**Why:** To see which storage locations Nexus is using for uploaded components and assets.

**How (as demonstrated):**

1. Open Nexus Repository Manager.
2. Switch to the **Administration** view.
3. Under **Repository**, open **Blob Stores**.
4. Observe the automatically created `default` blob store.
5. Open its details. The tutor showed a path named `default`, and explained that the store cannot be deleted while it is used by the existing repositories.

**What to look for:** Type, State, Blob count, Size, and Available space.

## Step 2 — Find the blob data on the Nexus server

**Why:** To connect the storage displayed in the Nexus interface with the actual files on the Linux server.

**How (paths from the recording):**

```bash
cd /opt
ls
cd /opt/sonatype-work/nexus3
ls
cd blobs
ls
cd default
ls
cd content
ls
```

**What the tutor explained:**

- `/opt/sonatype-work/nexus3` is part of Nexus's working data directory in this installation.
- `blobs/` holds the blob stores.
- `blobs/default/` corresponds to the `default` blob store visible in the UI.
- The `content/` directory contains uploaded blob data.
- In the demonstrated example, Nexus organised stored content into folders by year and date. The tutor opened a date folder to show the underlying stored files.

> **Note:** Inspect these directories; do not manually alter artifact files or metadata in the blob store.

## Step 3 — Understand the available blob store types

**Why:** To choose storage that fits the environment hosting Nexus.

The tutor described five choices:

| Type | Explanation from the lecture |
|---|---|
| **File** | Uses the local filesystem of the machine hosting Nexus. |
| **S3** | Stores blobs in an Amazon S3 bucket. |
| **Azure** | Uses Azure Blob Storage. |
| **Google Cloud** | Uses Google Cloud Storage. |
| **Group** | Combines existing blob stores so they can be managed together; it is not itself a storage backend. |

**Tutor's selection principle:** Choose a cloud storage backend that matches where Nexus is running, keeping the data close to the infrastructure; e.g. S3 with AWS, Azure storage with Azure, and Google Cloud Storage with Google Cloud.

## Step 4 — Read the blob store status and capacity information

**Why:** To understand whether the store is functioning and how much data it contains.

| Nexus field | Meaning explained by the tutor |
|---|---|
| **State: Started** | Blob store has initialised and is running as expected. |
| **State: Failed** | Indicates a configuration or startup problem. |
| **Blob count** | Number of blobs currently stored. |
| **Size** | Total size of stored blobs. |
| **Available space** | Remaining/available capacity reported for the store. |

The tutor also demonstrated how the underlying `content` folders relate to the data counted by Nexus.

## Step 5 — Plan the storage before creating a new blob store

**Why:** The tutor stressed that blob store allocation requires planning, because the storage assignment is not freely editable later.

Consider the questions raised in the recording:

- Which repository will use this store?
- Approximately how many JAR files or other artifacts will it store?
- How frequently will new artifacts be uploaded?
- What cleanup policies will apply?
- How much total space will be needed over time?

**Constraints stated in the lecture:** A repository is assigned one blob store; a blob store can be moved to a larger storage device, but cannot be split; and the tutor demonstrated that an existing repository's blob store assignment was not editable in the interface.

## Step 6 — Create a new file blob store

**Why:** To give a new repository its own storage rather than using the `default` store.

**How (tutor's demonstration):**

1. In Nexus Administration, go to **Repository → Blob Stores**.
2. Select **Create blob store**.
3. Select the **File** type.
4. Enter the blob store name **`my store`** (the example name spoken in the recording; use the actual name accepted by your Nexus interface).
5. Configure the **Path** as an absolute filesystem path, where requested.
6. Make sure the path is accessible to the operating-system user running Nexus — in the lab, that user is **`nexus`**.
7. Save/create the blob store.

**Important permission requirement:** The `nexus` user must have sufficient permissions to access and write to the chosen storage path.

The tutor explained that the server-side blob storage was based under:

```text
/opt/sonatype-work/nexus3/blobs/
```

The exact folder name and path for your new store depend on the name/path selected in the interface.

## Step 7 — Verify the new blob store on the server

**Why:** To confirm that Nexus has created the storage location.

The tutor returned to the terminal and listed the blob directory:

```bash
cd /opt/sonatype-work/nexus3
ls blobs
```

**Expected observation in the demonstration:** The existing `default` directory and a directory for the newly created store were visible. The new store had metadata/supporting files but no uploaded artifact content yet, because no repository was assigned to it.

## Step 8 — Assign the blob store when creating a repository

**Why:** A repository needs a blob store to hold its uploaded assets.

**How (tutor's example):**

1. Open **Repository → Repositories** in Nexus Administration.
2. Start creating a new repository — the tutor used **Docker (hosted)** as an example.
3. Find the **Storage** section.
4. Select the newly created blob store from the available stores.
5. Complete the repository creation.

**What the tutor showed:** Existing `maven-snapshots` was attached to the `default` blob store, and its assigned blob store could not be changed from that configuration screen. The new store was intended for use with a newly created repository.

## Step 9 — Understand deletion and modification restrictions

**Why:** To avoid mistakes when planning repository storage.

The tutor highlighted these restrictions in the version/interface demonstrated:

- A blob store already in use by a repository or repository group cannot be deleted.
- The tutor described blob store configuration as not modifiable after creation.
- A repository's blob store selection was shown as fixed once that repository was created.

These points are recorded as **the tutor's explanation and demonstrated behaviour**, not as a claim about every Nexus edition or future version.

## How the pieces fit together

```text
Nexus Repository Manager (DigitalOcean Droplet)
│
├── Maven snapshots repository ──→ default blob store
│                                   └── /opt/sonatype-work/nexus3/blobs/default/
│
└── New hosted repository ───────→ new file blob store
                                    └── storage location configured on the server
```

## Lecture checklist

- [ ] Locate the default blob store in Nexus Administration.
- [ ] Examine its type, state, blob count, size and available space.
- [ ] Inspect `/opt/sonatype-work/nexus3/blobs/default/` on the Nexus server.
- [ ] Identify the five blob store types described by the tutor.
- [ ] Plan capacity and repository assignment.
- [ ] Create a new File blob store.
- [ ] Confirm that the `nexus` Linux user can access its path.
- [ ] Check that the new store appears under `blobs/`.
- [ ] Select the new blob store while creating a hosted repository.

## Key takeaways

1. **Repositories organise components; blob stores hold their binary data.**
2. **Storage can be local or cloud-based**, depending on the blob store type.
3. **Nexus controls storage through its administration UI**, while the underlying data may be visible on the server filesystem.
4. **Linux permissions matter:** Nexus must be able to read and write its storage location.
5. **Plan storage assignments in advance**, because the tutor's demonstrated interface restricted changing them later.

---

*Prepared from the supplied Blob Storage lecture transcript. No independent deployment outcomes or unspoken tutor commands have been added.*
