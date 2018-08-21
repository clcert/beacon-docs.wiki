# Introduction

The following is a list of procedures in case of Beacon emergencies.

## Restore Database from backup

### Automatic backup

### Rearrange backups in external server

### Load backup

### Restart database with backup data

## Reconfigure main server (start same services in new machine)

## Start a new chain

The `generator` must be stopped (preferably at the beginning of the minute when the module is idle) and rebuild specifying the option that allows to create the first record as the beginning of a new chain. 

```
$ docker-compose stop beacon-generator
$ docker-compose build --build-arg NEW_CHAIN=-n beacon-generator
$ docker-compose up -d beacon-generator
```

Remember to rebuild the `generator` module without the NEW_CHAIN argument before updating or restarting the module, in order to not create a non wanted start of chain.

```
$ docker-compose rm -sf beacon-generator
$ docker-compose build beacon-generator
$ docker-compose up -d beacon-generator
```

### Upgrade from 1.0 to 2.0
1. Stop `beacon-collector`, `beacon-generator`, `beacon-monitor` and `beacon-api`.
2. Update `beacon-api` and migrate DB. Stop `beacon-api`
3. Change version in app_info table.
4. Set chainIndex and pulseIndex in old records: 
```
update records set "chainIndex" = 1;
update records set "pulseIndex" = "id";
```
5. Update `beacon-monitor`
6. Update `beacon-collector`
7. Modify `.env` to establish NEW_CHAIN and update `beacon-generator`
8. Restart `beacon-api`
9. Restart `nginx-beacon`