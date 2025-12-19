# Actualizar n8n en Docker Swarm (Portainer) – comandos usados

> Asume servicios: `n8n_n8n_editor`, `n8n_n8n_webhook`, `n8n_n8n_worker`
> y Postgres: `postgres_postgres.1.<id>`

---

## 1) Ver contenedores y volúmenes
```bash
docker ps
docker volume ls
## 2) Ver bases de datos en Postgres (para identificar la de n8n)
```bash
docker exec -it postgres_postgres.1.riberkgxr9e8275m4dh95cvyo \
psql -U postgres -c "\l"
## 3) Backup de la BD de n8n (dump comprimido)
Reemplaza n8n_queue por tu DB real si cambia
docker exec postgres_postgres.1.riberkgxr9e8275m4dh95cvyo \
pg_dump -U postgres n8n_queue | gzip > n8n_queue_db_$(date +%F).sql.gz
- Verificar archivo:
ls -lh n8n_queue_db_*.sql.gz
## 4) Backup del volumen de Postgres (copia completa del volumen)
docker run --rm \
  -v postgres_data:/volume \
  -v $(pwd):/backup \
  alpine \
  tar czf /backup/postgres_data_$(date +%F).tar.gz -C /volume .
- Verificar Archivos:
ls -lh postgres_data_*.tar.gz
## 5) Confirmar que existe N8N_ENCRYPTION_KEY (sin mostrarla)
docker exec -it n8n_n8n_editor.1.zph8wag7d4pzwini7hc5pj738 \
printenv | grep -E "N8N_ENCRYPTION_KEY|DB_TYPE|DB_POSTGRESDB_DATABASE|DB_POSTGRESDB_HOST|QUEUE_BULL_REDIS_HOST|EXECUTIONS_MODE"

## 6) Ver qué imagen “desea” cada servicio (Spec) en Swarm
docker service inspect n8n_n8n_editor --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}'
docker service inspect n8n_n8n_webhook --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}'
docker service inspect n8n_n8n_worker --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}'

## 7) Ver estado/histórico de despliegue de cada servicio
docker service ps n8n_n8n_editor --no-trunc
docker service ps n8n_n8n_webhook --no-trunc
docker service ps n8n_n8n_worker --no-trunc

## 8) Actualizar versión (forzar update por servicio)
Ejemplo para subir versión
docker service update --image n8nio/n8n:1.121.3 n8n_n8n_webhook
docker service update --image n8nio/n8n:1.121.3 n8n_n8n_worker

## 9) Verificar versiones corriendo (contenedores)
docker logs -n 120 $(docker ps -q --filter "name=n8n_n8n_editor" | head -n 1)



docker ps && docker volume ls && docker exec -it postgres_postgres.1.riberkgxr9e8275m4dh95cvyo psql -U postgres -c "\l" && docker exec postgres_postgres.1.riberkgxr9e8275m4dh95cvyo pg_dump -U postgres n8n_queue | gzip > n8n_queue_db_$(date +%F).sql.gz && ls -lh n8n_queue_db_*.sql.gz && docker run --rm -v postgres_data:/volume -v $(pwd):/backup alpine tar czf /backup/postgres_data_$(date +%F).tar.gz -C /volume . && ls -lh postgres_data_*.tar.gz && docker exec -it n8n_n8n_editor.1.zph8wag7d4pzwini7hc5pj738 printenv | grep -E "N8N_ENCRYPTION_KEY|DB_TYPE|DB_POSTGRESDB_DATABASE|DB_POSTGRESDB_HOST|QUEUE_BULL_REDIS_HOST|EXECUTIONS_MODE" && docker service inspect n8n_n8n_editor --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}' && docker service inspect n8n_n8n_webhook --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}' && docker service inspect n8n_n8n_worker --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}' && docker service ps n8n_n8n_editor --no-trunc && docker service ps n8n_n8n_webhook --no-trunc && docker service ps n8n_n8n_worker --no-trunc && docker service update --image n8nio/n8n:1.121.3 n8n_n8n_webhook && docker service update --image n8nio/n8n:1.121.3 n8n_n8n_worker && docker logs -n 120 $(docker ps -q --filter "name=n8n_n8n_editor" | head -n 1)
