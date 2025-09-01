# n8n Upgrade & Backup Guide (Portainer + VPS/CLI)

> **Audience:** Ops/DevOps  
> **Scope:** n8n running on Docker (Swarm Stack in Portainer **or** standalone Docker), PostgreSQL **or** SQLite.  
> **Goal:** Upgrade safely to a pinned version (e.g. `n8nio/n8n:1.108.2`) without losing workflows/credentials, with a clean rollback path.

---

## Table of Contents

- [1. Pre‑flight Checklist](#1-preflight-checklist)
- [2. Backups – n8n (workflows & credentials)](#2-backups--n8n-workflows--credentials)
- [3. Backups – Database (PostgreSQL or SQLite)](#3-backups--database-postgresql-or-sqlite)
- [4. Upgrade with Portainer (Swarm Stack)](#4-upgrade-with-portainer-swarm-stack)
- [5. Upgrade via VPS/CLI](#5-upgrade-via-vpscli)
- [6. Post‑upgrade Verification](#6-postupgrade-verification)
- [7. Rollback (Go Back)](#7-rollback-go-back)
- [8. Troubleshooting](#8-troubleshooting)
- [9. Appendix](#9-appendix)
  - [A. Example Swarm YAML (editor/webhook/worker)](#a-example-swarm-yaml-editorwebhookworker)
  - [B. Example Standalone docker-compose](#b-example-standalone-docker-compose)
  - [C. Useful Docker Commands](#c-useful-docker-commands)
  - [D. Webhook Quick Test](#d-webhook-quick-test)

---

## 1. Pre‑flight Checklist

- ✅ **Encryption key present everywhere**
  - Ensure `N8N_ENCRYPTION_KEY` exists **and is identical** in all n8n services (editor, webhook, worker).  
  - Check inside a running n8n container:
    ```sh
    printenv | grep N8N_ENCRYPTION_KEY || echo "MISSING N8N_ENCRYPTION_KEY"
    ```

- ✅ **Know your database**
  - **PostgreSQL** (recommended): you must be able to `pg_dump` and `pg_restore`.
  - **SQLite**: verify `/home/node/.n8n` is a **persisted volume**.

- ✅ **Pin the target version**
  - Avoid `latest`. Choose a fixed image tag, e.g. **`n8nio/n8n:1.108.2`**.

- ✅ **Access confirmed**
  - Portainer access and/or SSH to the VPS.
  - Service/container names for n8n (e.g. `n8n_n8n_editor`, `n8n_n8n_webhook`, `n8n_n8n_worker`).

> **Tip:** If you use Traefik, confirm editor and webhook host rules and TLS cert resolver work before touching anything.

---

## 2. Backups – n8n (workflows & credentials)

We export **all** workflows and credentials from the **editor** container.

1) **Open a shell on the editor container**  
   **Portainer** → *Containers* → select the **running** editor → **Console** → Shell **`/bin/sh`** → **Connect**  
   or via **SSH**:
   ```sh
   docker ps --filter name=editor --format '{{.Names}}'
   docker exec -it <EDITOR_CONTAINER> sh
   ```

2) **Export**
   ```sh
   mkdir -p /home/node/.n8n/_backup

   # All workflows
   n8n export:workflow --all --output=/home/node/.n8n/_backup/workflows.json

   # All credentials (stay encrypted with your N8N_ENCRYPTION_KEY)
   n8n export:credentials --all --output=/home/node/.n8n/_backup/credentials.json
   ```

3) **Copy backups to the VPS (optional but recommended)**
   ```sh
   docker cp <EDITOR_CONTAINER>:/home/node/.n8n/_backup ./n8n_backup_$(date +%F)
   tar -czf n8n_backup_$(date +%F).tar.gz n8n_backup_$(date +%F)
   ```

> **Restore later (if needed):**
> ```sh
> n8n import:workflow --input=/home/node/.n8n/_backup/workflows.json --separate
> n8n import:credentials --input=/home/node/.n8n/_backup/credentials.json
> ```

---

## 3. Backups – Database (PostgreSQL or SQLite)

### PostgreSQL

1) Identify the Postgres container:
```sh
docker ps --filter name=postgres --format '{{.Names}}'
```

2) Create a compressed dump:
```sh
PG_CONT=<POSTGRES_CONTAINER>
PG_DB=<DB_NAME>
PG_USER=<DB_USER>

docker exec -t $PG_CONT pg_dump -U $PG_USER -d $PG_DB -Fc -f /tmp/n8n_$(date +%F).dump
docker cp $PG_CONT:/tmp/n8n_$(date +%F).dump ./n8n_pg_$(date +%F).dump
```

**Restore (if needed):**
```sh
docker exec -it $PG_CONT bash -lc "dropdb -U $PG_USER $PG_DB && createdb -U $PG_USER $PG_DB"
docker cp ./n8n_pg_YYYY-MM-DD.dump $PG_CONT:/tmp/restore.dump
docker exec -t $PG_CONT pg_restore -U $PG_USER -d $PG_DB /tmp/restore.dump
```

### SQLite

Copy the whole data directory (volume):
```sh
docker cp <EDITOR_CONTAINER>:/home/node/.n8n ./n8n_sqlite_backup_$(date +%F)
tar -czf n8n_sqlite_backup_$(date +%F).tar.gz n8n_sqlite_backup_$(date +%F)
```

---

## 4. Upgrade with Portainer (Swarm Stack)

**Objective:** Update images to `n8nio/n8n:1.108.2`, run DB migrations **only** from **editor**, keep a safe path to rollback.

### Flow Overview

1) **Pause worker** → scale replicas to `0`  
2) **Edit Stack** → set image tag `1.108.2` on **all** n8n services  
3) Ensure `N8N_RUN_MIGRATIONS` flags:
   - `editor` → `true`
   - `webhook` → `false`
   - `worker` → `false`
4) Add recommended `deploy.update_config`:
   - `editor` & `webhook` → `order: stop-first`
   - `worker` → `order: start-first`
5) **Update the stack**
6) Watch **editor logs**, then test UI/credentials/workflows
7) Scale **worker** back up

### Step-by-step

**4.1 Pause worker**
- Portainer → *Services* → `n8n_n8n_worker` → **Scale** = `0`

**4.2 Edit the Stack**
- Portainer → *Stacks* → your n8n stack → **Editor**
- Change every `image:` to:
  ```yaml
  image: n8nio/n8n:1.108.2
  ```
- Ensure flags:
  ```yaml
  # editor
  environment:
    - N8N_RUN_MIGRATIONS=true
  deploy:
    update_config:
      order: stop-first
      parallelism: 1

  # webhook
  environment:
    - N8N_RUN_MIGRATIONS=false
  deploy:
    update_config:
      order: stop-first
      parallelism: 1

  # worker
  environment:
    - N8N_RUN_MIGRATIONS=false
  deploy:
    update_config:
      order: start-first
      parallelism: 1
  ```
- **Update the stack**

**4.3 Observe editor logs**
- Portainer → *Services* → `n8n_n8n_editor` → **Logs**
- Wait for **ready** and **no migration errors**

**4.4 Verify UI/credentials/workflow**
- Open the editor URL (e.g., `https://<editor.domain>`)
- Open a credential (should not ask to re-encrypt)
- Run a simple workflow

**4.5 Bring worker back**
- Portainer → *Services* → `n8n_n8n_worker` → **Scale** = `1` (or more)
- Confirm jobs are being processed

---

## 5. Upgrade via VPS/CLI

### Swarm (Stack managed via CLI)

```sh
# Pause worker
docker service scale n8n_n8n_worker=0

# Edit stack YAML to image: n8nio/n8n:1.108.2 and N8N_RUN_MIGRATIONS flags as above

# Redeploy stack
docker stack deploy -c /path/to/stack.yml n8n

# Watch logs
docker service logs -f n8n_n8n_editor

# Bring worker up
docker service scale n8n_n8n_worker=1
```

### Standalone Docker (no Swarm)

- Edit your `docker-compose.yml` to pin `image: n8nio/n8n:1.108.2`.
- Ensure you only run **one** container that performs migrations.
- Then:
  ```sh
  docker compose pull
  docker compose up -d
  docker compose logs -f n8n
  ```

---

## 6. Post‑upgrade Verification

- ✅ Editor UI is reachable via HTTPS
- ✅ Credentials open normally (no re-encryption prompts)
- ✅ Webhooks respond at the correct domain/path and method
- ✅ Jobs execute (worker processing OK)
- ✅ Metrics (if enabled) can be scraped

---

## 7. Rollback (Go Back)

1) Change `image:` back to the previous known-good tag on **all** n8n services.  
2) Re-deploy the stack (Portainer Update or `docker stack deploy`).  
3) If the app became inconsistent, restore:
   ```sh
   # inside editor
   n8n import:workflow --input=/home/node/.n8n/_backup/workflows.json --separate
   n8n import:credentials --input=/home/node/.n8n/_backup/credentials.json

   # PostgreSQL (if needed)
   # pg_restore commands from section 3
   ```

