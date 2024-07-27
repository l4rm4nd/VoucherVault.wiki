Upgrading to a newer VoucherVault release version is typically straight-forward.

# How to Upgrade

1. Backup your Docker bind mount volume according to [this wiki entry](https://github.com/l4rm4nd/VoucherVault/wiki/99-%E2%80%90-Backups)
2. Stop the VoucherVault stack via `docker compose down`
3. Edit the `docker-compose.yml` and pin the newly released version tag
4. Stop the VoucherVault stack via `docker compose up -d`

Once spawned, an automatic database migration takes place. This will adjust the database model if necessary and ensures that the new VoucherVault instance works with your old data.

Then, you can log into your VoucherVault instance and enjoy the new features and bug fixes.

# Troubleshooting

In rare circumstances it may be possible that automatic database migrations are not possible.

If so, you may have to issue another manual database migration. To do so:

````
# exec into the vouchervault container
docker exec -it vouchervault bash

# collect migrations
python manage.py makemigrations
python manage.py makemigrations myapp

# make migrations
python manage.py migrate
python manage.py migrate myapp
````

> [!TIP]
> During migrations you may be asked to provide a default value. This occurs, if there is a new database model, which requires a mandatory field. Your old database items do not have this database field yet. Therefore, you must provide a default value. 