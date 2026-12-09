---
title: "Proton VPN kill switch breaks Tailscale: remote tailnet peers time out, only LAN peers answer"
summary: "With the official Proton VPN Linux app connected and kill switch `standard`, Tailscale reaches only LAN peers; remote peers time out and `tailscale netcheck` shows `UDP: false`. The kill switch puts a dead-end default route in the main table, which Tailscale's own packets use. Turn the kill switch off (while disconnected) or disconnect the VPN."
date: 2026-12-09
status: working
verified_at: 2026-12-02
verified_how: "Tested on a Fedora 45 KDE desktop with Tailscale 1.106.4 and the official Proton VPN app from Proton's Fedora repo (GUI 4.20.0, CLI 1.1.2, python3-proton-vpn-api-core 6.3.0): kill switch standard, VPN connected → two LAN peers reachable, three peers on cloud VMs timed out; kill switch off, VPN connected → all five reachable over SSH. Routes read with `ip route` / `ip rule`."
applies_to:
  Proton VPN: "official Linux app (GUI 4.20–4.21, CLI 1.1.x, api-core 6.3.0), kill switch `standard`"
  Tailscale: "1.106.4 (Linux, kernel tun mode)"
  OS: "Fedora 45"
keywords:
  - "proton vpn tailscale not working"
  - "proton vpn kill switch tailscale"
  - "pvpnksintrf0"
  - "tailscale netcheck UDP: false"
  - "tailscale peers unreachable while vpn connected"
  - "protonvpn config set kill-switch"
---

## Symptom

On a Linux machine running both Tailscale and the official Proton VPN app, with the VPN connected and the kill switch set to `standard`:

- Tailnet peers on the same LAN still answer.
- Every other peer (in the test: three cloud VMs) times out.
- `tailscale netcheck` shows `UDP: false` and no DERP latency, as if the machine were offline.

Disconnecting the VPN brings everything back.

## Cause

Tailscale marks its own underlay packets (the WireGuard UDP and DERP traffic that carry the tailnet) with fwmark `0x80000`, and an `ip rule` sends marked packets to the **main** routing table, so they don't loop back into `tailscale0`.

Proton's kill switch adds a dummy interface `pvpnksintrf0` and a default route through it into that same main table, with a lower metric (98) than the real default route. The main table while connected looks like this (gateway addresses and interface names will differ):

```
default via 100.x.y.z dev pvpnksintrf0 metric 98
default via 192.168.1.1 dev eth0 proto dhcp metric 100
```

The kill switch route is a dead end, so Tailscale's own packets to anything outside the LAN go nowhere. LAN peers keep working, consistent with the more specific LAN route (`192.168.1.0/24 dev eth0`) being chosen before any default route. Your normal traffic is fine; only Tailscale's control and data paths are cut.

## Fix

Pick one:

- **Turn the kill switch off.** With it off, Tailscale found direct UDP paths (and DERP) while all other traffic still went through the VPN's `proton0` interface. The setting can only be changed while the VPN is disconnected:
  ```bash
  protonvpn disconnect
  protonvpn config set kill-switch off
  protonvpn connect
  ```
  (GUI: Settings → Kill switch → Off.) Note that the Proton app resets its settings when you sign out.
- **Keep the kill switch and disconnect the VPN** whenever you need remote tailnet peers.

## Verify

```bash
ip route show default        # no pvpnksintrf0 line with the kill switch off
tailscale netcheck | head    # UDP: true, DERP latencies listed
tailscale ping <remote-peer>
```

## Not working

- Untested here: adding your own higher-priority route or `ip rule` for fwmark `0x80000` to bypass the kill switch. Proton recreates its routes on every connect, and such a rule also defeats what the kill switch is for.
- Untested here: the `advanced` (permanent) kill switch, which blocks traffic even while disconnected.
