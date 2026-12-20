# Extract `bridge` from the official .deb — no compile, no GUI

Extract the shipped binary instead of building it. This keeps Proton's signed
binary, avoids the Qt build entirely, and drops ~155 MB of GUI payload.

Verified on v3.27.2 by extracting into an empty directory and running it.

## What you get

| File in `.deb` | Size | Keep? |
|---|---|---|
| `usr/lib/protonmail/bridge/bridge` | 45 MB | **yes — this is the whole headless bridge** |
| `usr/lib/protonmail/bridge/bridge-gui` | 28 MB | no — Qt GUI |
| `usr/lib/protonmail/bridge/proton-bridge` | 13 MB | no — launcher; fatals without `bridge-gui` |
| `usr/lib/protonmail/bridge/lib/` (Qt6, ICU, gtest) | 95 MB | no |
| `usr/lib/protonmail/bridge/qml/` | 16 MB | no |
| `usr/lib/protonmail/bridge/plugins/` | 11 MB | no |

`bridge` is fully self-contained: it does not read `qml/`, `plugins/`, or
`lib/`, and it has no RPATH pointing at them. Running it from an empty
directory works.

## Step 1 — download and verify

```bash
mkdir -p ~/proton-bridge && cd ~/proton-bridge

curl -LO https://proton.me/download/bridge/protonmail-bridge_3.27.2-1_amd64.deb
curl -LO https://proton.me/download/bridge/protonmail-bridge_3.27.2-1_amd64.deb.sig
curl -LO https://github.com/ProtonMail/proton-bridge/releases/download/v3.27.2/bridge_pubkey.gpg

gpg --import bridge_pubkey.gpg
gpg --verify protonmail-bridge_3.27.2-1_amd64.deb.sig \
             protonmail-bridge_3.27.2-1_amd64.deb
# expect: Good signature from "Proton Technologies AG (ProtonMail Bridge developers)
#         <bridge@protonmail.ch>"
```

Do not skip this. You are about to run a binary you never installed through
apt, so the signature is the only provenance you have.

## Step 2 — extract, don't install

```bash
dpkg-deb -x protonmail-bridge_3.27.2-1_amd64.deb extracted
```

`dpkg-deb -x` unpacks to the current directory with no dependency
resolution. **Do not use `dpkg -i`** for this — the package `Depends:` includes
`libxcb-cursor0 libegl1 libopengl0 libpulse-mainloop-glib0 fonts-dejavu`, all of
which exist only for the GUI you are discarding.

## Step 3 — take the one binary

```bash
sudo install -Dm755 extracted/usr/lib/protonmail/bridge/bridge \
                     /usr/local/lib/protonmail/bridge/bridge
```

That is the entire install. Note the two different paths: inside the `.deb` the
binary is `usr/lib/protonmail/bridge/bridge`; we install it to
`/usr/local/lib/protonmail/bridge/bridge`, the conventional place for a file
that did not come from apt. The systemd unit in the other docs uses
`/usr/local/lib/...`, so keep whichever you choose consistent with the
`ExecStart=` line.

## Step 4 — runtime dependencies

`bridge` links 18 shared libraries. On a normal Debian/Ubuntu box only one is
not already present:

```
libsecret-1.so.0   →  apt install libsecret-1-0     # missing on a base system
libfido2.so.1      →  present (libfido2-1)
libcbor.so.0.10    →  present (libcbor0.10)
libglib-2.0.so.0, libgobject-2.0.so.0, libcrypto.so.3,
libudev.so.1, libz.so.1, libzstd.so.1, libpcre2-8.so.0,
libffi.so.8, libcap.so.2, libatomic.so.1, libm/libdl/libpthread/libresolv/libc
```

```bash
sudo apt install libsecret-1-0
ldd /usr/local/lib/protonmail/bridge/bridge | grep "not found"   # must print nothing
```

Confirm before going further — a missing library shows up as
`error while loading shared libraries`.

## Step 5 — one interactive login

The CLI login must run on a real TTY: it opens `/dev/tty` directly, so pipes
and systemd units cannot feed it.

```bash
protonmail-bridge() { /usr/local/lib/protonmail/bridge/bridge "$@"; }
bridge -c
```

At the `>>>` prompt:

```
login
```

Enter your Proton address, account password, and 2FA code. Then:

```
list                          # confirm the account registered
info you@protonmail.com       # prints the bridge password + ports
exit
```

`info` output looks like:

```
IMAP port: 1143
SMTP port: 1025
Password: <32-char bridge password>
```

Copy that password. It is not your Proton password and it is what the mail
client uses.

If you see `Could not load/create vault key  error="could not create keychain: no keychain"`,
you have no keychain configured — the vault will not be encrypted and the
login will not persist. Fix that first (see
[official-bridge-cli.md](official-bridge-cli.md) §A2: `pass` or gnome-keyring).

## Step 6 — run as a service

Use [`systemd/protonmail-bridge.service`](../systemd/protonmail-bridge.service),
with one change: its `ExecStart` points at the `.deb` path. Point it at where
you installed:

```ini
ExecStart=/usr/local/lib/protonmail/bridge/bridge -n
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now protonmail-bridge
journalctl -u protonmail-bridge -f
```

## Step 7 — sanity check

```bash
ss -ltnp | grep -E ':(1025|1143)\b'     # should be loopback listeners

printf 'a1 LOGIN you@protonmail.com BRIDGEPASSWORD\r\na2 LIST "" "*"\r\na3 LOGOUT\r\n' \
  | nc 127.0.0.1 1143
```

Mail client settings: IMAP `127.0.0.1:1143`, SMTP `127.0.0.1:1025`, STARTTLS,
username = Proton address, password = bridge password.

## Updating

This is the one thing you own now. `apt upgrade` will not touch it, because
nothing is registered as installed. To update:

```bash
# new version number from https://proton.me/mail/bridge
curl -LO https://proton.me/download/bridge/protonmail-bridge_<NEW>_amd64.deb
gpg --verify protonmail-bridge_<NEW>_amd64.deb.sig protonmail-bridge_<NEW>_amd64.deb
dpkg-deb -x protonmail-bridge_<NEW>_amd64.deb extracted-new
sudo systemctl stop protonmail-bridge
sudo install -Dm755 extracted-new/usr/lib/protonmail/bridge/bridge \
                     /usr/local/lib/protonmail/bridge/bridge
sudo systemctl start protonmail-bridge
```

Your accounts, vault and cache live under `~/.config/protonmail/bridge-v3` and
`~/.local/share/protonmail/bridge-v3` — not inside the binary path — so they
survive the swap.

## Why not just `dpkg -i`

It would install the package properly and `apt upgrade` would keep it current.
The cost is pulling the GUI dependency chain (`libxcb-cursor0`, `libegl1`,
`libopengl0`, `libpulse-mainloop-glib0`, `fonts-dejavu`) and 155 MB of files you
never execute. Neither approach needs `bridge-gui` at runtime for CLI mode.

Tradeoff in one line: `dpkg -i` buys you automatic updates and costs you the
Qt dependency tree; `dpkg-deb -x` costs you manual updates and buys you a 45 MB
install with no GUI packages.
