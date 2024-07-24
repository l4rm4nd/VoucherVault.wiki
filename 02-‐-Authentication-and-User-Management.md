# Authentication

VoucherVault is built using the Django framework. Therefore, you can use the official Django documentation to manage user accounts.

### Default Login

VoucherVault create an `admin` user automatically during first start. The corresponding password is auto-generated and displayed in the container logs once. Please ensure to note down this password, as it will not be shown again after container restarts.

````
# inspect container logs to retrieve admin password
docker compose logs -f
````

### Create Admin Users

https://docs.djangoproject.com/en/5.0/topics/auth/default/#creating-users

````
# exec into container
docker exec -it vouchervault bash

# create new superuser
python manage.py createsuperuser
````

### Change User Passwords

https://docs.djangoproject.com/en/5.0/topics/auth/default/#changing-passwords

````
# exec into container
docker exec -it vouchervault bash

# create new superuser
python manage.py changepassword <username>
````