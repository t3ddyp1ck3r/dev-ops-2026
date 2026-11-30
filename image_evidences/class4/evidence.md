# Class 4 evidence – Compose networking and DB failure

**Student:** Grant Ivan Andalajao
**Date:** 30/11/2026

Note: I skipped steps 5 and 6 (dump and restore)

---

## Step 1 – Healthy DB route

I started everything with `docker compose up -d --build`. The web container waits for the db to pass its healthcheck before it starts, which took around 36 seconds.

![Compose up](step1-compose-up.png)
![Compose ps](step1-compose-ps-healthy.png)

Then I checked both endpoints in the browser. `/db-time` gives back the database time and `/health` says ok.

![db-time healthy](step1-db-time-healthy.png)
![health ok](step1-health-ok.png)

---

## Step 2 – DB_HOST=localhost

My prediction before running it: inside the web container, `localhost` points to the web container itself and not to the db container. There's no MySQL running in there, so I expected `/db-time` to fail but `/health` to still work.

I set `DB_HOST=localhost` in PowerShell and recreated only the web container with `--no-deps` so the db wasn't touched. I used `printenv` to make sure the value really changed.

![DB_HOST set to localhost](step2-db-host-localhost.png)

Results:
- `/db-time` → `{"error":"database unavailable"}` (503)
- `/health` → `{"status":"ok"}` (200)

![db-time 503](step2-db-time-503.png)
![health still ok](step2-health-ok.png)

So my prediction was right. The app was looking for MySQL on port 3306 inside its own container, where nothing is listening. In Compose the database can only be reached by its service name `db`. `/health` still returned 200 because it never talks to the database. It's the same thing we saw in Class 1: a green health check doesn't mean the database is working.

---

## Step 3 – Repair

I removed the variable with `Remove-Item Env:DB_HOST` and recreated web again. Compose then uses the default from the compose file (`${DB_HOST:-db}`), and `printenv` shows `db` again.

![DB_HOST restored](step3-db-host-restored.png)

After that, `/db-time` was working again:

![db-time restored](step3-db-time-restored.png)
![health ok](step3-health-ok.png)

---

## Step 4 – Data survives a db recreate

I created a `notes` table and added one row. Then I recreated only the db container with `docker compose up -d --force-recreate --no-deps db`.

To prove it was really a new container, I compared the container IDs:
- before: `d382ec2038…`
- after: `9794a0d27b…`

The row was still there after the recreate:

![Row retained](step4-row-retained-after-recreate.png)

I also refreshed the browser to check that the app could still reach the new db container:

![db-time after recreate](step4-db-time-after-recreate.png)
![health after recreate](step4-health-after-recreate.png)

The data survives because MySQL saves everything in the named volume `epita-flask_dbdata` (mounted at `/var/lib/mysql`). The container gets replaced but the volume stays. The only way to lose the data would be `docker compose down -v`, because the `-v` also deletes the volume.

---

## Problem I ran into – ERROR 1045

When I first tried to add the row I got "Access denied", even though I typed the password from my `.env` file.

![Error 1045](stuck-error-1045.png)

- **What I ran:** `docker compose exec db mysql -uflask -p flask ...`
- **Expected:** to log in normally
- **What happened:** `ERROR 1045 (28000): Access denied for user 'flask'@'localhost'`
- **How I checked:** I ran `docker compose exec db printenv MYSQL_PASSWORD` and the value was different from the one in `.env`
- **Cause:** I had an old `DB_PASSWORD` variable saved in my Windows user environment from another project. Compose takes shell variables over the `.env` file, so it used that one instead.
- **Fix:** I removed the variable from the terminal session and from my Windows user settings. Then I ran `docker compose down -v` and `docker compose up -d` so MySQL would start fresh with the right password. MySQL only sets the user password the first time the volume is created, so just restarting wasn't enough.

This happened before I added any data, so resetting the volume didn't lose anything. I didn't include the screenshots that showed the old password.
