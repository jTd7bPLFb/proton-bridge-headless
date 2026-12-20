# Headless ProtonMail IMAP/SMTP bridge — working recipes

Verified against the real artifacts on 2026-12-16:

| Thing | Value |
|---|---|
| Proton Mail Bridge (official) | `3.27.2`, release 2026-11-06 |
| `.deb` direct | `https://proton.me/download/bridge/protonmail-bridge_3.27.2-1_amd64.deb` |
| `.deb` GitHub | `https://github.com/ProtonMail/proton-bridge/releases/download/v3.27.2/protonmail-bridge_3.27.2-1_amd64.deb` |
| hydroxide | `v0.2.33` (Codeberg, 2026-10-25); GitHub mirror stops at `v0.2.32` |

Two paths, both legitimate on a paid Proton plan:

- **A — official Bridge in CLI mode.** Proton's binary, GPLv3, full IMAP+SMTP with
  PGP/MIME handling and IDLE. Needs a `secret-service` or `pass` keychain.
- **B — hydroxide.** Third-party (MIT), server-first by design, no GUI, no
  keychain daemon, no Qt. No `.deb`; it is a Go program.

Pick A if you rank correctness of PGP/MIME and attachment handling highest.
Pick B if you want the smallest headless footprint and can live with
"casually maintained" and a README that says IMAP support is work-in-progress.

---

## A. Official Bridge, headless

### What actually happens without a password manager (tested)

Running `bridge -c -n` with no keychain available gives, in order:

```
WARN  Failed to add test credentials to keychain   error="failed to open dbus connection..."
WARN  Failed to get test credentials from keychain  helper="*pass.Pass"
ERRO  Could not load/create vault key   error="could not create keychain: no keychain"
WARN  The vault key could not be retrieved; the vault will not be encrypted
Proton Mail Bridge is not able to detect a supported password manager
(secret-service or pass). Please install and set up a supported password manager
```

The CLI still starts and accepts commands — but the vault is left **unencrypted**
and `login` cannot persist. So the keychain is not optional for a service that
survives reboots.

### A1. Install

```bash
# verify the signature first — Proton ships .sig per artifact
wget https://proton.me/download/bridge/protonmail-bridge_3.27.2-1_amd64.deb
wget https://proton.me/download/bridge/protonmail-bridge_3.27.2-1_amd64.deb.sig
wget https://github.com/ProtonMail/proton-bridge/releases/download/v3.27.2/bridge_pubkey.gpg
gpg --import bridge_pubkey.gpg
gpg --verify protonmail-bridge_3.27.2-1_amd64.deb.sig protonmail-bridge_3.27.2-1_amd64.deb
# expect: Good signature from "Proton Technologies AG (ProtonMail Bridge developers) <bridge@protonmail.ch>"

sudo apt install ./protonmail-bridge_3.27.2-1_amd64.deb
```

Debian deps pulled in by the package: `libxcb-cursor0 libegl1 libopengl0 libc6
libsecret-1-0 libglib2.0-0 libstdc++6 libgcc1 libpulse-mainloop-glib0
fonts-dejavu libfido2-1`. That is the whole reason people say the `.deb` is
"GUI-heavy" — the binary itself (`bridge`) links only `libsecret-1`, `libfido2`,
`libgobject`, `libglib`, `libcrypto`, `libudev`, plus libc. The Qt stack is only
for `bridge-gui`, which you never launch in CLI mode.

### A2. Keychain: pick one

**Option 1 — gnome-keyring + libsecret (needs a D-Bus session):**

```bash
sudo apt install gnome-keyring dbus-x11

# one-time unlock so the secret service exists at boot
# create a passwordless keyring for the bridge user (systemd-friendly)
mkdir -p ~/.local/share/keyrings
printf '%s' 'bridge-keyring-pass' | gnome-keyring-daemon --unlock
```

**Option 2 — `pass` (no daemon, better for a server):**

```bash
sudo apt install --no-install-recommends pass gnupg
gpg --batch --generate-key <<'EOF'
%no-protection
Key-Type: eddsa
Key-Curve: ed25519
Name-Real: bridge-keyring
Name-Email: bridge@localhost
Expire-Date: 0
%commit
EOF
KEYID=$(gpg --list-secret-keys --with-colons | awk -F: '/^fpr:/ {print $10; exit}')
pass init "$KEYID"
```

**Use `--no-install-recommends`.** Plain `apt install pass` pulls 120 packages /
349 MB on trixie — X11, mesa, LLVM, the whole perl LWP stack, `qrencode`,
`wl-clipboard`, `xclip`, `zutty`. None of that is a dependency: `pass`
*Recommends* clipboard and QR helpers, and those drag the X stack in.
`--no-install-recommends` installs exactly `pass` (128 KB) + `tree` (129 KB).
The only hard deps are `gnupg` and `tree`, and `gnupg` is usually already
there.

