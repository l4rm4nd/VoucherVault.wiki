VoucherVault is developed with the Django framework.

Therefore, one can use native Django tools to recover a user's password or create new user accounts.

May read [here](https://docs.djangoproject.com/en/5.0/topics/auth/default/).

### Create Admin Users

````
# exec into container
docker exec -it vouchervault bash

# create new superuser
python manage.py createsuperuser
````

### Change User Passwords

````
# exec into container
docker exec -it vouchervault bash

# create new superuser
python manage.py changepassword <username>
````