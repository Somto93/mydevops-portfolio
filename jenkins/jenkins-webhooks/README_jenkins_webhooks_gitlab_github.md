# Automatically Trigger Jenkins Pipelines with Webhooks — GitLab & GitHub

> **DevOps Bootcamp — Jenkins CI/CD**  
> **Lesson 1:** GitLab webhooks (following the tutor's demonstration)  
> **Lesson 2:** GitHub webhooks (additional hands-on lesson adapted to my environment)

## Table of contents

1. [Learning objectives](#learning-objectives)
2. [How Jenkins jobs are triggered](#how-jenkins-jobs-are-triggered)
3. [How webhooks work](#how-webhooks-work)
4. [Lesson 1 — GitLab (tutor's walkthrough)](#lesson-1--gitlab-tutors-walkthrough)
   - [A. Regular Pipeline](#a-gitlab-regular-pipeline)
   - [B. Multibranch Pipeline](#b-gitlab-multibranch-pipeline)
5. [Lesson 2 — GitHub (additional practical walkthrough)](#lesson-2--github-additional-practical-walkthrough)
   - [A. Check the Jenkins environment](#a-check-the-jenkins-environment)
   - [B. GitHub → regular Pipeline](#b-github--regular-pipeline)
   - [C. GitHub → Multibranch Pipeline](#c-github--multibranch-pipeline)
   - [D. Alternative: GitHub Branch Source](#d-alternative-github-branch-source)
6. [Testing, troubleshooting, and security](#testing-troubleshooting-and-security)
7. [Comparison and takeaways](#comparison-and-takeaways)
8. [References](#references)

---

## Learning objectives

By the end of these lessons, I should be able to:

- Explain manual, scheduled, and event-driven Pipeline triggers.
- Configure a Git provider to notify Jenkins after a push.
- Configure **regular Pipeline** triggers and **Multibranch Pipeline** branch indexing.
- Verify webhook delivery and Jenkins execution end to end.
- Distinguish Jenkins **SCM credentials**, **provider API tokens**, and **webhook trigger tokens**.
- Apply the same CI/CD concept to both GitLab and GitHub.

## How Jenkins jobs are triggered

| Method | Meaning | Example |
|---|---|---|
| Manual | User clicks **Build Now** | A deliberately approved production deployment |
| Scheduled | Jenkins uses a time-based trigger | Nightly, long-running Selenium or end-to-end testing |
| Webhook / event-driven | Git hosting service sends Jenkins an HTTP notification | Build after a push to `main` or `feature/payment` |

**Important:** Production deployment often needs a separate manual approval or a protected deployment workflow, even if CI tests are triggered automatically.

## How webhooks work

```mermaid
flowchart LR
    A[Developer makes commit] --> B[Push to GitLab or GitHub]
    B --> C[Webhook sends HTTP POST]
    C --> D[Jenkins webhook endpoint]
    D --> E[Pipeline trigger or multibranch scan]
    E --> F[Test / Build / Deploy as configured]
```

A webhook is not a Jenkins job or a Git operation. It is an **HTTP event notification** sent by GitLab or GitHub to a reachable Jenkins endpoint. A valid delivery does **not** by itself guarantee a build: the job must be configured to react to the event, and branch/revision rules must match.

---

# Lesson 1 — GitLab (tutor's walkthrough)

> This section documents what the tutor demonstrated using **GitLab**. Job names and UI labels are those described in the lecture. The plugin configuration demonstrated in the recording is one supported approach, not the only modern GitLab integration method.

## A. GitLab: regular Pipeline

### Step 1 — Install GitLab Plugin

1. Open **Manage Jenkins → Plugins → Available plugins**.
2. Search for **GitLab** (GitLab Plugin).
3. Install and restart Jenkins if prompted.
4. Open **Manage Jenkins → System** and locate **GitLab** configuration.

The plugin adds GitLab-specific settings and build triggers to applicable Jenkins jobs.

### Step 2 — Create GitLab access token

In GitLab, open the account's **Access Tokens** settings (menu labels may vary with GitLab version).

1. Create a token named, for example, `Jenkins`.
2. Set an appropriate expiration date.
3. Grant the necessary permissions. The tutor selects the `api` scope for the GitLab API integration.
4. Copy the token once and save it securely.

**Security note:** Treat the token as a password. Use the minimum required scope, expiration, and a dedicated service/bot identity when appropriate.

### Step 3 — Register GitLab connection in Jenkins

Navigate to **Manage Jenkins → System → GitLab**:

| Field | Tutor's example |
|---|---|
| Connection name | `GitLab connection` |
| GitLab host URL | `https://gitlab.com` |
| API credentials | Jenkins credential of type **GitLab API token** |

To add the credential: **Add → Jenkins → Global scope → GitLab API token**, paste the token, give it an ID/name, save, then select it in the connection. The GitLab API token credential type appears after installing the relevant plugin.

> GitLab *API authentication* lets Jenkins talk to GitLab. This is separate from authentication for fetching Git source code and from authentication of webhook HTTP requests.

### Step 4 — Enable GitLab trigger in the Jenkins Pipeline job

1. Open the **regular Pipeline job** (lecture example: `my-pipeline`).
2. Select **Configure**.
3. Select the configured **GitLab connection** if the UI offers it.
4. Under **Build Triggers**, enable **Build when a change is pushed to GitLab**.
5. Select the desired events (the tutor uses **Push events**).
6. Save.

The GitLab plugin exposes a project-specific receiving URL, typically:

```text
https://JENKINS_HOST/project/my-pipeline
```

The path is the Jenkins plugin endpoint. **Do not** configure a generic `/job/my-pipeline/build` URL in place of it.

### Step 5 — Configure GitLab → Jenkins integration

In the tutor's GitLab repository:

1. Go to **Settings → Integrations → Jenkins** (the exact UI can change).
2. Enable the Jenkins integration.
3. Enable **Push events**; leave other events disabled unless needed.
4. Enter the **Jenkins server URL** and the **Jenkins job name** (`my-pipeline`).
5. Provide the required Jenkins authentication details for that integration, as demonstrated.
6. Save and use the integration's **Test settings** action.

The Jenkins server must be reachable from GitLab. `localhost` on a developer's computer is not a usable external webhook destination.

**Security improvement over the lecture demo:** Prefer **HTTPS** and least-privilege authentication. Do not disable TLS/SSL verification merely for convenience in a real deployment.

### Step 6 — Test

The tutor first tests the integration from GitLab, then changes the `Jenkinsfile` in the `feature/payment` branch and commits it.

**Observed result from the lecture:** Jenkins starts the corresponding regular Pipeline automatically; its console log contains the updated test message.

## B. GitLab: Multibranch Pipeline

The tutor explains that the GitLab trigger checkbox available in a regular Pipeline did not work in the same way for the **Multibranch Pipeline** used in the demonstration. Child branch jobs are managed by the parent and their configuration is generally read-only.

### Step 1 — Install Multibranch Scan Webhook Trigger

1. Go to **Manage Jenkins → Plugins**.
2. Find **Multibranch Scan Webhook Trigger**.
3. Install it; restart if Jenkins requests it.

This plugin is general-purpose; it is **not GitLab-only**.

### Step 2 — Configure the parent Multibranch Pipeline

1. Open the **parent Multibranch Pipeline** job.
2. Click **Configure → Scan Multibranch Pipeline Triggers**.
3. Enable **Scan by webhook**.
4. Supply a **long, random, unique trigger token** and save.

The plugin provides an endpoint of this form:

```text
https://JENKINS_HOST/multibranch-webhook-trigger/invoke?token=YOUR_RANDOM_TOKEN
```

> The token is an authorization secret, **not** simply a descriptive label. Use a securely generated random string. The webhook URL itself contains the token; never commit that full URL to a public repository.

### Step 3 — Configure a GitLab generic webhook

In GitLab **Repository → Settings → Webhooks**:

1. Add the Jenkins **Multibranch Scan Webhook Trigger** endpoint.
2. Enable **Push events**.
3. Save.
4. Test delivery using the webhook's test feature, if available.

The lecture leaves GitLab's optional separate *secret token* empty because the scan plugin's URL already contains a token. This is **specific to the plugin workflow**; do not assume that Jenkins validates GitLab's standard signature header. For stronger protection, use HTTPS, private networking, restricted ingress, or another receiver that validates GitLab's webhook secret.

### Step 4 — Verify

The tutor changes a file in `feature/payment` and commits it.

**Observed result from the lecture:** The GitLab push webhook calls Jenkins, the parent Multibranch Pipeline is scanned, and the changed branch receives a new build automatically.

**Important nuance:** A scan updates branch jobs and builds changed revisions according to the multibranch project's build strategies. It does not necessarily rebuild every branch on every webhook.

### Alternative outside the lecture

Modern installations may use **GitLab Branch Source** to support GitLab multibranch projects and their webhook integrations. The steps above deliberately preserve the approach demonstrated in the lecture.

---

# Lesson 2 — GitHub (additional practical walkthrough)

> This section applies the same webhook concepts to **GitHub**, which is where I host my own example repositories. Unlike Lesson 1, this is a practical GitHub adaptation, not a transcription of the tutor's GitLab demo.

## My practice environment

| Component | Example configuration |
|---|---|
| Jenkins server | Docker-hosted Jenkins on a DigitalOcean Ubuntu VM |
| Jenkins URL used in earlier exercises | `http://134.199.150.91:8080` |
| Application Git repository | `https://github.com/Somto93/jenkins-basic-demo.git` |
| Shared Library | `https://github.com/Somto93/jenkins-shared-library.git` |
| Regular Pipeline job | `my-pipeline` |
| SCM credentials ID | `gitlogindetails` |
| Branch previously used for practice | `dev` |

**These values describe the practice environment, not a live health check.** Verify that the DigitalOcean address and port still work before adding a webhook. For any persistent setup, use a domain and **HTTPS** with properly configured inbound networking, ideally through a reverse proxy.

## A. Check the Jenkins environment

### Step 1 — Verify the Jenkins address

From the Jenkins dashboard, identify the actual externally reachable URL under **Manage Jenkins → System → Jenkins URL**. If the server is exposed at port 8080, it may look like:

```text
http://134.199.150.91:8080/
```

The GitHub service must reach the Jenkins webhook endpoint **from the internet**. Being able to open `localhost:8080` on the server is not enough.

### Step 2 — Confirm the container and port on the Ubuntu host

Run on the **DigitalOcean Ubuntu host**, not inside the Jenkins container:

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Ports}}\t{{.Status}}'
```

Confirm that `jenkins` is running and published on the expected port. Check any host firewall, DigitalOcean cloud firewall, and reverse proxy rules. Avoid exposing the Jenkins administrative UI to the entire internet without appropriate access controls.

### Step 3 — Decide which job type is being configured

- **Regular Pipeline:** use the **GitHub Plugin** webhook endpoint `/github-webhook/`.
- **Multibranch Pipeline:** follow the tutor's **Multibranch Scan Webhook Trigger** workflow, or use **GitHub Branch Source**, described later.

Do **not** mix the regular-job `/github-webhook/` instructions with the `/multibranch-webhook-trigger/invoke` endpoint: they are different mechanisms.

## B. GitHub → regular Pipeline

### Step 1 — Install the GitHub Plugin in Jenkins

1. Open **Manage Jenkins → Plugins → Available plugins**.
2. Find **GitHub** (GitHub Plugin).
3. Install or confirm it is already installed.
4. Restart Jenkins if required.

The **Git**, **Git Client**, and **Pipeline** plugins are also needed for normal Pipeline SCM operations. Jenkins may automatically install required dependencies.

### Step 2 — Verify the Pipeline's Git repository

Open **Jenkins Dashboard → my-pipeline → Configure**.

For **Pipeline script from SCM**:

| Field | Value |
|---|---|
| SCM | Git |
| Repository URL | `https://github.com/Somto93/jenkins-basic-demo.git` |
| Credentials | `gitlogindetails` if the private-repository credentials are needed |
| Branch specifier | `*/dev` (or the branch you intend to build) |
| Script Path | `Jenkinsfile` |

Save after checking. If your job is already cloning GitHub successfully, **do not recreate its credentials** merely to configure a webhook.

### Step 3 — Enable the GitHub build trigger

In the same regular Pipeline job:

1. Open **Configure → Build Triggers**.
2. Enable **GitHub hook trigger for GITScm polling**.
3. Save.

Although its name mentions *polling*, the GitHub Plugin receives an event and checks for a matching SCM revision. You do not need to configure a periodic Poll SCM schedule for this option.

### Step 4 — Add the webhook in GitHub

Open the **application** repository:

**https://github.com/Somto93/jenkins-basic-demo**

Then select **Settings → Webhooks → Add webhook**.

| GitHub field | Value |
|---|---|
| Payload URL | `https://YOUR-JENKINS-DOMAIN/github-webhook/` |
| Content type | `application/json` |
| Secret | Set only when the receiving integration is configured to validate the same secret; do not assume that simply filling this field enables verification |
| SSL verification | **Enable** for a valid HTTPS certificate |
| Which events? | **Just the push event** |
| Active | Checked |

For a **temporary network test** on the existing publicly reachable server, the endpoint shape would be:

```text
http://134.199.150.91:8080/github-webhook/
```

**Important:** Plain HTTP does **not** protect webhook contents or credentials in transit. Use the HTTP address only for limited testing in an appropriately protected environment; prefer a publicly accessible HTTPS endpoint for normal use.

### Step 5 — Test the delivery

After creating the webhook:

1. Open **GitHub → Settings → Webhooks → [your webhook] → Recent Deliveries**.
2. Inspect the initial `ping` delivery or use **Redeliver** on a relevant `push` event.
3. Look for an HTTP success response. An HTTP success is **necessary but not sufficient** to prove Jenkins started a build.
4. Make a real commit to the **configured branch** (for example `dev`) and push it.
5. Watch **Jenkins → my-pipeline → Build History** and open the new **Console Output**.
6. Confirm the new commit was checked out and built.

Example commands from your local application working copy:

```bash
git checkout dev
git pull origin dev

# Make a harmless, intentional change to a tracked file.
git add .
git commit -m "test: verify GitHub webhook trigger"
git push origin dev
```

> Run `git add .` only after reviewing `git status` so secrets or unrelated files are not accidentally committed. A change to a README or other already tracked file is sufficient to test a push trigger.

### Expected behaviour

```text
GitHub push to dev
      ↓
POST /github-webhook/
      ↓
Jenkins GitHub Plugin identifies matching SCM repository
      ↓
my-pipeline checks for a new revision
      ↓
New build, if the job is configured correctly and a new relevant change is detected
```

**Branch warning:** A webhook for a push to `feature/payment` will not make a regular Pipeline configured only for `dev` build that other branch. The SCM branch configuration still controls what the job builds.

### Do I need to configure a GitHub API token in Jenkins?

**Not necessarily.** For a manually created GitHub webhook plus an already working Git checkout, the Jenkins **GitHub Plugin webhook trigger** does not require setting up GitHub webhook *auto-management* credentials. The existing `gitlogindetails` credential is for SCM access. A GitHub API token or GitHub App can be used for additional API interactions and automatic webhook management, but this is a separate capability.

## C. GitHub → Multibranch Pipeline

This directly mirrors the **general-purpose Multibranch Scan Webhook Trigger** approach shown by the tutor for GitLab.

### Step 1 — Ensure the Multibranch Pipeline already works manually

In Jenkins, create or open a **Multibranch Pipeline** configured against:

```text
https://github.com/Somto93/jenkins-basic-demo.git
```

Set **Branch Sources → Git**, choose any required SCM credentials, and discover the relevant branches. Each branch you want built should contain a `Jenkinsfile` at the configured Script Path.

Click **Scan Multibranch Pipeline Now** once and confirm the eligible branches appear before adding the webhook.

### Step 2 — Install the plugin

Install **Multibranch Scan Webhook Trigger** from **Manage Jenkins → Plugins**, unless it is already installed.

### Step 3 — Enable the parent job's scan trigger

1. Open the **parent** Multibranch Pipeline → **Configure**.
2. Find **Scan Multibranch Pipeline Triggers**.
3. Enable **Scan by webhook**.
4. Create a **unique, high-entropy secret token** (use a password manager or secret generator).
5. Save.

Do not use a predictable token such as `github`, `webhook`, or `my-token` for an internet-exposed endpoint.

### Step 4 — Register the GitHub webhook

In **GitHub → Somto93/jenkins-basic-demo → Settings → Webhooks → Add webhook**, enter:

```text
https://YOUR-JENKINS-DOMAIN/multibranch-webhook-trigger/invoke?token=YOUR_RANDOM_TOKEN
```

Configure:

- **Content type:** `application/json`
- **Events:** **Just the push event**
- **Active:** checked
- **SSL verification:** enabled when using HTTPS

Be aware that this plugin uses the token in the URL (or a `token` request header) as its trigger authorization mechanism. A GitHub `Secret` field is **not automatically validated by this plugin** unless an additional verifier is used. **Never expose the trigger URL with its token in screenshots, README files, logs, or chats.**

For a local test before registering it in GitHub, you can invoke the endpoint directly from a trusted shell using the `token` header rather than putting the token into the shell command history as part of a URL:

```bash
# Run from a machine that can reach Jenkins.
# Read the token without echoing it to the terminal.
read -r -s -p 'Webhook token: ' WEBHOOK_TOKEN
echo

curl -i -X POST \
  -H "token: ${WEBHOOK_TOKEN}" \
  'https://YOUR-JENKINS-DOMAIN/multibranch-webhook-trigger/invoke'

unset WEBHOOK_TOKEN
```

Note: this is a **manual trigger test**, not a GitHub-signed webhook test.

### Step 5 — Test using a push

1. Edit and commit a file in the application repo's `dev` branch.
2. Push the commit to GitHub.
3. Inspect **GitHub → Webhooks → Recent Deliveries** for the push request.
4. In Jenkins, open the parent Multibranch Pipeline and inspect the **Scan Repository Log / Scan Multibranch Pipeline Log**.
5. Open the branch job (`dev`) and verify that a new build started for the new commit.
6. Repeat with a new feature branch that contains a Jenkinsfile if you want to test **automatic branch discovery**.

**Expected behaviour:** GitHub delivers a push event, Jenkins scans the multibranch project, and the relevant branch jobs are created/updated. New builds follow branch indexing/build strategy rules.

## D. Alternative: GitHub Branch Source

For a GitHub-specific Multibranch Pipeline, the **GitHub Branch Source** plugin is another common option, and often the more natural long-term integration.

High-level setup:

1. Install **GitHub Branch Source**.
2. Create a Multibranch Pipeline or edit its **Branch Sources**.
3. Choose **GitHub** as the source (rather than generic Git).
4. Configure repository owner (`Somto93`), repository (`jenkins-basic-demo`), credential/authentication method, and desired branch/PR discovery behaviours.
5. Configure webhook registration/delivery according to the plugin version and GitHub authentication permissions. Where automatic hook registration is enabled and authorised, Jenkins can manage the GitHub webhook; otherwise register the appropriate `/github-webhook/` endpoint manually as documented for the plugin.
6. Push a test commit and confirm the relevant branch job runs.

**Do not enable multiple competing webhook/scanning setups blindly.** Decide whether this project will use the tutor-style generic **Multibranch Scan Webhook Trigger** or GitHub Branch Source-managed webhook behaviour and test one approach first.

---

# Testing, troubleshooting, and security

## Troubleshooting checklist

| Symptom | Likely explanation | What to check |
|---|---|---|
| GitHub says delivery timed out | GitHub cannot reach Jenkins | Jenkins URL, public ingress, firewall, Docker published port, reverse proxy, TLS |
| GitHub responds `404` | Wrong plugin endpoint or URL path | `/github-webhook/` vs `/multibranch-webhook-trigger/invoke`; Jenkins context path |
| GitHub delivery succeeds but no regular Pipeline build | GitHub trigger disabled or no matching new SCM revision | Job **Build Triggers**, correct repository URL, configured branch, Jenkins logs |
| GitHub delivery succeeds but no multibranch scan | Scan trigger disabled, token mismatch, plugin missing | **Parent** multibranch configuration and scan logs |
| Scan runs but feature branch does not appear | Branch lacks Jenkinsfile or excluded by discovery rules | Branch source filters and Script Path |
| Webhook fires but Maven fails | Build configuration problem, not webhook delivery | Maven/JDK version and console stack trace |
| Docker build fails | Missing Dockerfile or Docker access | Dockerfile in current branch; Jenkins user Docker socket permissions |
| Git checkout fails | Repository access failure | Git credential ID, token expiry, URL/branch spelling |
| Shared Library fails to load `main` | Requested revision not present | Check actual library default branch; it may be `master` |
| Builds appear twice | Multiple webhook paths or triggers enabled | Duplicate GitHub webhooks, GitHub Branch Source, scan trigger, polling |

## Security and operations checklist

- Prefer **HTTPS** with valid certificates for all internet-exposed webhooks.
- Protect Jenkins sign-in and administrative routes; avoid making the full Jenkins UI unnecessarily public.
- Use **least-privilege, expiring credentials** and rotate compromised secrets.
- Keep Jenkins, plugins, and the host updated.
- Do not put secret tokens, passwords, or full token-bearing webhook URLs into Git repositories.
- If using Multibranch Scan Webhook Trigger, generate a **unique unpredictable token** for each project and treat it as a secret.
- Limit who can edit Jenkinsfiles and approve protected deployments: a push-triggered build may run code supplied by developers/contributors.
- Use branch protections, code review, and manual approvals for sensitive environments.
- Consider a GitHub App and GitHub Branch Source for larger or long-lived installations.
- Avoid allowing both the generic scan-webhook trigger and GitHub-specific triggers to cause redundant builds unless intentional.

## Comparison and takeaways

| Concern | GitLab lesson | GitHub lesson |
|---|---|---|
| Regular Pipeline plugin | GitLab Plugin | GitHub Plugin |
| Regular Pipeline receiving endpoint | `/project/JOB_NAME` | `/github-webhook/` |
| Regular Pipeline Git-provider setup | GitLab Jenkins integration | GitHub repository webhook |
| Multibranch approach demonstrated | Multibranch Scan Webhook Trigger | Same plugin, with GitHub webhook |
| General-purpose multibranch endpoint | `/multibranch-webhook-trigger/invoke?token=...` | Same endpoint |
| Provider-specific alternative | GitLab Branch Source | GitHub Branch Source |
| Trigger event | Push | Push |
| Result | Automatically initiates appropriate Jenkins activity | Automatically initiates appropriate Jenkins activity |

### What I learned

1. A manual Jenkins job can be transformed into event-driven CI using Git platform webhooks.
2. **Webhook delivery**, **branch indexing**, and **actual builds** are separate stages to verify.
3. Regular Pipelines and Multibranch Pipelines have different trigger configurations.
4. The same general-purpose scan-webhook plugin can be used with GitLab and GitHub.
5. Provider-specific Branch Source plugins are an additional option for multibranch CI.
6. A well-configured webhook does not solve a failing Maven, JDK, Docker, or Shared Library build—the console log must still be examined.

---

## References

Official documentation consulted for the additional GitHub lesson and technical qualifications:

- [Jenkins GitHub Plugin](https://plugins.jenkins.io/github/)
- [Jenkins Multibranch Scan Webhook Trigger Plugin](https://plugins.jenkins.io/multibranch-scan-webhook-trigger/)
- [Jenkins Multibranch Pipelines](https://www.jenkins.io/doc/book/pipeline/multibranch/)
- [Jenkins GitLab Plugin](https://plugins.jenkins.io/gitlab-plugin/)
- [Jenkins GitLab Branch Source Plugin](https://plugins.jenkins.io/gitlab-branch-source/)
- [GitHub documentation — Webhooks](https://docs.github.com/en/webhooks)
- [GitHub Branch Source Plugin](https://plugins.jenkins.io/github-branch-source/)

**Documentation scope:** GitLab steps reflect the tutor's provided lecture transcript; GitHub steps are independently adapted to the user's GitHub-hosted Maven/Jenkins practice environment. No live Jenkins job or webhook was changed by creating this README.
