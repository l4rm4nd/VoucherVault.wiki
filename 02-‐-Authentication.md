VoucherVault is built using the Django framework. Therefore, you can use the official Django documentation to manage user accounts.

In general, you can log into VoucherVault using your superuser `admin` account and manage or create new users in the admin panel at `/admin`.

Alternatively, you can use Django's `manage.py` via the CLI by execing into the running container.

# Default Login

VoucherVault creates an `admin` user automatically during first start. The corresponding password is auto-generated and displayed in the container logs once. 

Please ensure to note down this password, as it will not be shown again after container restarts.

````
# inspect container logs to retrieve admin password
docker compose logs -f
````

# Create Normal Users

You can log into VoucherVault using your superuser `admin` account and create new users in the admin panel.

![image](https://github.com/user-attachments/assets/b5773dd1-350c-4a23-9e07-36d7d4e5e8ec)

# Create Admin Users

Via the HTTP admin portal or via CLI.

> [!WARNING]
> If you create a new superuser via the HTTP admin portal, ensure to enable `Staff status` as well as `Superuser status`.

![image](https://github.com/user-attachments/assets/5c4d0d4b-e2af-47f1-b566-7392f33e3c2f)

https://docs.djangoproject.com/en/5.0/topics/auth/default/#creating-superusers

````
# exec into container
docker exec -it vouchervault bash

# create new superuser
python manage.py createsuperuser
````

# Change User Passwords

In user profile settings for regular users or via the HTTP admin portal as superuser. Alternatively, using the CLI.

![image](https://github.com/user-attachments/assets/c083d994-c2d6-4eb9-a54a-81614b36cdeb)

> [!WARNING]
> Only affects non-OIDC users. OIDC users can only authenticate via the OIDC login flow (except of superusers).

https://docs.djangoproject.com/en/5.0/topics/auth/default/#changing-passwords

````
# exec into container
docker exec -it vouchervault bash

# create new superuser
python manage.py changepassword <username>
````

# OIDC Authentication

> [!CAUTION]
> For OIDC to work, your VoucherVault instance must be run behind a reverse proxy with TLS enabled. 
>
> The reasons for this are security and strict HTTPS callback URLs of your IdP.

You can enable OIDC SSO by setting the environment variable `OIDC_ENABLED` to `True`. Also define all other relevant OIDC env variables properly according to your Identity provider setup. Once OIDC is enabled, the local authentication for regular user accounts is replaced by a single OIDC login button. Only superadmins are allowed to use local authentication via the `/admin` portal.

![PoC](https://github.com/user-attachments/assets/63b9fafd-07e0-46e9-99fe-c76962267bd2)

Users authenticating via OIDC SSO are automatically onboarded as low-priv user accounts on VoucherVault.

You can change this behaviour by setting the environment variable `OIDC_CREATE_USER` to `False`. If disabled, OIDC authentication will only work for user accounts that were created by a superadmin beforehand manually. The important claim is the user account's email address. Note that OIDC users cannot change their password on VoucherVault as the password will never be used for authentication.

If you want to grant superuser privileges to an OIDC SSO user, let the SSO user authenticate against VoucherVault, which will onboard the user account automatically. Then, manually log in as superuser `admin` at `/admin` and manually assign the `Superuser status` and `Staff status` for the account.

## Setup Instructions

The OIDC setup was tested against Authentik IdP:

### Create Provider

1. Log into Authentik as admin
1. Create a new Provider at `/if/admin/#/core/providers`
   1.   Choose client type `confident`
   1.   Choose client id `vauchervault`
   1.   Add the redirect url `https://<FQDN>/oidc/callback/`. Replace `<FQDN>` with your VoucherVault instance's domain name.
   1.   Select Authentik's self-signed certificate as signing key, if you want to use `RSA256`. If you leave the signing key field empty, the algorithm `HS256` is used instead. Your selection must be reflected later in the `OIDC_RP_SIGN_ALGO` environment variable of the `docker-compose.yml` file. If `RSA256` was chosen, you must either define `OIDC_RP_IDP_SIGN_KEY` or `OIDC_OP_JWKS_ENDPOINT` as environment variable. I recommend using RS256 and setting the JKWS URL as env.
1. Make note of the client id and client secret; reflect those in the VoucherVault compose env variables
1. Safe the Provider

![image](https://github.com/user-attachments/assets/c48bd87c-917b-4ff1-90dd-d753fec87565)

### Create Application

1. Log into Authentik as admin
1. Create a new Application at `if/admin/#/core/applications`
   1.   Choose slug name `vouchervault`
1. Select the previously created Provider at interfaces
1. Safe the Application

![image](https://github.com/user-attachments/assets/389672d1-2179-4119-a184-2e1366ccc2ec)

Restart the VoucherVault container stack and enjoy OIDC.

> [!CAUTION]
> Please double-check the OIDC configuration on Authentik.
>
> Ensure that the redirect URLs are defined correctly.
>
> Reflect the OIDC configuration parameters in the VoucherVault `docker-compose.yml` file via the environment variables.

> [!TIP]
> If errors occur and you want to troubleshoot, may set the env variable `DEBUG` to `True`.
>
> This way, you will receive detailled debug error messages within the browser.