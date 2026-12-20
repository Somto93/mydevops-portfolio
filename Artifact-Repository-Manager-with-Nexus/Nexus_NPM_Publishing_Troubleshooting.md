# Exercise 4 — Troubleshooting npm Publishing to Nexus

> **Project:** `cloud-basics-exercises/app` (Node.js)  
> **Repository:** `npm-repo` (npm hosted)  
> **Environment:** Local WSL Ubuntu client; Nexus Repository Manager 3.99.2-01 Community on a DigitalOcean Ubuntu VM  
> **Outcome:** npm authentication eventually worked after enabling the Nexus npm Bearer Token Realm and refreshing credentials, as reported by the learner. **A successful `npm publish` output has not yet been supplied**, so package publication is not independently confirmed.

## Goal

Publish `bootcamp-node-project` (version `1.0.0`) from the local Node.js project to a Nexus hosted npm repository using a restricted publishing account. Keep authentication secure and confirm the package appears in Nexus.

## What went wrong, and how we diagnosed it

| Stage | Evidence / error | Cause or finding | Action taken or recommended |
|---|---|---|---|
| First login | `ENYI: Web login not supported` | The npm client tried a web-based login flow not supported by this Nexus registry. | Use `npm login --auth-type=legacy --registry=...`. |
| First publish | `E401: Unable to authenticate, need: BASIC realm=...` | Authentication failed; the original command also incorrectly appended the tarball filename to `--registry`. | Use only the repository root for `--registry`; supply the package path as a separate argument if publishing a tarball. |
| Subsequent publish | `E429: 429 Too Many Requests` | Nexus logs confirmed authentication rate limiting: `AuthRateLimiterServiceImpl`, `attempt=4`, `retryAfter=30s`. | Stop repeated attempts; investigate auth and tokens before retrying. |
| Registry troubleshooting | `npm whoami` returned `ENEEDAUTH` or `E401` | Authentication entries were scoped to different URLs (`134.199.150.91` vs `localhost`); saved credentials alone did not prove they were accepted. | Use a consistent registry URL, check `~/.npmrc` *without sharing token values*, and reauthenticate. |
| Network check | `curl -I http://134.199.150.91:8081/` returned `HTTP/1.1 200 OK` | Nexus itself was reachable; this did not prove npm registry authentication worked. | Investigate the npm endpoint and security realms. |
| Nexus log check | `RealmConfigurationData{realmNames=[NexusAuthenticatingRealm, NpmToken, NexusAuthorizingRealm]}` | `NpmToken` was enabled in the active realms; this was the key configuration change. | Refresh the saved npm token with a new login. |
| Final confirmation | Learner reported: “It has worked.” | Authentication was reported to work following the realm update. | Verify package upload separately before claiming a successful publish. |

## Reproducible troubleshooting procedure

### Step 1 — Confirm Nexus is reachable

From local WSL:

```bash
curl -I --max-time 10 http://134.199.150.91:8081/
```

The response during troubleshooting was `HTTP/1.1 200 OK`, identifying Nexus Community 3.99.2-01. This checks connectivity only.

### Step 2 — Check the npm registry URL

Correct registry root:

```text
http://134.199.150.91:8081/repository/npm-repo/
```

Incorrect registry argument (do not append the tarball):

```text
http://134.199.150.91:8081/repository/npm-repo/bootcamp-node-project-1.0.0.tgz
```

Also ensure commands contain a **plain URL**, not Markdown link syntax such as `[http://...](http://...)`.

### Step 3 — Use legacy login for npm + Nexus

The initial error was `Web login not supported`. The appropriate npm syntax is:

```bash
npm login --auth-type=legacy --registry=http://localhost:8081/repository/npm-repo/
```

This example assumes an SSH tunnel is active (next step). Use a dedicated Nexus publishing user rather than the administrator account.

### Step 4 — Connect over an SSH tunnel

Nexus was running remotely, **not installed on the local WSL machine**. The server reported `LISTEN ... *:8081` from its Java process, meaning Nexus listened on port 8081 on all interfaces.

From a local WSL terminal, using an SSH-enabled account on the droplet:

```bash
ssh -o ExitOnForwardFailure=yes -N -L 8081:127.0.0.1:8081 SSH_USER@134.199.150.91
```

