# FlashView

**Universal remote desktop. Open. Self-hostable. Cross-platform.**

FlashView is a remote-desktop product for individuals and companies. Install
it on any device you own, share an ID + password, and connect from anywhere.
Screen sharing, remote control, file transfer, and remote terminal — all in
one app. Runs on Windows, macOS, Linux, Android, and iOS.

> FlashView is built on top of [RustDesk](https://github.com/rustdesk/rustdesk)
> (AGPL-3.0). All upstream credit and license terms are preserved — see
> `LICENCE` and `docs/SECURITY.md`.

## What you can do

- See and control another device's screen with low-latency video
- Transfer files in either direction
- Open a remote terminal/shell
- Connect peer-to-peer; relay falls back automatically when NAT-blocked
- Use your own self-hosted relay/signaling servers, or the public ones
- View-only mode, password protection, and per-session permissions

## How it works

```
┌──────────────┐         ┌─────────────────┐         ┌──────────────┐
│   Operator   │ ──────► │  Rendezvous /   │ ◄────── │  Controlled  │
│   (host)     │         │  Relay Server   │         │   device     │
└──────────────┘         └─────────────────┘         └──────────────┘
                            (signaling +
                          optional fallback
                              relay)
```

1. Both devices install FlashView.
2. Each device gets a unique 9-digit **ID**.
3. The controlled device shows the operator a one-time password.
4. The operator types the ID + password and connects.
5. The controlled device sees a persistent on-screen indicator while connected.

By default the apps connect through the public RustDesk rendezvous/relay
servers (free, rate-limited). To run your own infrastructure, see
[`BUILD.md`](./BUILD.md#self-hosting).

## Building

This repository is the **source code** for FlashView. The desktop and mobile
apps must be compiled on a machine with the right native toolchain
(Rust + Flutter + platform SDKs). See [`BUILD.md`](./BUILD.md) for full
instructions per platform.

| Platform | Output           | Toolchain                              |
| -------- | ---------------- | -------------------------------------- |
| Windows  | `flashview.exe`  | Rust + Flutter + Visual Studio + vcpkg |
| macOS    | `FlashView.app`  | Rust + Flutter + Xcode                 |
| Linux    | `flashview` AppImage / .deb | Rust + Flutter + GTK headers   |
| Android  | `flashview.apk`  | Rust + Flutter + Android NDK           |
| iOS      | `FlashView.ipa`  | Rust + Flutter + Xcode + Apple Dev acct |

## Branding

This repo is a brand fork. To take it further (icons, more strings,
self-hosted IDs), follow [`BRANDING.md`](./BRANDING.md).

## License

AGPL-3.0 (inherited from RustDesk). Commercial users should review the AGPL
terms — network use counts as distribution. See `LICENCE`.
