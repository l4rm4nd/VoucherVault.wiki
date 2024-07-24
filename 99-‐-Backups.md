# General Backup Strategy
The `db.sqlite3` database file in the Docker bind mount volume holds all application data.

Therefore, by backing up this file or the bind mount volume in general, all application data is saved.

> [!WARNING]
> Read the official [SQLite3 documentation](https://sqlite.org/backup.html) regarding backups.

# Manual Backups via Django

You can also dump the SQLite database content manually using Django's `manage.py`. 

This may help if something bricks and you have to re-import your application data into a freshly spawned VoucherVault container.

Proceed as follows:

## Export data
````
# exec into the vouchervault container
docker exec -it vouchervault bash

# export sqlite3 database tables into outfile
python manage.py dumpdata auth.group > database/backup_db_table_groups.json
python manage.py dumpdata auth.user > database/backup_db_table_users.json
python manage.py dumpdata myapp.item > database/backup_db_table_items.json
python manage.py dumpdata myapp.transaction > database/backup_db_table_transactions.json
````
You will find the backup files within the Docker bind mount volume dir `./volume-data/database/`.

## Import data
````
# import old backup outfiles into sqlite3
python manage.py loaddata database/backup_db_table_groups.json
python manage.py loaddata database/backup_db_table_users.json
python manage.py loaddata database/backup_db_table_items.json
python manage.py loaddata database/backup_db_table_transactions.json
````
