# Description

Since VoucherVault v1.7 an API endpoint is available at `/en/api/get/stats`.

The endpoint requires Bearer authentication. 

An API token must be created within the Django admin interface.

# Usage

1. Log into the Django admin panel at `/admin`
2. Browse the `API Settings` area and create a new API token by hitting the `ADD API SETTINGS` button
3. Make note of the newly created API token

Afterwards, you can use the API token to query the `/en/api/get/stats` endpoint:

````bash
curl -H "Authorization: Bearer <API-TOKEN>" http://127.0.0.1:8000/en/api/get/stats
````

> [!WARNING]
> The API endpoint is provided using `i18n_patterns`. 
> 
> So it must be prepended with a language code like `en` or `de|fr|it`. Otherwise, you'll receive a 302 redirect.

The JSON API response will look something like this:

````
{
  "item_stats": {
    "total_items": 3,
    "total_value": "317.00",
    "vouchers": 1,
    "giftcards": 1,
    "coupons": 1,
    "loyaltycards": 0,
    "used_items": 0,
    "unused_items": 3,
    "expired_items": 0
  },
  "user_stats": {
    "total_users": 1,
    "active_users": 1,
    "disabled_users": 0,
    "superusers": 1,
    "staff_members": 1
  },
  "issuer_stats": [
    {
      "issuer": "Amazon",
      "count": 2,
      "total_value": "195.00"
    },
    {
      "issuer": "Media Markt",
      "count": 1,
      "total_value": "122.00"
    }
  ]
}
````

## Home Assisstant

You can use the sensor rest integration to send an API request.

https://www.home-assistant.io/integrations/rest/

Just add this sensor to your HA `configuration.yaml` and restart HA:

````
sensor:
  - platform: rest
    name: "VoucherVault Stats"
    resource: "https://voucher.lrvt.de/en/api/get/stats"
    scan_interval: 1800
    method: GET
    headers:
      Authorization: "Bearer <API-TOKEN>"
    value_template: "{{ value_json['item_stats']['total_value'] }}"
    json_attributes:
      - item_stats
      - user_stats
      - issuer_stats

  - platform: template
    sensors:
      vouchervault_item_stats:
        friendly_name: "VoucherVault Item Stats"
        value_template: "{{ state_attr('sensor.vouchervault_stats', 'item_stats') }}"
        
      vouchervault_user_stats:
        friendly_name: "VoucherVault User Stats"
        value_template: "{{ state_attr('sensor.vouchervault_stats', 'user_stats') }}"
        
      vouchervault_issuer_stats:
        friendly_name: "VoucherVault Issuer Stats"
        value_template: "{{ state_attr('sensor.vouchervault_stats', 'issuer_stats') }}"  
````

Afterwards, the new sensor will be available within HA's web dashboard. Just use the `sensor` tile/card.

It shows the total value as default but you can freely adjust to your needs at `value_template` directive.