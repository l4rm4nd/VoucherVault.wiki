# Description

Since VoucherVault v1.7 an API endpoint is available at `/en/api/get/stats`.

The endpoints requires Bearer authentication. 

An API token can be created within the Django admin interface.

# Usage

1. Log into the Django admin panel
2. Browse the `API Settings` area and create a new API token by hitting the `ADD API SETTINGS` button
3. Make note of the newly created API token

Afterwards, you can use the API token to query the stats endpoint:

````bash
curl -H "Authorization: Bearer <API-TOKEN>" http://127.0.0.1:8000/en/api/get/stats
````

> [!WARNING]
> The API endpoint is provided using `i18n_patterns`. So it must be prepended with a language code like `en` or `de
