# Docker Volumes

VoucherVault makes use of Docker bind mount volumes.

The container's `docker-compose.yml` file declares a single volume mapping. It maps the container's database folder to the Docker host server, spawning VoucherVault.

This is necessary in order to persist data over container restarts.

## Default Location

The default location where the container's database data is mounted on your Docker host server is:

````
./volume-data/database
````
Within this directory on your server, you will find the `db.sqlite3` file.

This file holds all application data like user accounts, your vouchers/giftcards/coupons and so on.

## Backups

The `db.sqlite3` database file holds all application data.

Therefore, by backing up this file of the bind mount volume in total, all application data is saved.

> [!WARNING]
> Read the official [SQLite3 documentation](https://sqlite.org/backup.html) regarding backups.

### Manual Django Backups

You can alternatively dump the SQLite database content manually using Django's `manage.py`. This may help if something bricks and you have to re-import your application data into a freshly spawned VoucherVault container.

Proceed as follows:

#### Export data | Create Backup
````
# exec into the vouchervault container
docker exec -it vouchervault bash

# export sqlite3 database tables into outfile
python manage.py dumpdata auth.group > database/backup_db_table_groups.json
python manage.py dumpdata auth.user > database/backup_db_table_users.json
python manage.py dumpdata myapp.item > database/backup_db_table_items.json
python manage.py dumpdata myapp.transaction > database/backup_db_table_transactions.json
````

#### Import data | Recover Backup:
````
# import old backup outfiles into sqlite3
python manage.py loaddata database/backup_db_table_groups.json
python manage.py loaddata database/backup_db_table_users.json
python manage.py loaddata database/backup_db_table_items.json
python manage.py loaddata database/backup_db_table_transactions.json
````