---

## 8. Troubleshooting

- **Migration error like** `relation "pk_workflow_entity_id" already exists`
  - Cause: multiple services attempted migrations.
  - Fix: `N8N_RUN_MIGRATIONS=true` **only** in **editor**; set `false` in webhook & worker. Ensure single editor replica.

- **`Received request for unknown webhook: "<path>"`**
  - Workflow with webhook is not **active** or method/path/domain mismatch.
  - Check: workflow toggle (ON), node method (GET/POST), path (no extra slashes), public URL uses `/webhook/<path>` (not `/webhook-test/...` in prod).

- **Community package duplicated**
  - Log suggests deleting duplicate:
    ```sh
    rm -rf /home/node/.n8n/nodes/node_modules/<duplicated-package-name>
    ```
  - Restart the **editor** service afterwards.

- **Can’t open console in Portainer**
  - Use the **running** container (green) and **`/bin/sh`** shell.
  - Or SSH and `docker exec -it <container> sh`.

- **Traefik gotchas**
  - `passHostHeader=true`
  - Correct router rules and TLS certresolver for editor vs webhook domains.

- **Secrets in YAML**
  - Move DB/SMTP passwords to Portainer environment variables or Docker secrets.
  - Do **not** commit real secrets to git.

---

## 9. Appendix

