# Changelog

## [0.84.1.1] - 2026-12-04

### Changed
- Synced with upstream netbirdio/addon-netbird v0.84.1 (NetBird client v0.84.1)
- Dropped the `admin_url` option; the `--admin-url` flag was removed from NetBird in v0.84.0
- Added the `preshared_key` option
- Redact the setup key and preshared key (and secret-named `env_vars`) in the add-on log
- Stop passing the deprecated `--enable-rosenpass=false` on every start
- Updated base image to ghcr.io/hassio-addons/base 21.1.1

### Fork notes
- Kept `hostname` as free text (`str?`) instead of upstream's strict hostname pattern

## [v0.84.1] - 2026-12-01

### Changed
- Updated to NetBird v0.84.1

### Upstream Release Notes
## Changelog
* c3cbccca7ec0cf3bfc0326f45d33a7684e70a07f [management] Make synthesised proxy-access policy IDs unique per target (#8796) (#8803)
* a055f4fb3f89e50bea5937bc65ee951adf3ab7f7 [management] Fix group conversion on account fallback path for nmap components (#8792) (#8802)
