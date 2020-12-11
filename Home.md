# Operation

## Upgrading PostgreSQL version

```sh
old_pg_version=11
new_pg_version=13
splatoon_stats_compose_project_name=${PWD##*/} # Assume COMPOSE_PROJECT_NAME = ${PWD##*/}

# 1. Stop `postgres` container (Note: use `down` instead of `stop`; See: https://docs.docker.com/compose/reference/down/)
docker-compose down postgres

# 2. Edit postgres.Dockerfile / docker-compose.yml (See diff below)
vi docker/postgres.Dockerfile
vi docker-compose.yml

# 3. Create volume for new PostgreSQL version
docker volume create --name "${splatoon_stats_compose_project_name}_pgdata$new_pg_version"

# 4. Run `pg_upgrade` using https://github.com/tianon/docker-postgres-upgrade
docker run --rm \
   -v "${splatoon_stats_compose_project_name}_pgdata$old_pg_version:/var/lib/postgresql/$old_pg_version/data" \
   -v "${splatoon_stats_compose_project_name}_pgdata$new_pg_version:/var/lib/postgresql/$new_pg_version/data" \
   "tianon/postgres-upgrade:$old_pg_version-to-$new_pg_version"

# 5. Remove old volume after make sure everything is ok.
docker volume rm "${splatoon_stats_compose_project_name}_pgdata$old_pg_version"

# :tada:
```


<details><summary><b>Diff</b></summary>

```diff
diff --git a/docker-compose.yml b/docker-compose.yml
index 8ed3c2c..f027e86 100644
--- a/docker-compose.yml
+++ b/docker-compose.yml
@@ -15,7 +15,7 @@ services:
       POSTGRES_DB: "sranking"
     container_name: sranking-postgres
     volumes:
-      - pgdata11:/var/lib/postgresql/data
+      - pgdata13:/var/lib/postgresql/data
       - ./docker/pg_hba.conf:/var/lib/postgresql/data/pg_hba.conf
   app:
     build:
@@ -31,5 +31,5 @@ services:
       - ./cache:/app/cache
 
 volumes:
-  pgdata11:
+  pgdata13:
     driver: "local"
diff --git a/docker/postgres.Dockerfile b/docker/postgres.Dockerfile
index 7234451..7a4e13c 100644
--- a/docker/postgres.Dockerfile
+++ b/docker/postgres.Dockerfile
@@ -1,4 +1,4 @@
-FROM postgres:11-alpine
+FROM postgres:13-alpine
 
 # See "How to extend this image" section in https://hub.docker.com/_/postgres/
 # for how this works.
```
</details>

## Misc scripts

```sh
# Dumping database (with compression)
docker-compose exec -T postgres pg_dump -Fc --no-acl --no-owner --create --clean --if-exists -U postgres sranking > "sranking-dump-`date "+%Y%m%d"`"

# Restoring from dump
docker-compose exec -T postgres pg_restore -d sranking -U postgres < sranking-dump-YYYYMMDD
```