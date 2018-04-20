# Introduction

The following is a list of procedures in case of Beacon emergencies.

## Restore Database from backup

### Automatic Backup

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

### Why start a new chain?