**Also: the ed25519 primary key alone is not enough.** gpg refuses to encrypt
to a signing-only key (`gpg: ... Unusable public key`), and `pass` encrypts to
it. With the batch `--generate-key` form above, a default encryption subkey is
created, so it works. If you generate with `--quick-generate-key` instead, you
must add the subkey explicitly:

```bash
gpg --batch --pinentry-mode loopback --quick-generate-key \
    "bridge-keyring <bridge@localhost>" ed25519 sign 0
gpg --batch --pinentry-mode loopback --quick-add-key "$KEYID" cv25519 encrypt 0
```

(That form is what you want if the key is to have a passphrase — `--generate-key`
with `%no-protection` cannot. `--passwd` will not help: it refuses in batch
mode with "Sorry, we are in batchmode - can't get input".)

**What you see if you forgot the subkey** — bridge starts, then:

```
WARN  Failed to add test credentials to keychain  error="exit status 1: gpg:
ECEAD2DE6C6D41E6DAA1DA8D921F942E78A66AED: skipped: Unusable public key
gpg: [stdin]: encryption failed: Unusable public key
Password encryption aborted." helper="*pass.Pass"
WARN  Captured message  message="Could not load/create vault key"
```

Note the helper is now `*pass.Pass` (not `*keychain.SecretServiceDBusHelper`) —
so `pass` was found; the problem is the key. Fix in place, without recreating
the store (the key id does not change and `pass init` stays valid):

```bash
KEYID=ECEAD2DE6C6D41E6DAA1DA8D921F942E78A66AED
gpg --batch --quick-add-key "$KEYID" cv25519 encrypt 0
# verify: an 'e' in the capabilities column of the sub line
gpg --list-keys --with-colons "$KEYID" | grep -E '^(pub|sub)'
# pub:u:255:22:...:...:::scESC:::::ed25519:::0:
# sub:u:255:18:...:...::::::e:::::cv25519::0:      <- this is what pass needs
```

Caps legend: `s`ign, `c`ertify, `e`ncrypt, `a`uthenticate. A key with only
`sc`/`scSCA` cannot be encrypted to.

**Also check the user.** The failure above came from a bridge run as **root**
(`/root/.gnupg`, `HOME=/root`). Under systemd the unit in this repo runs as
`User=bridgeuser` with `HOME=/home/bridgeuser` — that user needs its own GPG
key and pass store. Root's key in `/root/.gnupg` is not visible to it. Decide
the user before creating the store; the vault, the keyring and the GPG key
must all live under the same `$HOME` as the process that writes them.

Bridge shells out to `pass` and honours `PASSWORD_STORE_DIR`. `pass` must be
usable **non-interactively** — i.e. the GPG key must have no passphrase, or
`gpg-agent` must be pre-unlocked with a cached passphrase. There is no
`--passphrase-fd` path here.

Security tradeoff, stated plainly: a passwordless key here protects the Bridge's
**vault key** (which decrypts your Proton credentials at rest), not your Proton
password. If someone can read that GPG key they can read the vault. Put it on a
host you control, `chmod 700 ~/.password-store`, and do not reuse the key for
anything else.

### A3. Log in once, interactively

Bridge's CLI is a prompt-based REPL. There is no `--username`/`--password` flag.

```bash
protonmail-bridge -c -n
```

At the prompt, type `login`. It reads the username and password from the
terminal (it opens `/dev/tty`, so this must be a real TTY — **not** a pipe, not a
systemd unit). Enter your Proton address, your account password, then the 2FA
code if you have 2FA. Then:

```
list                 # confirm the account is registered
info you@protonmail.com
```

`info` prints the generated **bridge password** plus the IMAP/SMTP host and
ports. Copy the bridge password — you need it in your mail client, and it is not
your Proton password. `exit` to leave the CLI.

### A4. Run it as a service

The service must not be interactive but must not die on `SIGHUP` either. Two
workable shapes.

**Shape 1 — reattach to an existing login (preferred):**

`bridge -c -n` starts the whole IMAP/SMTP stack itself; `-n` means "don't prompt,
just serve what was already registered". After A3 it needs no TTY.

`~/.config/systemd/user/protonmail-bridge.service`:

```ini
[Unit]
Description=Proton Mail Bridge (headless)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/lib/protonmail/bridge/bridge -n
# the GUI launcher is skipped entirely; this is the CLI binary
Restart=on-failure
RestartSec=5
Environment=HOME=%h
# keep log noise out of the journal; see below

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now protonmail-bridge.service
loginctl enable-linger $USER     # so it starts at boot without a login
journalctl --user -u protonmail-bridge -f
```

**Shape 2 — system service** (runs as root, as most simple hosts do):

