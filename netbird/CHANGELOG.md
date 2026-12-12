# Changelog

## [v0.85.1.1] - 2026-12-12

### Removed
- Removed the `rosenpass` and `rosenpass_permissive` options. NetBird deprecated Rosenpass in v0.84.0 and replaced it with ML-KEM; to use ML-KEM, add `NB_ENABLE_PQ_MLKEM` = `true` under `env_vars`. If Rosenpass was on, the add-on turns it off at the next start and logs a warning; Rosenpass variables in `env_vars` (`NB_ENABLE_ROSENPASS`, `NB_ROSENPASS_PERMISSIVE` and their `WT_` forms) are ignored with a warning. Peers that still require Rosenpass (non-permissive) can then no longer connect to this one. Home Assistant logs a warning about the leftover saved option values; they have no effect.

## [v0.85.1] - 2026-12-11

### Changed
- Updated to NetBird v0.85.1

### Upstream Release Notes
# Release Notes for v0.85.1

## Highlights

### 🛡️ Support for configuring post-quantum with ML-EM via GUI client is here


<img width="879" height="642" alt="image" src="https://github.com/user-attachments/assets/e4a936e1-c554-4d3b-89bf-8abec69dbf7f" />

### **⚠️ Breaking (Enterprise):** Event streaming, EDR and IdP sync integrations now refuse private and internal addresses (RFC 1918, loopback, link-local, `100.64.0.0/10`), so integrations that use internal endpoints stop working after you upgrade.
To allow them, set `NB_EVENT_STREAMING_ALLOW_PRIVATE_DESTINATIONS`, `NB_EDR_ALLOW_PRIVATE_DESTINATIONS` or `NB_IDP_ALLOW_PRIVATE_DESTINATIONS` to `true` on `netbird-server`. With traffic flow enabled, also set the event streaming variable on the enricher.
A value for the event streaming variable that isn't a boolean now stops the enricher from starting. IdP sync only accepts Microsoft Graph and Google token endpoints.

Docs: [Integrations with Private Endpoints](https://docs.netbird.io/selfhosted/enterprise/private-destinations)


## What's Changed
* [client] Check the pty-req window size length before slicing it (#8900) by @lixmal in https://github.com/netbirdio/netbird/pull/8913
* [management] backport of remove legacy resource policy handling (#8915) by @dmitri-netbird in https://github.com/netbirdio/netbird/pull/8920
* [client] Add ML-KEM toggles to the desktop settings (#8924) by @riccardomanfrin in https://github.com/netbirdio/netbird/pull/8930
* [client] Install idle lazy peers with the configured preshared key (#8894) by @mlsmaycon in https://github.com/netbirdio/netbird/pull/8906
* [client] Keep the preshared key when the kernel backend clears a peer endpoint (#8893) by @mlsmaycon in https://github.com/netbirdio/netbird/pull/8905
* [management] Run the ephemeral peer cleanup on a context of its own (#8903, #8921) by @bison in https://github.com/netbirdio/netbird/pull/8932


**Full Changelog**: https://github.com/netbirdio/netbird/compare/v0.85.0...v0.85.1
