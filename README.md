# Mailcheap for MyBill

Mailcheap hosted email: your mail domains, mailbox counts and storage usage.

This is the official Mailcheap infrastructure provider for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Mailcheap website: https://www.mailcheap.co

## Server types

Mailcheap supports email through MyBill.

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Mailcheap** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Mailcheap credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Mail Server Hostname | text | Yes |
| Admin Username | text | Yes |
| Password | password | Yes |

- **Mail Server Hostname** — Your Mailcheap server, e.g. mail.example.com. The API lives at https://<host>/api/v1/.
- **Admin Username** — A MasterAdmin or DomainAdmin account with API access enabled.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-mailcheap/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
