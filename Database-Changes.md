# Database Changes

## Add or modify table (model)
In order to add or modify a table (model), follow this steps:

1. Update `beacon-api` in order to include the new model specification.
2. Go to `beacon-api` container and start a `bash` session (`$ docker exec -it [beacon-container-full-name] bash`).
3. Using pycharm Database visual tool, drop table `alembic_version`.
4. `$ python manage.py db init` 
5. `$ python manage.py db migrate` 
6. `$ python manage.py db upgrade` 