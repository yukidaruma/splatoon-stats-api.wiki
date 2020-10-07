# Operation

## Misc scripts

```sh
# Dumping database (with compression)
docker-compose exec -T postgres pg_dump -Fc --no-acl --no-owner --create --clean --if-exists -U postgres sranking > sranking-dump

# Restoring from dump
docker-compose exec -T postgres pg_restore -c0 -U postgres sranking < sranking-dump
```