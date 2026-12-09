# Mailcheap integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `mailcheap`
- Class: `Modules\Providers\Mailcheap\MailcheapProvider`
- Installed path: `modules/providers/mailcheap/MailcheapProvider.php`

## Settings

- `host` (text), required — Mail Server Hostname. Your Mailcheap server, e.g. mail.example.com. The API lives at https://<host>/api/v1/.
- `username` (text), required — Admin Username. A MasterAdmin or DomainAdmin account with API access enabled.
- `password` (password), required — Password

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