```ini
# /etc/systemd/system/protonmail-bridge.service
[Unit]
Description=Proton Mail Bridge (headless)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
Environment=HOME=/root
ExecStart=/usr/local/lib/protonmail/bridge/bridge -n
Restart=on-failure
RestartSec=5
# No User=/Group= -> root. The vault, the keyring and the GPG key must all
# live under the same $HOME as the process: /root/.config/protonmail,
# /root/.local/share/protonmail, /root/.gnupg, /root/.password-store.
# To run unprivileged instead, add User=bridgeuser, Group=bridgeuser and
# Environment=HOME=/home/bridgeuser - and create that user's own GPG key and
# pass store; root's are not visible there.
NoNewPrivileges=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

Do **not** set `ProtectHome=yes` — Bridge puts its vault, DB, and cache under
`$HOME`. Do not set `PrivateDevices=yes` either if you use FIDO2; it needs
`/dev/hidraw*`.

**Running as root is fine.** bridge has no check against it, and a host where
the other services already run as root is simpler with one rule: the vault,
the keyring and the GPG key must all be under the **same `$HOME` as the
process that writes them**. Running the bridge as root once (from a shell:
`HOME=/root`) and later under a `User=bridgeuser` unit gives the unit a fresh
empty store and an "unencrypted vault" warning — the state is in `/root`, the
unit looks in `/home/bridgeuser`.

For a root unit, drop `User=`/`Group=` and set `Environment=HOME=/root`;
`/root/.gnupg` and `/root/.password-store` are then picked up by default
(`GNUPGHOME`/`PASSWORD_STORE_DIR` need not be set at all).
There is no `KEYRING_BACKEND` env var in 3.27.2 — the keychain helper is
chosen automatically (secret-service if a D-Bus session with an unlocked
keyring exists, else pass).

### A5. Client settings (official Bridge)

From `info <account>`:

| Setting | Value |
|---|---|
| IMAP host | `127.0.0.1` |
| IMAP port | `1143` |
| IMAP security | STARTTLS (Bridge installs its own self-signed cert) |
| SMTP host | `127.0.0.1` |
| SMTP port | `1025` |
| SMTP security | STARTTLS |
| Username | your Proton address |
| Password | **the bridge password from `info`** |

Ports are configurable per account: `Set IMAP port` / `Set SMTP port` from the
CLI, or via the `change` command. `cert` manages the TLS cert if a client
refuses the self-signed one.

Because the Bridge is a local loopback listener, **do not port-forward it**.
If the mail client is on another machine, expose it over SSH or WireGuard, e.g.:

```bash
ssh -N -L 1143:127.0.0.1:1143 -L 1025:127.0.0.1:1025 you@server
```

### A6. What will bite you

- **The `unleash`/version-check noise.** Every start logs
  `Get "https://proton.me/download/bridge/linux/x86/v1/version.json": context canceled`
  and `Failed to get flags from server`. This is harmless: the telemetry/feature
  fetch is fire-and-forget and cancels when the process exits. Ignore it.
- **`login` needs a TTY.** `hydroxide` has `HYDROXIDE_BRIDGE_PASS` for
  this; Bridge does not. Do the login once by hand, or `script -c`, never a
  plain pipe.
- **Password manager is mandatory** for a persistent vault. `pass` works; a
  gnome-keyring without an unlocked session does not.
- **Updates.** `updates auto on` can replace the binary under a running
  service. For a server, set `updates auto off` and upgrade deliberately.
- **Bridge drops the connection on sleep** — irrelevant on a server, but if a
  client shows "IMAP disconnected" after idle, look at `log-dir` / `debug`.

---

## B. hydroxide

hydroxide is a single Go binary, no Qt, no keychain, no D-Bus. Its README is
explicit that it is for "power users only, designed to run on a server" and that
IMAP support is "work-in-progress. Here be dragons."

### B1. Build

Go 1.24+ is enough; the module currently requests a newer toolchain and Go will
download it automatically.

```bash
sudo apt install git golang-go
git clone https://codeberg.org/emersion/hydroxide.git
cd hydroxide
go build -o /usr/local/bin/hydroxide ./cmd/hydroxide
```

Pin a tag for reproducibility: `git checkout v0.2.33`. GitHub's mirror
(`github.com/emersion/hydroxide`) lags; the project migrated to Codeberg.

### B2. Authenticate

```bash
hydroxide auth you@protonmail.com
```

It prompts `Password:` — **this reads from `/dev/tty`**, so it fails in a pipe
with `open /dev/tty: no such device or address`. Run it in a real terminal or
under `script -c`. After 2FA it prints a **bridge password** once and stores
your Proton credentials encrypted with it in
`$XDG_CONFIG_HOME/hydroxide/auth.json` (mode 0600). The bridge password is not
stored anywhere — write it down, or you re-auth.

### B3. Run

```bash
hydroxide serve          # all three servers
hydroxide imap           # IMAP only
hydroxide smtp           # SMTP only
hydroxide carddav        # CardDAV only
```

Defaults: SMTP `127.0.0.1:1025`, IMAP `127.0.0.1:1143`, CardDAV `127.0.0.1:8080`.
Unlike Bridge, nothing is STARTTLS by default — the README says IMAP "only
supports unencrypted local connections". Either keep it loopback-only, or pass
a cert:

```bash
hydroxide -tls-cert /etc/ssl/bridge.crt -tls-key /etc/ssl/bridge.key serve
```

Useful flags, all verified in `cmd/hydroxide/main.go`:

```
-debug                    enable debug logs
-smtp-host / -smtp-port   default 127.0.0.1:1025
-imap-host / -imap-port   default 127.0.0.1:1143
-carddav-host / -port     default 127.0.0.1:8080
-tls-cert / -tls-key      also enables TLS on IMAP and SMTP
-disable-imap | -disable-smtp | -disable-carddav
```

State lives in `os.UserConfigDir()/hydroxide/`, i.e.
`$XDG_CONFIG_HOME/hydroxide` (falls back to `~/.config/hydroxide`). Back up
`auth.json` — losing it means re-authenticating.

### B4. systemd unit

`/etc/systemd/system/hydroxide.service`:

```ini
[Unit]
Description=hydroxide — ProtonMail IMAP/SMTP bridge
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
Environment=HOME=/root
Environment=XDG_CONFIG_HOME=/root/.config
Environment=HYDROXIDE_BRIDGE_PASS_FILE=/dev/null
ExecStart=/usr/local/bin/hydroxide -debug serve
Restart=always
RestartSec=5
# harden: hydroxide needs nothing but its config dir and outbound HTTPS
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ReadWritePaths=/root/.config/hydroxide
ProtectKernelTunables=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
RestrictNamespaces=yes
LockPersonality=yes

