# Nexus Repository Manager: Components vs Assets

> **Module:** Artifact Repository Manager with Nexus  
> **Topic:** Understanding components and assets  
> **Source:** Lecture transcript provided for this topic

## Learning objective

Understand the difference between a **component** and an **asset** in Nexus Repository Manager, including how that distinction appears in the repository browser and the Nexus REST API, and how Docker repositories use layers.

## Step 1 — Open a repository and identify its components

**Why:** The repository browser helps us see how Nexus organises uploaded applications and packages.

**How the tutor demonstrates it:**

1. Switch to the Nexus **user view**.
2. Open the **snapshots** repository.
3. Observe the tree-like grouping of the uploaded entries.
4. Identify the components at the higher level of the tree.

**Explanation:** A component is a higher-level representation of the application or package uploaded to Nexus. The repository browser displays a grouping structure, including the component's group information.

## Step 2 — Expand a component to see its assets

**Why:** An uploaded component may consist of several individual files.

**How the tutor demonstrates it:**

1. Expand a component in the repository browser.
2. Open its version folder.
3. Look at the individual files belonging to the component.

**Examples mentioned in the lecture:**

- JAR files
- POM files
- XML metadata files

**Explanation:** These individual files are called **assets**. A component can have **multiple assets**, although some components have only **one asset**.

## Step 3 — Recognise components and assets in the Nexus REST API

**Why:** This structure matters when querying repository contents programmatically.

**What the tutor explains:** When a Nexus API request lists components, each component is represented as an object, and that object includes a list of assets associated with it.

**Conceptual structure (illustrative, not a captured API response):**

```text
Repository
└── Component (application/package)
    ├── Asset: JAR file
    ├── Asset: POM file
    └── Asset: XML metadata file
```

**Key point:** A list of components is not the same as a list of individual files. To find a particular file, inspect the component's assets.

## Step 4 — Understand the distinction

| Term | Meaning from the lecture | Example |
| --- | --- | --- |
| **Component** | Abstract, high-level definition of the application or package uploaded to Nexus | A Java application package |
| **Asset** | Actual individual file or physical package associated with that component | Its JAR, POM, or XML file |

**Relationship:** One component can contain one or more assets.

## Step 5 — Understand Docker components and layers

**Why:** Docker repositories illustrate that an asset can be reused across components.

**What the tutor explains:**

1. Docker image entries are treated as components in Nexus.
2. Docker uses uniquely identified layers, which the lecture describes as assets.
3. Multiple Docker images may share the same layer.
4. For example, different application images may reuse a common underlying layer.

**Conceptual illustration:**

```text
Docker image A (component) ──┐
                            ├── Shared layer (asset)
Docker image B (component) ──┘
```

This illustrates the lecture's explanation of shared Docker layers; it is not a literal view of the Nexus storage layout.

## Step 6 — Understand why Nexus uses the word “component”

Nexus supports different package formats. Instead of using a different general term for every type of uploaded item, Nexus calls them **components**.

Examples given by the tutor include:

- Docker images
- ZIP archives
- Java archives
- Other artifacts and packages

**Key takeaway:** A **component** identifies the logical package or application, while **assets** are the individual files that belong to it.

## Lecture recap

- Components are the logical, high-level items shown in Nexus repositories.
- Assets are the individual files associated with a component.
- A component can have one or multiple assets.
- Nexus REST API component results include asset lists.
- Docker layers illustrate how assets can be shared by multiple components.
- Nexus uses **component** as a general term across different package formats.

## Scope of these notes

These notes follow the supplied recording only. The tutor described repository browsing and the REST API conceptually in this segment, but did **not** demonstrate new terminal commands or a complete API request in this recording.

---

**Source:** TechWorld with Nana — *Nexus Repository Manager: Components vs Assets* (user-provided lecture transcript).
