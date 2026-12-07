# Changelog

## [v0.85.0] - 2026-12-07

### Changed
- Updated to NetBird v0.85.0

### Upstream Release Notes
# Release Notes for v0.85.0

## Highlights

### 🛡️ Post-quantum key exchange with ML-KEM (experimental, opt-in)

Peers can now derive their WireGuard pre-shared key from a hybrid **X25519 + ML-KEM-1024** key exchange, so traffic recorded today cannot be decrypted later by an attacker with a quantum computer. The key stays secret as long as either X25519 or ML-KEM holds. ML-KEM is the replacement for Rosenpass: the exchange rides the connection offer and answer the peers already send through Signal, at about 3.2 KB per exchange, and the key is rotated at every WireGuard rekey over the tunnel itself, on UDP port `51833` of the NetBird interface.

**It is off by default.** Turn it on with `netbird up --enable-pq-mlkem`, `NB_ENABLE_PQ_MLKEM=true` in the daemon environment, the `mlkemEnabled` MDM key, or the account setting in Management, which sets a minimum that every peer applies. Enabling ML-KEM turns Rosenpass off on that peer.

| Mode | Peer that runs ML-KEM | Peer that does not |
| --- | --- | --- |
| Off (default) | Classic WireGuard connection | Classic WireGuard connection |
| Permissive | The tunnel normally comes up on the post-quantum key, or comes up without it and switches once an exchange completes | Classic WireGuard connection |
| Strict (`--pq-mlkem-strict`) | No traffic flows until the post-quantum key is in place | No traffic flows |

- **Turn on strict mode only once every peer it must reach runs ML-KEM.** Older clients and clients in off mode keep working with each other and with permissive peers, but not with strict peers.
- **Only the pre-shared key is post-quantum.** Peer authentication still relies on the WireGuard keys and on Signal's end-to-end encryption, both based on X25519.
- **Platforms.** On Linux, macOS, Windows, FreeBSD and Docker it is turned on with `netbird up` flags, environment variables, MDM or the account setting. On Android and iOS only MDM and the account setting apply, once the app ships a client with ML-KEM.
- **Lazy connections.** In userspace and netstack mode an idle tunnel stops rotating, so lazy connections can go back to idle. In kernel mode the exchange keeps repeating while the tunnel is up.
- **Versions.** Both peers need NetBird v0.85.0 or later. The account setting needs Management v0.85.0, and its control in the Dashboard ships in the Dashboard release below. Embedded reverse proxy peers run at most permissive.

<img width="888" height="343" alt="image" src="https://github.com/user-attachments/assets/b053e1f2-fbc3-412f-93d7-74fa43b9f941" />

