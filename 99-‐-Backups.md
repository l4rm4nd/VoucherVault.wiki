# General Backup Strategy
The `./volume-data/database` Docker bind mount volume holds all application data. 

The `./volume-data/database/db.sqlite3` file holds database related data. The `./volume-data/database/uploads/` directory holds your user-related file uploads such as PDFs and/or images of vouchers/coupons/giftcards and so on.

Therefore, by backing up this bind mount volume, all application data is saved.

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
> [!WARNING]
> Also copy the `./volume-data/database/uploads` folder to another secure location. This folder holds your user file uploads (PDFs and/or images).
