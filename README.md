# Proton Mail Bridge, headless

Getting IMAP/SMTP access to a Proton Mail account on a Linux server that has no
desktop session — without the Qt GUI, without a keychain daemon if you can
avoid it, and without compiling if you don't want to.

Everything here was verified against **Bridge 3.27.2** (released 2026-11-06)
on Debian 13 (trixie), x86_64. Where something is an opinion rather than a
test result, it says so.

## Pick your path

| | What it is | Start here |
|---|---|---|
| **A** | Official Proton Bridge in CLI mode. Proton's own binary, GPLv3. | [docs/official-bridge-cli.md](docs/official-bridge-cli.md) |
| **B** | hydroxide — third-party, open-source, server-first bridge. MIT. | [docs/official-bridge-cli.md](docs/official-bridge-cli.md#b-hydroxide) |
| **C** | Extract the shipped binary out of the `.deb`. No compile, no GUI. | [docs/extract-the-deb.md](docs/extract-the-deb.md) |
| **D** | Build from source with `make build-nogui`. | [docs/build-from-source.md](docs/build-from-source.md) |

A and B are the two *implementations*. C and D are two ways to *obtain* the
implementation from A. The practical combinations are:

- **A + C** — official binary, 45 MB, one file, no Qt on the box. What most
  people actually want.
- **A + D** — same binary built yourself; more steps, no advantage unless you
  are auditing or patching.
- **B** — when the keychain requirement or Qt dependency tree is the blocker
  (containers, CI, minimal VM), at the cost of trusting a
  third-party client against Proton's private API.

## The decision that actually matters

`libsecret` (or the `pass` password store) is **mandatory** for the official
Bridge, GUI or not. With no keychain it still starts, but logs:

```
ERRO  Could not load/create vault key   error="could not create keychain: no keychain"
WARN  The vault key could not be retrieved; the vault will not be encrypted
```

and nothing persists across restarts. `build-nogui` and `.deb`-extraction both
leave `libsecret-1.so.0` as a hard dynamic dependency. If your host cannot have
a keychain, use hydroxide — there is no way around it for the official client.

## Files

```
docs/official-bridge-cli.md   official Bridge CLI setup + hydroxide comparison
docs/extract-the-deb.md       take bridge (45 MB) out of the .deb, skip 155 MB of GUI
docs/build-from-source.md     make build-nogui, verified dependency chain
docs/network-access.md        listener is compiled-in 127.0.0.1; tunnels, proxies, patch+rebuild
docs/multiple-accounts.md     several Proton accounts in one bridge; combined vs split addresses
systemd/protonmail-bridge.service   unit for the official Bridge
systemd/hydroxide.service           unit for hydroxide
```

## Ports and client settings

Official Bridge defaults: IMAP `127.0.0.1:1143`, SMTP `127.0.0.1:1025`, both
STARTTLS with Bridge's own self-signed certificate. Username is your Proton
address; the password is the **bridge password** that `info <account>` prints,
not your Proton login password.

hydroxide defaults: same ports, same username, no TLS unless you pass
`-tls-cert`/`-tls-key`. Password is the one hydroxide prints on `auth`.

Both bind to loopback only. Do not port-forward them — tunnel (`ssh -L` or
WireGuard) if the mail client is on another host. The official Bridge's
listener address is compiled in, not a flag: see
[docs/network-access.md](docs/network-access.md) for the tunnel, `socat`/nginx
`stream`, and one-line-patch-and-rebuild options.

If the consumer runs in Docker (Chatwoot, for example), it reaches the host
through the gateway IP of the network that container is on — for a compose
project that is the project network's gateway (`chatwoot_default` ->
`172.18.0.1`), not `docker0`'s `172.17.0.1`. socat bound to that address is
enough. See
[docs/network-access.md](docs/network-access.md#option-2b--reach-it-from-a-docker-container-eg-chatwoot).


## Version note

The version-specific facts in these docs (ports, `info` output, dependency
list, file sizes) are for **3.27.2**. Proton ships frequently; check the
release page before assuming a path still matches:

- DEB / signatures: https://proton.me/mail/bridge
- Release notes: https://github.com/ProtonMail/proton-bridge/releases
- hydroxide: https://codeberg.org/emersion/hydroxide (GitHub mirror lags)

## Licence

MIT — see [LICENSE](LICENSE).
Proton Mail Bridge itself is GPLv3 and is not redistributed here.