[Install]
WantedBy=multi-user.target
```

`-debug` prints IMAP/SMTP protocol traffic to stdout **including decrypted
message bodies** — leave it on only while debugging, otherwise drop it.

### B5. Client settings (hydroxide)

| Setting | Value |
|---|---|
| IMAP host | `127.0.0.1`, port `1143`, security **none** (or TLS if you passed a cert) |
| SMTP host | `127.0.0.1`, port `1025`, security none / STARTTLS |
| Username | your Proton address |
| Password | the hydroxide bridge password from `auth` |

### B6. hydroxide caveats, stated plainly

- Third-party. It talks to Proton's private API. When Proton changes that API,
  hydroxide breaks until upstream fixes it. Bridge is Proton's own client, so it
  does not have that failure mode.
- README: IMAP is WIP. Expect rough edges on folders/labels/IDLE.
- "Casually maintained" — the project labels itself that way. Latest tag
  v0.2.33 (2026-10-25) is recent, but there is no SLA.
- No PGP/MIME parallel; hydroxide decrypts on the server side of the bridge and
  re-emits plaintext over loopback, same as Bridge, but its MIME handling is less
  battle-tested.
- CardDAV needs an HTTPS reverse proxy in front of it; it is not meant to be
  exposed directly.

---

## C. Which one

| | Official Bridge | hydroxide |
|---|---|---|
| Maintained by | Proton AG | one volunteer (`emersion`) |
| Server-first | no, GUI app with a CLI mode | yes, by design |
| Keychain requirement | yes (`pass` or secret-service) | no |
| Qt deps | yes (package pulls them, binary does not need them) | no |
| Default TLS | STARTTLS via self-signed cert | none (opt-in) |
| IMAP maturity | production | "work-in-progress, here be dragons" |
| Config to hand-carry | bridge password from `info` | bridge password from `auth` |
| Extra useful modes | `sendmail` not present | `sendmail`, `export-messages`, `import-messages` |

On a paid plan, the default answer should be **A**. Reach for **B** when the
absence of a keychain/D-Bus/Qt is the binding constraint (containers, minimal
VMs, CI), and accept that it is a third-party client against a private API.

---

## D. Quick sanity checks before you call it done

```bash
# IMAP banner
printf 'a1 LOGIN you@protonmail.com BRIDGEPASS\r\na2 LIST "" "*"\r\na3 LOGOUT\r\n' \
  | nc 127.0.0.1 1143

# SMTP EHLO
printf 'EHLO test\r\nQUIT\r\n' | nc 127.0.0.1 1025

# confirm only loopback is listening
ss -ltnp | grep -E ':(1025|1143|8080)\b'
```

Exact `info` output on 3.27.2 prints `IMAP port: %d`, `SMTP port: %d` and the
bridge password; copy the password from there, not from your Proton login.