Keep that terminal open. In a second local terminal:

```bash
curl -I http://localhost:8081/
```

The `localhost` URL forwards to Nexus on the droplet; no local Nexus installation or cloud firewall opening for loopback is required. Do **not** assume the Linux service account named `nexus` can log in via SSH.

### Step 5 — Inspect local npm credential configuration safely

```bash
npm config get userconfig
npm config get registry
grep -E '(_authToken|_auth|username)' ~/.npmrc 2>/dev/null | cut -d= -f1
```

The client had a token key associated first with the public-IP URL and later with the `localhost` URL. npm scopes credentials by registry host/port/path.

**Never paste `~/.npmrc` token values or passwords into screenshots, README files, commits or chat.** If a token is invalid, back up `~/.npmrc` with restrictive permissions, remove only the affected auth entry, then log in once more.

### Step 6 — Check Nexus authentication logs and Realms

On the Nexus server:

```bash
sudo grep -Ei 'AuthRateLimiter|429|authentication|throttl' \
  /opt/sonatype-work/nexus3/log/nexus.log | tail -n 30
```

The observed log showed `attempt=4, retryAfter=30s` from the authentication rate limiter. Do not continuously retry during this condition.

In the Nexus UI go to **Settings → Security → Realms**, and ensure **npm Bearer Token Realm** is active. The decisive later log was:

```text
RealmConfigurationData{realmNames=[NexusAuthenticatingRealm, NpmToken, NexusAuthorizingRealm]}
```

`NpmToken` shows that the npm token realm was enabled.

### Step 7 — Reauthenticate with a consistent secure registry URL

While the SSH tunnel is active, use the same `localhost` URL for login, verification and publishing:

```bash
npm login --auth-type=legacy --registry=http://localhost:8081/repository/npm-repo/
npm whoami --registry=http://localhost:8081/repository/npm-repo/
```

The user later confirmed the authentication problem was resolved. A token entry in `~/.npmrc` alone is **not** proof of successful authentication.

### Step 8 — Inspect package contents before publishing

The npm tarball preview contained an **older `.tgz` file nested inside the new package** and `server.test.js`:

```text
bootcamp-node-project-1.0.0.tgz
images/profile-andrea.jpg
images/profile-ari.jpeg
index.html
package.json
server.js
server.test.js
```

To exclude the old tarball from future `npm pack` runs, add to the app's `.npmignore`:

```gitignore
*.tgz
```

Tests may be excluded from published packages if not required at runtime, but should normally remain tracked in Git.

```bash
npm pack --dry-run
```

### Step 9 — Publish and verify (not yet independently confirmed)

With the SSH tunnel active and Nexus authentication working:

```bash
cd /mnt/c/Users/somto/cloud-basics-exercises/app
npm publish --registry=http://localhost:8081/repository/npm-repo/
```

Check the output for a successful publish, then inspect **Nexus → Browse → npm-repo** for `bootcamp-node-project` and its version. If version `1.0.0` has already been published and the repository disallows redeployment, create a new valid version before trying again.

## Security and operational lessons

- Avoid using the Nexus `admin` account for daily publishing; create a role with the permissions needed only for the hosted npm repository.
- Avoid transmitting passwords or bearer tokens over an **unencrypted public HTTP** connection. Use HTTPS or a local SSH tunnel.
- `HTTP 200` from the Nexus homepage demonstrates network connectivity, not authorization to publish.
- `E401` indicates failed authentication; `E429` may indicate rate limiting. The logs distinguished them here.
- Keep `node_modules/`, `.idea/`, and any secret-bearing `.npmrc` out of the published package. Commit a valid `package-lock.json` to Git for reproducible application installs when applicable.
- Treat cleanup/compaction and repository limits as separate operational concerns, not fixes for invalid authentication tokens.

## Evidence status

- [x] Nexus reachable over HTTP (homepage returned 200).
- [x] Nexus listening on port 8081 on the server.
- [x] Authentication rate limiting confirmed in Nexus logs.
- [x] npm Bearer Token Realm enabled in Nexus logs.
- [x] Learner reports npm login/authentication now works.
- [ ] Successful `npm publish` response recorded.
- [ ] Published package version verified in **Browse → npm-repo**.
