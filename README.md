# Ntfyr — fuzzyupdates fork

> This is a public fork of [tobagin/Ntfyr](https://github.com/tobagin/Ntfyr), a native
> [ntfy](https://ntfy.sh) desktop client written in Rust with GTK4 and libadwaita.
>
> The original, fully supported app with regular releases lives upstream — including a
> [Flathub build](https://flathub.org/en/apps/io.github.tobagin.Ntfyr). Use upstream
> unless you specifically want the patches listed below.

**Why this fork exists:** we run ntfy as the notification backbone of a home lab and need
the desktop client to be rock-solid as an *always-on background listener* on **KDE Plasma
(Kubuntu)**. The changes we make here are small, isolated reliability fixes that upstream
can merge — this fork is intended to be short-lived per patch, not a divergent product.

## What's different here

Patches live on topic branches until they are merged upstream or into `main`:

| Branch | Change | Status |
|---|---|---|
| `main` | Upstream `v0.9.1` (`676d170`) + this README | — |
| `patch-ci` | GitHub Actions: `cargo test -p ntfy-daemon` (with an ephemeral self-hosted ntfy server) + full Flatpak build with meson tests on every push | active |
| `patch-stream-idle` | Reconnect when an established stream goes silent: a half-open connection (dropped NAT state, dead upstream behind a buffering proxy) used to hang the listener forever with no message, no keepalive, and no EOF; now a configurable inactivity timeout (default 100 s ≈ two missed keepalives) forces the existing reconnect/backoff path. Ships with a regression test using a raw-TCP mock server | in CI |
| planned | Notification click-through / action activation wiring (portal `ActionInvoked`) | spec'd |

All fork patches aim to stay upstreamable; see [Upstream](#upstream).

## Features (upstream)

- Native Rust + GTK4/libadwaita client for ntfy.sh and self-hosted servers
- End-to-end encryption, PIN app locking, attachments, markdown rendering
- Background service via XDG portals; system tray with unread status
- Multiple servers, unified inbox, action buttons, `ntfy://` deep links
- No telemetry; history and configuration stay local

Full history in [CHANGELOG.md](CHANGELOG.md).

## Installing this fork

There are no published binaries yet. Build the development Flatpak locally (needs
`flatpak`, `flatpak-builder`, and the Flathub remote):

```bash
git clone https://github.com/fuzzyupdates/Ntfyr.git
cd Ntfyr
./build.sh --dev          # installs io.github.tobagin.Ntfyr.Devel
```

The CI workflow on this repository also uploads a built `.flatpak` bundle for every push
to a `patch-*` branch (Actions tab → the run → `ntfyr-development.flatpak`).

**Target environment:** Kubuntu / KDE Plasma. KDE provides the StatusNotifier D-Bus
interface the tray uses natively; GNOME users should default to upstream.

## Development

- `cargo test -p ntfy-daemon` — the GTK-free daemon crate; most logic tests run on any
  Linux box. `ntfy::tests::test_subscribe_and_publish` expects a local ntfy server on
  `http://localhost:8000` (CI starts an ephemeral one automatically).
- The full GUI crate needs GTK ≥ 4.16 and libadwaita ≥ 1.8; easiest is the Flatpak SDK
  path (`./build.sh --dev`).
- Fork-specific CI lives in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Upstream

Fork policy: fix locally, verify in CI, then offer the patch back to
[@tobagin](https://github.com/tobagin) — upstream is responsive and merges external PRs.
Bugs in unpatched areas belong upstream, not here.

## License

GPL-3.0-or-later, same as upstream; see [LICENSE](LICENSE). Upstream author:
[tobagin](https://github.com/tobagin/Ntfyr).

## Acknowledgments

- **binwiederhier** for [ntfy](https://ntfy.sh)
- **tobagin** for Ntfyr
- **GNOME** for GTK4/libadwaita and **KDE** for the portal/tray plumbing this fork leans on
