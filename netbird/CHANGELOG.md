# Changelog

## [v0.86.0] - 2026-12-24

### Changed
- Updated to NetBird v0.86.0

### Upstream Release Notes
# Release Notes for v0.86.0

## Highlights

### 🌍 Exit nodes as their own resource, controlled by access policies

Exit nodes are now a dedicated resource in the management API. Previously you set one up as a `0.0.0.0/0` network route. Now you create a named exit node, choose the peers that route its traffic, and use an access policy to decide who can use it.

- **Access through policies:** set the exit node as the destination of an access control policy, and only the sources in that policy can use it.
- **High availability:** add several routing peers to one exit node. The enabled peer with the lowest metric is the primary, and the others take over when it is unavailable.
- **Automatic or user-selected:** exit nodes apply automatically to allowed peers by default. Set `auto_apply` to `false` to let users choose them in the client.

A peer can belong to only one exit node, and a policy that targets an exit node can contain only that rule. Deleting an exit node also deletes the policies that target it. Existing `0.0.0.0/0` exit node routes are not converted.

Exit nodes are available through the API in this release. Dashboard support will follow.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/c4a053ee-fec3-4de6-9c00-58c5074ab228" />


📖 [Exit Nodes API](https://docs.netbird.io/ipa/resources/exit-nodes) · #8687, #8705

### 🔑 Zero-touch enrollment with an MDM setup key

Windows and macOS devices can now join your account on first start without a user login. Set `setupKey` and `managementURL` in the same MDM policy, and the client registers itself whenever Management does not know the device.

- The key is ignored unless the policy also sets a valid `managementURL`, so it is only sent to the server you pinned.
- Devices that are already registered do not spend a use of the key.
- A device that is removed or logged out registers again while the key is valid and still in the policy. To remove a device for good, revoke the key or take it out of the policy first.
- Local users can read the key. Use a reusable key with a usage limit, a short expiry and restricted auto-groups.

📖 [MDM integration](https://docs.netbird.io/client/mdm-integration#setupKey) · #8965

### 🛡️ SELinux policy for the client

The new `netbird-selinux` RPM confines the NetBird daemon on hosts running SELinux in enforcing mode. Previously the daemon ran unconfined. The client RPM recommends the package, so `dnf` installs it by default. See Behavior changes before you upgrade.

📖 [Policy and booleans](https://github.com/netbirdio/netbird/blob/v0.86.0/release_files/selinux/README.md) · #8416

### 🚦 Rate limiting for the reverse proxy

The proxy can now limit each client source across all services on an instance: new and concurrent connections, HTTP requests, distinct hostnames, and repeated misses such as unknown hosts or failed credentials.

It is off by default. Set `NB_PROXY_RATELIMIT_MODE=observe` to log and count what would be refused, then switch to `enforce` once the limits fit your traffic.

📖 [Rate limiting reference](https://github.com/netbirdio/netbird/blob/v0.86.0/proxy/internal/ratelimit/README.md) · #8853

### 🔒 Post-quantum enforcement on relay servers

Standalone relay servers have two new opt-in settings:

| Variable | Effect |
| --- | --- |
| `NB_RELAY_FORCE_TLS13` | Refuses connections below TLS 1.3 |
| `NB_RELAY_FORCE_PQ_CONN` | Requires TLS 1.3 and an ML-KEM hybrid key exchange |

`NB_RELAY_FORCE_PQ_CONN` locks out clients older than v0.60.3 and TLS-terminating proxies without ML-KEM support. Neither variable applies to the relay inside the combined `netbird-server`.

#8923, #8929

## Security

- **Traefik v3.7.23:** the installers and migration script now use Traefik v3.7.23 (previously v3.7.18), which fixes three advisories published on December 18. Existing deployments are not updated automatically: set `image: traefik:v3.7.23` on the `traefik` service, or `NETBIRD_TRAEFIK_TAG=v3.7.23` in `.env` for Enterprise, then recreate the container. 📖 [Traefik security fixes](https://docs.netbird.io/selfhosted/maintenance/upgrade#traefik-security-fixes) #9040
- **Reverse proxy header authentication:** services now limit failed credential attempts, which were previously unlimited. #8852, #8962

## Behavior changes

- **SELinux hosts:** installing `netbird-selinux` restarts a running daemon. If you use SSH remote port forwarding or the local metrics endpoint, run `setsebool -P netbird_bind_all_ports=on`. To install the client without the policy, use `--setopt=install_weak_deps=False`. #8416
- **Reverse proxy header authentication:** by default, five rejected values from one source within five minutes block it for 15 minutes. Each service also allows a burst of 10 uncached checks, refilled at one per second. Throttled requests get a `429`. Tune the limits with the `NB_PROXY_AUTH_*` variables. If the proxy runs behind a load balancer, configure trusted proxies so that clients do not share one budget. 📖 [Credential limits](https://github.com/netbirdio/netbird/blob/v0.86.0/proxy/internal/auth/README.md) #8852, #8962

## What's New

### Client

- Added the `disableUpdateNotifications` MDM key and the `--disable-update-notifications` service flag to hide new version announcements. #8644
- The browser login popup now shows the login URL with a copy button, so you can sign in from another browser or profile. #8845
- Renamed the desktop Rosenpass toggle to "Enable Rosenpass". #8902
- MDM key names are now matched case-insensitively on iOS and Android. #8911
- Added `allowGroups` to the macOS policy script. #8919
- The macOS pkg installer can now replace a Homebrew install. #8901
- Fixed macOS sending lookups outside the tunnel when a DHCP server announces `.` as its domain. #8868
- Fixed connections from a macOS peer to its own NetBird address. #8717
- Fixed Windows registering the NetBird address in DNS in the moment before registration was disabled. #9024
- Fixed ML-KEM key rotation on iOS. #8891
- iOS now receives the IPv4 and IPv6 interface addresses together. #9029
- Fixed traffic to a peer dropping in userspace mode when an unused relay path closed while TURN was active. #8843
- Lazy connections now get a full inactivity window after waking, and a data race in inactivity tracking is fixed. #8940, #8927

### Management

- Added the `peer_login_select_account_enabled` account setting to the API. It shows the identity provider's account picker when a registered peer logs in, which helps Microsoft Entra ID users with several accounts. #9052, #9065
- Nameserver groups can now contain more than three nameservers. #8970
- Reduced the work done during a peer's initial sync. #8989
- Fixed a Management panic on the first peer sync when the Relay or TURN configuration had no `CredentialsTTL`. #8987

### Relay

- Control messages over QUIC now use a reliable stream, so packet loss can no longer drop authentication or peer status messages. Client and relay both need v0.86.0; older versions keep working as before. 📖 [Control messages over QUIC](https://docs.netbird.io/about-netbird/understanding-nat-and-connectivity#control-messages-over-quic) #8912
- Removed per-packet overhead from the peer activity metric. #8749

### Reverse proxy

- The proxy now recovers without a restart after its embedded peer is deleted in Management. #8755

### Infrastructure and Miscellaneous

- Fixed the Enterprise migration when local authentication is disabled or when pasted license keys leave extra input. The script now asks you to confirm the planned changes. #9000
- Added OCI labels to the Docker images. #8980
- Dependabot now updates the UBI base images. #9003

### Also in v0.85.1 and v0.85.2

- ML-KEM toggles in the desktop settings. #8924
- Preshared key fixes for lazy connections and kernel-mode endpoint changes. #8893, #8894
- `NB_DNS_KEEP_UPSTREAM_ORDER` to keep the configured DNS upstream order. #8985
- Ephemeral peer cleanup fixes. #8903, #8921
- Removal of legacy resource policy handling. #8915
- Validation of the SSH `pty-req` window size. #8900
- UBI base images refreshed to 9.9. #9002

## New Contributors

- @hacdias made their first contribution in #8717

**Full Changelog**: https://github.com/netbirdio/netbird/compare/v0.85.2...v0.86.0
