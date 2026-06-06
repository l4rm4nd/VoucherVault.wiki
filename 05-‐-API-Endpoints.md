# Description

Since VoucherVault v1.7 an API endpoint is available at `/en/api/get/stats`.

The endpoint requires Bearer authentication. 

An API token must be created within the Django admin interface.

# Create API Token

1. Log into the Django admin panel at `/admin`
2. Browse the `API Settings` area and create a new API token by hitting the `ADD API SETTINGS` button and `Save`
3. Make note of the newly created API token

# Usage

You can use the API token to query the `/en/api/get/stats` endpoint:

````bash
curl -H "Authorization: Bearer <API-TOKEN>" http://127.0.0.1:8000/en/api/get/stats
````

> [!TIP]
> The API endpoint supports a username filter via `?user=<username>`. So you can filter stats for specific users only.
> 
> If the GET param is not defined, the API will return item stats over all users.

> [!WARNING]
> The API endpoint is provided using `i18n_patterns`. 
> 
> So it must be prepended with a language code like `en` or `de|fr|it`. Otherwise, you'll receive a 302 redirect.

The JSON API response will look something like this:

````
{
  "item_stats": {
    "total_items": 2,
    "total_value": "87.50",
    "vouchers": 1,
    "giftcards": 1,
    "coupons": 0,
    "loyaltycards": 0,
    "used_items": 1,
    "available_items": 1,
    "expired_items": 0,
    "soon_expiring_items": 0
  },
  "user_stats": {
    "total_users": 2,
    "active_users": 2,
    "disabled_users": 0,
    "superusers": 1,
    "staff_members": 2
  },
  "issuer_stats": [
    {
      "issuer": "Spotify",
      "count": 1,
      "total_value": "50.00"
    },
    {
      "issuer": "Netflix",
      "count": 1,
      "total_value": "37.50"
    }
  ],
  "item_details": [
    {
      "id": "bb24d5e3-86f6-4f4a-a3f4-cc6f19cbdd73",
      "type": "giftcard",
      "name": "Spotify 50",
      "issuer": "Spotify",
      "value": "50.00",
      "value_type": "money",
      "issue_date": "2025-01-15",
      "expiry_date": "2026-01-15",
      "description": "Premium Music",
      "is_used": false,
      "is_pinned": false,
      "currency": "EUR",
      "user__username": "user1",
      "redeem_code": "123",
      "code_type": "QR-Code",
      "pin: "4567"
    },
    {
      "id": "a27d9e3c-1bc1-4269-93f3-1db6aef2f14c",
      "type": "voucher",
      "name": "Netflix Voucher",
      "issuer": "Netflix",
      "value": "37.50",
      "value_type": "money",
      "issue_date": "2024-12-01",
      "expiry_date": "2025-12-01",
      "description": "1-month subscription",
      "is_used": true,
      "is_pinned": true,
      "currency": "CAD",
      "user__username": "user2",
      "redeem_code": "123",
      "code_type": "QR-Code",
      "pin: "4567"
    }
  ]
}
````

The `issuer_stats` will group items by issuer name and sum-up the value. Only works if you use the exact same issuer name. Otherwise, it is treated as a unique issuer and listed individually.

The `soon_expiring_items` (available since v1.10.1) is based on the environment variable `EXPIRY_THRESHOLD_DAYS` or if unset `30` days.

# Widgets and Dashboards

You may use the API to display stats of VoucherVault within another application.

## Home Assisstant

You can use the sensor rest integration to send an API request.

https://www.home-assistant.io/integrations/rest/

Just add this sensor to your HA `configuration.yaml`, define your API token and restart HA:

````
sensor:
  - platform: rest
    name: "VoucherVault Stats"
    resource: "https://voucher.example.com/en/api/get/stats?user=admin"
    scan_interval: 1800
    method: GET
    headers:
      Authorization: "Bearer <API-TOKEN>"
    value_template: "{{ value_json['item_stats']['total_value'] }}"
    json_attributes:
      - item_stats
      - user_stats
      - issuer_stats
````

Afterwards, the new sensor will be available within HA's web dashboard. Just use the `sensor` tile/card.

It shows the total value as default but you can freely adjust to your needs at `value_template` directive.

![image](https://github.com/user-attachments/assets/66ff7774-2e0f-46c8-9639-959545885f15)

## Homepage Dashboard

One of the popular home dashboards is [Homepage](https://github.com/gethomepage/homepage).

Homepage supports custom API requests. 

Just edit your `services.yaml` configuration file and add the following:

````
    - VoucherVault Stats:
        href: https://voucher.example.com
        description: VoucherVault
        icon: vouchervault.svg
        siteMonitor: https://voucher.example.com
        widget:
          type: customapi
          url: https://voucher.example.com/en/api/get/stats?user=admin
          method: GET
          headers: 
            Authorization: Bearer <API-TOKEN>
          mappings:
            - field:
                item_stats: available_items
              label: Available Items
            - field:
                item_stats: soon_expiring_items
              label: Soon Expiring Items              
            - field:
                item_stats: total_value
              label: Total Value
            - field:
                user_stats: active_users
              label: Active Users
````

![image](https://github.com/user-attachments/assets/6c335398-0b18-420a-b039-d29c22f9bf27)