# Nexus Repository Manager — Cleanup Policies and Scheduled Tasks

> **Source:** TechWorld with Nana lecture recording/transcript provided in this conversation. This guide follows the tutor's explanation and demonstration. It documents **what the tutor demonstrated**, not confirmation that these operations were performed on my own Nexus server.

## Objective

Learn how Nexus cleanup policies select old or unused components, how a policy is associated with a repository, how scheduled tasks apply the policy, and why **soft deletion is not the same as freeing disk space**.

> [!CAUTION]
> The tutor deliberately demonstrated a **match-all** cleanup policy on `maven-snapshots`. When executed, it removed **all components** from that repository. Do **not** use a match-all policy on a repository whose artifacts you need to keep. Preview the results carefully before saving or running any cleanup tasks.

## Step 1 — Open Cleanup Policies in Nexus

**Why:** Cleanup policies define the rules for identifying components that should be removed so storage can be used for newer artifacts.

**How (as demonstrated):**

1. Open Nexus in the **Administration** view.
2. Select **Cleanup Policies**.
3. The tutor's list was initially empty.
4. Choose to create a new cleanup policy.

## Step 2 — Choose the policy name and format

**Why:** A cleanup policy applies criteria for a package format.

**How:**

1. Provide a name for the new policy (the tutor did not state the exact name).
2. Set **Format** to **Maven 2**.
3. Review the option controlling whether the policy considers **releases**, **snapshots/pre-releases**, or **both**.
4. The tutor left this setting at its default, covering **both**.

## Step 3 — Understand the cleanup criteria

**Why:** The rules identify which components qualify for cleanup.

The tutor described three kinds of matching criteria:

| Criterion | Meaning | Example mentioned in the lecture |
|---|---|---|
| Published age | Match components published before a threshold | Older than **30 days** |
| Last downloaded | Match components whose assets have not been downloaded for a period | Not downloaded for **20 days** |
| Asset/component name matching | Use expressions or regular expressions to target particular names or versions | An expression matching **all Maven 2 components** for demonstration |

The tutor explained that criteria can be used separately or in combination. The **30-day** and **20-day** values were explanatory examples, **not the final settings used in the demonstration**.

For the actual demonstration, the tutor cleared the age-based options because the example repository contained only recently uploaded artifacts, and used a regular expression intended to match everything. **The exact regular expression was not spoken aloud in the recording**, so it is not reproduced here.

## Step 4 — Preview the cleanup results

**Why:** A cleanup policy can have a wide effect, so previewing prevents accidental deletion of important artifacts.

**How:**

1. After configuring the policy's match criteria, choose **Preview Results**.
2. Select the repository to preview: **`maven-snapshots`**.
3. Examine the components Nexus says would match the policy.
4. Confirm that the results match your intention before proceeding.

The tutor emphasised that **the policy is defined independently of a specific repository**; the repository is chosen when previewing and when subsequently assigning the policy.

## Step 5 — Save the cleanup policy

**Why:** Saving creates the reusable cleanup policy in Nexus, but does **not yet make it active against a repository**.

**How:** Click **Save** after reviewing the settings and preview.

At this stage the policy exists as a resource in Nexus, but has not been attached to a repository.

## Step 6 — Assign the policy to `maven-snapshots`

**Why:** The cleanup policy only affects a repository once it is associated with that repository.

**How:**

1. In **Administration**, open the **Repositories** list.
2. Select **`maven-snapshots`**.
3. Find the **Cleanup Policy** option near the end of the repository settings.
4. Select the cleanup policy just created.
5. Click **Save**.

The tutor noted that **one cleanup policy can be assigned to multiple repositories**. In the demonstration, it was assigned to `maven-snapshots` because that repository contained the example JAR artifacts.

## Step 7 — Locate the automatic cleanup service task

**Why:** Creating and assigning a cleanup policy does not immediately delete components. A scheduled task applies the policy.

**How:**

1. Open **Administration → System → Tasks**.
2. Find the **Cleanup Service** task.
3. Review its **Waiting** status and scheduled execution time.

The tutor explained that the cleanup task normally executes **once a day**, around the beginning of the day, in the demonstrated setup. The specific execution time can be checked in Nexus.

## Step 8 — Create a blob store compaction task

**Why:** Cleanup initially marks components for deletion. That is a **soft delete**, which does **not** immediately reclaim the underlying disk space. Compaction is necessary to physically reclaim storage after the appropriate cleanup tasks.

**How (as demonstrated):**

