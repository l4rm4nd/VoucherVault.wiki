The FOSS community may have developed plugins around VoucherVault.

These will be listed here.

> [!CAUTION]
> These plugins are developed and maintained by third parties.
> 
> Third-party plugins may introduce security risks.
>
> Always review the source code and verify the credibility of the authors before installation or use.

## Deep Linking / Auto Imports

VoucherVault >= 1.27 supports pre-filling form data by GET parameters. Due to this, one can craft a static import URL to automatically import item data into a VoucherVault instance. Authentication and manual item creation is still required and does not impact security.

The idea was suggested by [Raukze](https://github.com/[Raukze](https://github.com/Raukze)) and outlined in this [Github issue](https://github.com/l4rm4nd/VoucherVault/issues/125).

Finally, the author behind VoucherVault spun up a free Cloudflare Worker instance to implement this kind of deep link redirecting service. The linker service is available at `https://vouchervault-linker.lrvt.red` and uses URL fragments via `#` character so that sensitive item details are never shared with the worker's backend or logs (alike to Bitwarden's Send feature). The source code can be found within the [/deeplink](https://github.com/l4rm4nd/VoucherVault/tree/main/deeplink) directory.

The following URL fragment parameters are supported by VoucherVault to define an item's data:

| Parameter | Alias | Description | Example |
|-----------|-------|-------------|---------|
| `name` | - | Item name | `name=Amazon%20Gift%20Card` |
| `issuer` | - | Issuer or store name | `issuer=Amazon` |
| `type` | - | Item type: `giftcard`, `voucher`, `coupon`, `loyaltycard` | `type=giftcard` |
| `code` | `redeem_code` | Redeem code / barcode value | `code=ABCD-1234-EFGH` |
| `code_type` | - | Barcode format: `qrcode`, `ean13`, `ean8`, `code128`, `code39`, `upca`, `upce`, `isbn13`, `isbn10`, `issn`, `pdf417`, `datamatrix`, `azteccode`, `interleaved2of5` | `code_type=qrcode` |
| `pin` | - | PIN code (optional) | `pin=1234` |
| `value` | - | Numeric value | `value=50.00` |
| `value_type` | - | Value type: `money`, `percentage`, `multiplier` | `value_type=money` |
| `issue_date` | - | Issue date (YYYY-MM-DD) | `issue_date=2026-04-07` |
| `expiry_date` | - | Expiry date (YYYY-MM-DD) | `expiry_date=2027-12-31` |
| `description` | - | Item description | `description=Birthday%20gift` |
| `logo` | `logo_slug` | Logo domain for logo.dev | `logo=amazon.com` |
| `color` | `tile_color` | Tile color (hex, URL encoded) | `color=%234154f1` |

Here is an example import link with fictive giftcard data:

https://vouchervault-linker.lrvt.red/create-item#name=Amazon%20Gift%20Card&issuer=Amazon&type=giftcard&code=ABCD-1234-EFGH-5678&code_type=qrcode&pin=1234&value=50.00&value_type=money&issue_date=2026-04-07&expiry_date=2027-12-31&description=Birthday%20gift%20from%20grandma&logo=amazon.com&color=%234154f1

If this URL is opened in a browser, the linker service will ask for your VoucherVault instance URL. Once the URL is provided or previously known, the provided URL fragments behind `#` will be parsed by JS on the client-side and the linker service will redirect to your VoucherVault instance if you click the button `Continue & Import`. After proper authentication and authorization is validated by your VoucherVault instance, you will be prompted by the typical item creation view with the pre-filled data.

> [!WARNING]
> If you use OIDC SSO and were not already authenticated in your VoucherVault instance, parts of the URL fragments are lost during SSO redirects. If so, please click the import link again and it will work.

## Home Assisstant Plugins

- https://github.com/eladnahum5/ha-vouchervault