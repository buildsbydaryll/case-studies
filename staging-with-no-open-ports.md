# A staging deploy with no new inbound ports or server keys in CI

**Context:** the staging environment for a small web agency's public website and its Django API. I designed and built this setup. Client names, hosts and accounts are left out, and the snippets are rewritten for this page.

## The problem

The team needed every merge to its development branch to reach staging within minutes, so the public pages and the contact form could be checked before launch. The agency's own server wasn't bought yet, so the API had to run for a while on a server the team already used for other projects. That set the constraints:

- **Open no new port,** and leave the other projects' reverse proxy, ports and containers alone.
- **Keep server login credentials out of CI.** A leaked staging workflow credential should give no direct server login.
- **Keep staging apart from production:** its own keys.
- **Make the later move easy:** when the dedicated server exists, the same setup should move over unchanged.

## What I chose

**Two halves, deployed two ways.**

- **The public site** is built by GitHub Actions. The workflow deploys the static output and Pages Functions to Cloudflare Pages. Every action is pinned to a full commit SHA, and the deploy tool is pinned to an exact version.
- **The API and its PostgreSQL database** run in Docker Compose on the server, and the server pulls its own deploys.

**A tunnel for inbound API traffic.** A Cloudflare Tunnel connector runs as one of the Compose services. It makes an outbound connection to Cloudflare and reaches the API by its service name. The Compose file publishes no host ports.

**An account of its own, with rootless Docker.** I used a dedicated account and had the setup script check that its Docker daemon runs rootless.

**The server pulls its own deploys.** The systemd timer is configured to trigger 2 minutes after boot and 3 minutes after the deploy service becomes inactive. The service sets a 20-minute startup timeout for its one-shot deploy. Each run checks the latest commit on the branch. Several quick merges can go out in one deploy. The service points Docker at the dedicated account's rootless daemon. This pseudocode shows the automatic path.

```text
Try to acquire the deploy lock at lock_path. Skip this run if it is busy.
In the checkout, fetch the deployment branch and resolve its tip.
Skip this run if the commit recorded at marker_path matches the tip.

Check out the fetched commit.
Using the staging Compose config, secrets file, and rootless Docker daemon:
    Build the image.
    Run the migration.
    Start the database, API, and tunnel. Wait for Compose's checks.
Prune dangling images on the same Docker daemon.
Once those steps succeed, write the commit to marker_path.
```

Compose starts the database if needed and waits for it to be healthy before running the migration in the same image the API uses. The `up` command runs only after migration succeeds. `--no-deps` keeps it from running the migration again. `--wait` checks database and API health and that the tunnel container is running. Verifying the route through Cloudflare takes a separate external check.

If a new revision fails to deploy before the marker write, the timer retries it while it remains the branch tip.

The server fetches the deployment branch. The staging workflow uses a read-only GitHub token and a token for the site upload. Anyone who can land code on the deployment branch can change what the server runs, so write access to that branch matters.

**Secrets stay out of Git.** The workflow reads the upload token from the GitHub staging environment. The setup script asks for staging credentials and writes them to a file outside the checkout. It uses `umask 077` before creating the file and sets its mode to `600`.

## How I checked it

- The deploy script has its own test, which runs it with stand-in `git` and `docker` commands. It checks that a new commit is recorded, the migration command runs once, and an unchanged commit runs no Docker command. It also verifies that a failed build of a new commit preserves the previous marker so the next run retries.
- The database and the API each have a health check (the database answers `pg_isready`, and the API answers its health endpoint), and the deploy waits for them.

## Trade-offs I accepted

- **The API deploy waits for the next poll.** A merge that arrives after a run has selected its commit waits for a later run, then for the build and startup checks.
- **Migrations run before the new API starts,** so each one has to work with the API version that is still running.
- **If a forced rerun fails and leaves the matching marker intact, the timer skips that commit.** While the commit remains the branch tip, redeploying it takes another manual run with `--force`.
- **A temporary home.** Staging runs on a server shared with other projects until the dedicated one exists. The Compose file and deploy script are meant to move over unchanged. The new server needs the deploy account, staging credentials and a running tunnel connector.
