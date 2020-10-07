# Operation

## Misc scripts

```sh
# Dumping database
docker-compose exec -T postgres pg_dump --create --clean --compress --if-exists -U postgres sranking > ../sranking-dump
```