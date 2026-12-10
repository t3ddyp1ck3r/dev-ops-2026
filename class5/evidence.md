# Class 5 – Container security and CI checks

## Step 1 – What's unsafe in insecure-compose.yaml

I only read this file, I didn't run it.

1. `user: "0"` – the web app runs as root. If someone breaks into the app they're already root inside the container.
2. `privileged: true` – this gives the container almost full access to the host machine. A web app doesn't need that, and if it gets hacked the whole host is at risk.
3. `DB_PASSWORD: committed-classroom-example` – the password is written straight in the file, so it ends up in Git. Even if I delete it later it stays in the commit history.
4. `MYSQL_ROOT_PASSWORD: committed-classroom-example` – same problem but for the root account of the database. It's also the same password as the app one, so one leak gives away both.
5. `3306:3306` on the db – MySQL is open on every network interface of my machine. Anyone on the same Wi-Fi could try to connect to it. Only the web container needs to talk to the database.
6. `8000:8000` on the web – the app listens on all interfaces instead of just localhost, so other people on the network can reach it.
7. Nothing limits the containers – no read-only filesystem, no dropped capabilities, no memory or CPU limit. If something goes wrong, nothing stops the damage from spreading.
8. No volume and no app user for MySQL – the data is lost when the container is recreated, and since there's no `MYSQL_USER` the app would have to use root.

## Step 2 – Safer settings and trade-offs

Before (insecure-compose.yaml) → After (compose.yaml):

1. `user: "0"` → removed, the image runs as user 10001 from the Dockerfile
2. `privileged: true` → removed, replaced by `cap_drop: [ALL]` and `security_opt: [no-new-privileges:true]`
3. `DB_PASSWORD: committed-classroom-example` → `DB_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}`
4. `MYSQL_ROOT_PASSWORD: committed-classroom-example` → `MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD in .env}`, plus a separate `MYSQL_USER: flask` for the app
5. db `ports: ["3306:3306"]` → removed, no port published
6. web `ports: ["8000:8000"]` → `"127.0.0.1:${APP_PORT:-8000}:8000"`
7. nothing → `read_only: true`, `tmpfs: [/tmp]`, `mem_limit: 256m`, `cpus: 1.0`
8. no volume, no healthcheck → `dbdata` volume and a healthcheck, web waits for db to be healthy

What each change costs:

1. Not running as root – the app can't write to folders owned by root, but it doesn't need to.
2. No privileged mode and no capabilities – if the app ever needed something special (like using port 80), I'd have to add back that one capability on purpose.
3. Passwords from `.env` – everyone has to create their own `.env` before running it, and Compose won't start without it. `.env` is in `.gitignore` so it never gets committed.
4. Separate app user and root password – two passwords to manage instead of one.
5. No 3306 on the host – I can't open the database from MySQL Workbench anymore, I have to use `docker compose exec db mysql` instead.
6. Web only on 127.0.0.1 – a classmate can't test the app from their laptop over the network.
7. Read-only filesystem and limits – if the app needs to write somewhere new I have to add a tmpfs or volume for it, and if traffic grows the memory limit might be too low.

Proof it still works with all these controls on:

[Healthy app with hardened settings](screenshots/step2-healthy-hardened.png)

1. `docker compose ps` – db is healthy, web is up, and only `127.0.0.1:8000` is published. No 3306 on the host.
2. `/db-time` returns the database time and `/health` returns ok.
3. `docker compose exec web id` gives `uid=10001(appuser)`, so the app is not root.
4. `docker compose exec web touch /app/test.txt` fails with "Read-only file system". This error is what I wanted, it shows the read-only setting is really active.

Problem I had: web didn't start at first because port 8000 was already taken. `docker ps` showed my old Class 3 container `grant_class3` was still running on 8000. I stopped it and `docker compose up -d` worked.

## Step 3 – Scan findings

In a real company the developer isn't the one who decides what to do with scan results. The security team usually triages the findings, and the team that owns the affected part (the platform, the build pipeline, the product) is responsible for fixing it or accepting the risk. So I gave each finding to the team that would own it.

1. SYNTHETIC-1 – HTTP parser – critical
   - Decision: fix now, block the release until it's patched.
   - Reason: it's reachable through public requests and a patched version already exists, so there's no reason to wait.
   - Owner: the platform/ops team, since they maintain the runtime and base image. They update the package, rebuild and redeploy. The security team checks that the new scan is clean before the release goes out.

2. SYNTHETIC-2 – build-only compiler – high
   - Decision: not a runtime risk for our image, keep watching it.
   - Reason: the scanner found it in the build stage. I checked inside the running web container and there's no compiler (screenshot below). If it ever shows up in the runtime image, the fix would be a multi-stage Dockerfile so the compiler stays in the build stage only.
   - Owner: the DevOps/CI team, since they own the build pipeline and how the image is built.

   ![No compiler in the runtime image](screenshots/step3-no-compiler.png)

3. SYNTHETIC-3 – optional library – medium
   - Decision: accept the risk for now, with a review date.
   - Reason: there's no patch yet and nobody knows if our code can reach it. The first thing is to check if the app actually uses it. If it doesn't, it gets removed. If it does, it stays and gets checked again when a patch comes out.
   - Owner: the security team investigates if it's reachable, and the product owner decides whether to accept the risk until then. Review in 2 weeks.
## Step 4 – Red → green CI

Skipped for now, the prof told us not to do the GitHub Actions part yet.