### A. Example Swarm YAML (editor/webhook/worker)

```yaml
services:
  n8n_editor:
    image: n8nio/n8n:1.108.2
    command: start
    environment:
      - N8N_RUN_MIGRATIONS=true
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=${DB_HOST}
      - DB_POSTGRESDB_DATABASE=${DB_NAME}
      - DB_POSTGRESDB_USER=${DB_USER}
      - DB_POSTGRESDB_PASSWORD=${DB_PASS}
      - EXECUTIONS_MODE=queue
      - QUEUE_BULL_REDIS_HOST=${REDIS_HOST}
      - N8N_HOST=${EDITOR_HOST}
      - N8N_PROTOCOL=https
      - N8N_EDITOR_BASE_URL=https://${EDITOR_HOST}
      - WEBHOOK_URL=https://${WEBHOOK_HOST}/
    deploy:
      update_config:
        order: stop-first
        parallelism: 1

  n8n_webhook:
    image: n8nio/n8n:1.108.2
    command: webhook
    environment:
      - N8N_RUN_MIGRATIONS=false
      # (same DB + key vars as editor)
    deploy:
      update_config:
        order: stop-first
        parallelism: 1

  n8n_worker:
    image: n8nio/n8n:1.108.2
    command: worker --concurrency=10
    environment:
      - N8N_RUN_MIGRATIONS=false
      # (same DB + key vars as editor)
    deploy:
      replicas: 1
      update_config:
        order: start-first
        parallelism: 1
```

> Add Traefik labels as needed; do not publish ports directly if you proxy via Traefik.

### B. Example Standalone docker-compose

```yaml
version: "3.9"
services:
  n8n:
    image: n8nio/n8n:1.108.2
    environment:
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=${DB_HOST}
      - DB_POSTGRESDB_DATABASE=${DB_NAME}
      - DB_POSTGRESDB_USER=${DB_USER}
      - DB_POSTGRESDB_PASSWORD=${DB_PASS}
      - N8N_HOST=${EDITOR_HOST}
      - N8N_PROTOCOL=https
      - N8N_EDITOR_BASE_URL=https://${EDITOR_HOST}
      - WEBHOOK_URL=https://${WEBHOOK_HOST}/
    volumes:
      - n8n_data:/home/node/.n8n
    restart: unless-stopped

volumes:
  n8n_data: {}
```

### C. Useful Docker Commands

```sh
# List services (Swarm) and check replicas
docker service ls
docker service ps n8n_n8n_editor

# Logs
docker service logs -f n8n_n8n_editor
docker logs -f <container>

# Scale worker
docker service scale n8n_n8n_worker=0
docker service scale n8n_n8n_worker=1

# Exec shell
docker exec -it <container> sh
```

### D. Webhook Quick Test

```sh
# Adjust method/path/domain as per your workflow
curl -i -X POST https://<WEBHOOK_HOST>/webhook/<your-path>
```

---

**Change History**  
- 2025‑09‑01: Initial guide (pin `n8nio/n8n:1.108.2`), queue mode (editor/webhook/worker), Portainer + CLI.