1. Go to **Administration → System → Tasks**.
2. Choose to **Create Task**.
3. Select **Admin — Compact Blob Store** (task label as described by the tutor).
4. Select the **`default`** blob store, because `maven-snapshots` uses that store.
5. Configure the task frequency. The tutor showed that it can be run **manually** or scheduled.
6. Schedule it **after** the cleanup service task. The tutor selected the following day at around **03:00** as an example.
7. Create the task.

**Important:** The sequence matters: compaction should not be expected to remove content until the earlier cleanup and unused-blob processing have taken place.

## Step 9 — Run the cleanup service manually (demonstration)

**Why:** Test the cleanup policy immediately rather than waiting for the next scheduled execution.

**How:**

1. In **System → Tasks**, select the cleanup service task.
2. Execute the task manually.
3. Check that the task's **Last Result** shows **OK**.
4. Return to **Browse → `maven-snapshots`**.

**Observed in the lecture:** Because the policy matched everything, **`maven-snapshots` appeared empty** after the cleanup service ran.

> [!WARNING]
> This is a destructive demonstration. A successful task with a match-all policy means all matching repository components can disappear from the repository browser. Do not reproduce this on an important repository.

## Step 10 — Confirm that soft-deleted data still occupies storage

**Why:** Removing components from the repository view is not the same as reclaiming disk space.

**How:**

1. Return to **Administration → Blob Stores**.
2. Inspect the **`default`** blob store.
3. Note that its stored blob count and occupied space have not yet been fully reclaimed.

The tutor explained that cleanup had **marked** blobs for deletion, but the underlying files still existed on the Nexus server.

## Step 11 — Run the unused Maven 2 blobs cleanup task

**Why:** The tutor stated that this task processes the blobs marked for deletion and prepares them for removal from the blob store.

**How:**

1. Open **Administration → System → Tasks**.
2. Find or configure the task called **Cleanup Unused Maven 2 Blobs** (wording from lecture).
3. Run this task **before** compacting the blob store.
4. Confirm that it completes before proceeding.

## Step 12 — Compact the blob store

**Why:** The compaction task reclaims the disk space occupied by the deleted blobs.

**How:**

1. Return to **System → Tasks**.
2. Select the **Compact Blob Store** task for **`default`**.
3. Run it manually, as the tutor demonstrated.
4. Inspect the blob store's **Blob Count** and **Size** in Nexus.
5. Inspect the store's content on the server, which the tutor had previously shown under:

```text
/opt/sonatype-work/nexus3/blobs/default/content
```

**Observed in the lecture:** The data-containing folder was removed, leaving some system files. The blob count and occupied size were reduced.

## End-to-end sequence from the lecture

```text
Create Maven 2 cleanup policy
        ↓
Choose cleanup criteria
        ↓
Preview results for maven-snapshots
        ↓
Save policy
        ↓
Assign policy to maven-snapshots
        ↓
Cleanup Service task runs (scheduled or manual)
        ↓
Components disappear from repository view
        ↓
Blobs remain on disk (soft deletion)
        ↓
Run Cleanup Unused Maven 2 Blobs task
        ↓
Run Compact Blob Store task for default
        ↓
Disk space is reclaimed
```

## Key terms

| Term | Meaning in the lecture |
|---|---|
| **Cleanup policy** | Rules that select components for cleanup based on age, downloads, or name expressions. |
| **Preview Results** | A way to check which components match before the policy is enforced. |
| **Cleanup Service** | Scheduled Nexus task that applies cleanup policies. |
| **Soft delete** | Components are marked for deletion but their storage has not yet been reclaimed. |
| **Cleanup Unused Maven 2 Blobs** | The task demonstrated before blob store compaction. |
| **Compact Blob Store** | Task that physically reclaims space from eligible deleted blobs. |
| **Blob count / Size** | Blob-store measurements used to verify storage reduction. |

## Practical checklist (to complete on my own Nexus)

- [ ] Open Cleanup Policies in Nexus administration.
- [ ] Create a Maven 2 policy with safe, intentional matching rules.
- [ ] Preview matching components before saving.
- [ ] Assign the policy to an appropriate test repository.
- [ ] Inspect the cleanup service schedule.
- [ ] Configure the compact blob store task for the correct store.
- [ ] Test the cleanup task only on disposable artifacts.
- [ ] Run unused Maven 2 blob cleanup before compaction, following the demonstration.
- [ ] Run blob store compaction.
- [ ] Verify both repository contents and blob-store statistics afterward.

---

**Source accuracy note:** This document reflects the provided lecture transcript. The tutor's exact policy name and exact matching regular expression were not supplied, and therefore are not invented here. The recorded demonstration used an intentionally destructive match-all policy; these instructions should be adapted carefully before use in a real repository.
