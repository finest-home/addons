# Coturn

TURN/STUN server for WebRTC (e.g. remote camera relay).

## Options

| Option | Description |
|--------|-------------|
| `username` / `password` | TURN long-term credentials |
| `realm` | TURN realm (fallback when `turn_domain` is unset) |
| `listening_ip` | Local IP Coturn binds / relays on |
| `external_ip` | Public IP announced to clients |
| `min_port` / `max_port` | UDP relay port range |
| `use_tls` | Also listen for TURNS on `tls_listening_port` |
| `tls_listening_port` | Direct TURNS port (default `5349`) |
| `turn_domain` | The `t-<core>.ui.nestfi.rs` SAN; used as realm when set |
| `cert_file` / `key_file` | PEMs under `/ssl` when `use_tls` is true |

Uses `host_network: true` so UDP relay ports work on the host.

`boot: manual` by default — the integration turns this add-on on/off (start/stop,
`boot=auto`/`manual`) based on the WebRTC panel's "Enable TURN relay" toggle. It is not
meant to be started by hand in normal operation.

## Who the relay reaches

A camera view needs the relay to reach one peer: go2rtc on this appliance. Since
1.1.6 Coturn refuses every other peer address:

- With `listening_ip` set (the integration always sets it), every IPv4 and IPv6
  peer is denied except `listening_ip` itself.
- With `listening_ip` empty, private, link-local and carrier-grade NAT ranges are
  denied and a warning is logged.
- TCP relaying (RFC 6062) is off; WebRTC never uses it. Clients still reach Coturn
  over UDP, TCP or TLS.
- At most 256 allocations are open at once, for the user and in total.

The credentials are one long-lived username and password shared by every device
the integration hands them to, so the peer restriction is what keeps a leaked or
former member's copy from using the relay to reach the home network.

## TURNS on 443

Coturn itself only listens on 3478 and `tls_listening_port` (5349). TURNS-over-443 is
served by the **Traefik** add-on, which SNI-passthroughs connections for the `t-<core>`
hostname straight to this add-on's `tls_listening_port` — coturn does not bind host port
443 directly. See the Traefik add-on's docs.

## Certificates

`use_tls` requires `/ssl/<cert_file>` and `/ssl/<key_file>` to exist and cover the
`turn_domain` SAN. These are written by the Traefik add-on's `certdump` service, not by
coturn. If they are missing when `use_tls` is set, this add-on logs a warning and starts
without TLS rather than crash-looping — it will pick up TLS on its next restart once the
cert appears (`certdump` also triggers that restart automatically).

For HTTPS access to Home Assistant, install the **Traefik** add-on from the same repository.