📖 [Post-quantum cryptography](https://docs.netbird.io/client/post-quantum-cryptography) · [#7098](https://github.com/netbirdio/netbird/pull/7098), [dashboard#926](https://github.com/netbirdio/dashboard/pull/926), [dashboard#924](https://github.com/netbirdio/dashboard/pull/924)

## Security

- **A packet could be sealed for the wrong peer on userspace WireGuard clients.** When the device filter dropped a packet, it shifted wireguard-go's TUN read buffers in place, so a packet still queued for encryption could be overwritten by the next one read and sent to another peer. Any dropped packet could trigger it, such as a lookup to the in-memory DNS resolver address, on Linux and Android where reads are batched. [#8441](https://github.com/netbirdio/netbird/pull/8441)
- **Routed IP fragments no longer bypass the peer ACLs in the userspace firewall.** The first fragment of a routed datagram was written to the host stack instead of being forwarded, so the host could deliver it to a local service, for example through the directed broadcast of an attached network, without the peer ACLs being checked. It is now dropped after the route ACL check. [#8457](https://github.com/netbirdio/netbird/pull/8457)
- **IPv6 arriving on an interface without an IPv6 overlay address is now dropped.** The nftables and iptables backends created no IPv6 rules in that case, so IPv6 from peers was left to the host's rules, and on nftables the interface accept in the host's `inet` chains let it through even under a default-drop policy. The IPv6 family now holds a default deny, and resolved IPv6 addresses of DNS routes are no longer added to a peer's allowed IPs on such an interface. [#8454](https://github.com/netbirdio/netbird/pull/8454) · [#8453](https://github.com/netbirdio/netbird/pull/8453)
- **The Windows daemon's named pipe is restricted.** Ordinary clients get read and write access only, without the right to add pipe instances or rewrite the security descriptor. A daemon that can create the protected pipe name no longer falls back to the plain name, and the client checks the owner of any non-protected pipe before sending credentials. See Behavior changes for the upgrade note. [#8871](https://github.com/netbirdio/netbird/pull/8871)
- **The SSH server on Windows requires administrator privileges when an account's user name and SID no longer match**, instead of checking the name alone. [#8867](https://github.com/netbirdio/netbird/pull/8867)
- **A malformed STUN response can no longer crash the client.** In kernel mode, a zero-length XOR-MAPPED-ADDRESS attribute made the UDP mux read past the end of the packet and stop the daemon. The attribute length is now checked before decoding. [#8793](https://github.com/netbirdio/netbird/pull/8793)
- **Signal validates peer keys before they reach the message bus.** Message targets and stream peer IDs must now be a canonical 32-byte public key, and anything else is refused with `InvalidArgument`. [#8857](https://github.com/netbirdio/netbird/pull/8857)
- **The client no longer links `pion/dtls/v2`**, which carries [GO-2026-4479](https://pkg.go.dev/vuln/GO-2026-4479) with no fixed release. The TURN probe moved to `pion/turn/v4`. [#8807](https://github.com/netbirdio/netbird/pull/8807)

## Behavior changes

- **Windows: update the desktop app, CLI and daemon together.** After the named pipe change, an older UI or CLI may fail to connect to a v0.85.0 daemon, because it asks for more access than the pipe now allows. [#8871](https://github.com/netbirdio/netbird/pull/8871)
- **Force relay is a saved profile setting.** It is set with `netbird up --force-relay` and survives a restart. Before, only `NB_FORCE_RELAY` in the daemon environment turned it on. The order is profile, then the environment variable, then MDM, so an MDM value wins. `NB_FORCE_RELAY` now also accepts `1`, `t` and `TRUE`, and an unparseable value is logged and ignored. [#8708](https://github.com/netbirdio/netbird/pull/8708)
- **An unusable MDM value never applies as written.** A security setting with a value the client cannot read is locked to its restrictive value (for example `blockInbound` stays on and `allowServerSSH` stays off), and other settings are treated as unset. A policy source that exists but cannot be read now refuses unprivileged configuration changes until it can be read again. `mtu` is ignored on iOS and tvOS. 📖 [MDM integration](https://docs.netbird.io/client/mdm-integration#a-value-the-client-cannot-use) [#8708](https://github.com/netbirdio/netbird/pull/8708)
- **DNS fails over on EDE 18 (Prohibited).** An upstream that refuses the client with Prohibited no longer ends the query, and the next upstream is asked. The iOS fallback for names no NetBird handler matches now lists Quad9, then Cloudflare and Google, instead of Quad9 alone. [#8805](https://github.com/netbirdio/netbird/pull/8805)
- **The generated SSH client config turns off the client's own authentication methods** (password, keyboard-interactive and public key) in the NetBird `Match` block. They were never used: the local `netbird ssh proxy` authenticates to the peer with an SSO token. [#8661](https://github.com/netbirdio/netbird/pull/8661)

## What's New

### Client

- Fixed the client staying disconnected from Signal after a network outage longer than 30 minutes, until it was restarted, by moving to grpc-go v1.85.0. [#8787](https://github.com/netbirdio/netbird/pull/8787)
- Added MDM keys for the network and SSH settings, force relay, and the desktop app's default language, view and theme, on every desktop platform and in the mobile preference bridge. The desktop app hides each managed setting. [#8708](https://github.com/netbirdio/netbird/pull/8708)
- Refreshed the DNS fallback upstreams after a network change, so names under a match domain no longer time out after a Wi-Fi switch until a restart. [#8771](https://github.com/netbirdio/netbird/pull/8771)
- Moved a DNS upstream that proves bad to the end of its group, so a silent first upstream no longer slows every lookup. [#8813](https://github.com/netbirdio/netbird/pull/8813)
- Fixed DNS routes with more than about eight domains failing to install their nftables set. [#8844](https://github.com/netbirdio/netbird/pull/8844)
- Fixed native `ssh` on Windows skipping the NetBird proxy and asking for a password, by writing the short executable path into the SSH config. [#8018](https://github.com/netbirdio/netbird/pull/8018)
- Locked resources and exit nodes in the desktop app and tray while client routes are turned off, and marked settings that apply only after a reconnect. [#8760](https://github.com/netbirdio/netbird/pull/8760) · [#8761](https://github.com/netbirdio/netbird/pull/8761)
- Fixed the blank VNC tab in the desktop app settings, and the clipped layout of the connection approval prompt. [#8757](https://github.com/netbirdio/netbird/pull/8757) · [#8815](https://github.com/netbirdio/netbird/pull/8815)
- Made the refusal message for a profile with no owner easier to act on, with the claim command and a docs link, and handled a profile name that collides with another profile's ID prefix. 📖 [Profile ownership](https://docs.netbird.io/client/profile-ownership) [#8732](https://github.com/netbirdio/netbird/pull/8732) · [#8811](https://github.com/netbirdio/netbird/pull/8811)
- Installed the desktop app on Linux ARM64 from the install script. A failed UI install there now prints a warning and continues with the CLI only. [#8598](https://github.com/netbirdio/netbird/pull/8598)
- Announced iOS route prefixes once per network map update instead of once per route, which stops the tunnel from flapping while routes are applied. [#7627](https://github.com/netbirdio/netbird/pull/7627)

### Management

- Hid embedded reverse proxy peers from a peer's accessible peers, where they showed as unknown `proxy-…` peers that could not be opened. [#8753](https://github.com/netbirdio/netbird/pull/8753)
- Refreshed a peer's location when the country or city changes for the same IP, for example after a GeoLite database update. [#8828](https://github.com/netbirdio/netbird/pull/8828)
- Advertised the default HTTP/2 max frame size (16 KB) on the Management and Signal h2c listeners, so a reverse proxy in front of them no longer reserves 512 KB per gRPC stream. [#8743](https://github.com/netbirdio/netbird/pull/8743)
- Removed the legacy network map code paths, now that network map components are always on. [#8736](https://github.com/netbirdio/netbird/pull/8736) · [#8820](https://github.com/netbirdio/netbird/pull/8820) · [#8821](https://github.com/netbirdio/netbird/pull/8821) · [#8822](https://github.com/netbirdio/netbird/pull/8822) · [#8823](https://github.com/netbirdio/netbird/pull/8823) · [#8825](https://github.com/netbirdio/netbird/pull/8825)

### Relay and Signal

- Added an extension area to the relay's v2 auth response, so a relay can answer requests a client sends in its auth message. [#8745](https://github.com/netbirdio/netbird/pull/8745)
- Bumped `coder/websocket` to v1.8.15, which removes per-frame allocations and timers on the relay's WebSocket transport. [#8748](https://github.com/netbirdio/netbird/pull/8748)

### Reverse proxy

- Wrote proxy status reports only when they change. [#8525](https://github.com/netbirdio/netbird/pull/8525)
- Exported the agent network access-log flattening, so other code maps an access-log entry the same way Management does. [#8583](https://github.com/netbirdio/netbird/pull/8583)

### Infrastructure and Miscellaneous

- Fixed three flaky client tests, and closed the network map store in Management tests. [#8809](https://github.com/netbirdio/netbird/pull/8809) · [#8806](https://github.com/netbirdio/netbird/pull/8806)
- Used a codespell-safe invalid value in the IdP backfill test. [#8715](https://github.com/netbirdio/netbird/pull/8715)

## Dashboard (v2.101.0)

- **Choose the post-quantum ML-KEM mode** (Off, Permissive or Strict) in the client settings, with a warning for strict mode. The "New" announcement now points to the post-quantum key exchange. [dashboard#926](https://github.com/netbirdio/dashboard/pull/926) · [dashboard#924](https://github.com/netbirdio/dashboard/pull/924)
- **Added an MCP tab** to the settings. [dashboard#916](https://github.com/netbirdio/dashboard/pull/916)
- **Retried browser SSH server detection**, with a retry action when it fails, and bumped the browser client to v0.84.0. [dashboard#919](https://github.com/netbirdio/dashboard/pull/919) · [dashboard#918](https://github.com/netbirdio/dashboard/pull/918)
- **Sized reverse proxy table columns by content** and truncated long domains. [dashboard#921](https://github.com/netbirdio/dashboard/pull/921)
- **Cleared the Generic HTTP body template** when its toggle is turned off. [dashboard#929](https://github.com/netbirdio/dashboard/pull/929)
- **Fixed** the EDR non-compliance tooltip layout and tab bar scrollbars in Safari at fractional zoom, tagged the self-hosted Get a License link with UTM parameters, and bumped `cross-spawn` to 7.1.2. [dashboard#920](https://github.com/netbirdio/dashboard/pull/920) · [dashboard#922](https://github.com/netbirdio/dashboard/pull/922) · [dashboard#923](https://github.com/netbirdio/dashboard/pull/923) · [dashboard#930](https://github.com/netbirdio/dashboard/pull/930)

## New Contributors
* @jakob1379 made their first contribution in [#8018](https://github.com/netbirdio/netbird/pull/8018)

**Full Changelog**: [v0.84.1...v0.85.0](https://github.com/netbirdio/netbird/compare/v0.84.1...v0.85.0)
