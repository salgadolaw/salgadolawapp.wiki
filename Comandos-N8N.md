# Actualizar n8n en Docker Swarm (Portainer) – comandos usados

> Asume servicios: `n8n_n8n_editor`, `n8n_n8n_webhook`, `n8n_n8n_worker`
> y Postgres: `postgres_postgres.1.<id>`

---

## 1) Ver contenedores y volúmenes
```bash
docker ps
docker volume ls

---
## 2) Ver bases de datos en Postgres (para identificar la de n8n)
```bash
docker exec -it postgres_postgres.1.riberkgxr9e8275m4dh95cvyo \
psql -U postgres -c "\l"
