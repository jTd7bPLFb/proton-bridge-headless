# Building Proton Mail Bridge without the GUI

Yes — Proton ships a `build-nogui` target. Verified by actually compiling
v3.27.2 from source on Debian trixie.

## What `build-nogui` produces

`make build-nogui` builds **two** binaries, and neither links Qt:

| Binary | Size (built) | Links Qt/xcb/GL? |
|---|---|---|
| `bridge` (the IMAP/SMTP engine) | ~44 MB, unstripped | no |
| `proton-bridge` (the launcher) | ~13.5 MB | no |

`ldd bridge` gives 17 shared libraries, the same set as the shipped `.deb`
binary: `libfido2`, `libsecret-1`, `libgobject-2.0`, `libglib-2.0`,
`libcbor`, `libcrypto`, `libudev`, `libz`, `libffi`, `libatomic`, `libpcre2-8`,
`libzstd`, `libcap`, plus libc. Zero Qt, zero xcb, zero GL/EGL.

The GUI (`bridge-gui`) only exists if you run `make build`, which shells out to
`internal/frontend/bridge-gui/bridge-gui/build.sh` and needs cmake, ninja,
Qt 6.8.2, and Mesa OpenGL dev files. `build-nogui` skips that completely.

## Prerequisites (Linux)

BUILDS.md lists, for the nogui build: Go, make, gcc, pkg-config, libglvnd and
libsecret *development* files, plus libfido2 (the Makefile passes
`-lfido2 -lcbor -lssl -lcrypto` as `CGO_LDFLAGS` on Linux).

Verified working dependency set on Debian trixie:

```bash
sudo apt install \
  build-essential golang-go \
  pkg-config \
  libsecret-1-dev libglib2.0-dev \
  libfido2-dev libcbor-dev \
  libssl-dev
```

Notes from the actual build:

- `go.mod` declares `go 1.26.1` / `toolchain go1.26.7`. A Debian
  `golang-go` (1.24) will make Go download the newer toolchain by itself —
  this worked fine, it just adds a download step.
- `libglvnd` is only needed for the GUI path; `build-nogui` never touches it.
- `pkg-config` is mandatory. Without it the build dies on
  `github.com/docker/docker-credential-helpers/secretservice: exec: "pkg-config": executable file not found`
  and the same for `go-libfido2`.

## Build

```bash
git clone https://github.com/ProtonMail/proton-bridge.git
cd proton-bridge
git checkout v3.27.2                 # pin; do not build master
make build-nogui
```

Output lands in the repo root: `./bridge` and `./proton-bridge`.

Optional but recommended, to stamp real version metadata instead of
`3.27.2+git` / `NOREPO`:

```bash
make build-nogui BRIDGE_APP_VERSION=3.27.2
```

## Install and run

```bash
sudo install -Dm755 bridge       /usr/local/lib/protonmail/bridge/bridge
sudo install -Dm755 proton-bridge /usr/local/lib/protonmail/bridge/proton-bridge
```

```bash
bridge -c        # interactive CLI, one-time login
bridge -n        # non-interactive daemon: serve registered accounts
```

## Caveats

1. **You still need a keychain.** BUILDS.md says so explicitly:
   "NOTE: You still need to set up a supported keychain on your system."
   `build-nogui` removes Qt, not the libsecret dependency. `ldd bridge` will
   always show `libsecret-1.so.0`.
2. **`build-nogui` has no `install` target.** Run the binaries from the repo
   root or copy them yourself; there is no `make install`.
3. **The launcher is for updates.** `proton-bridge` is the file that verifies
   signed auto-updates. In a headless deployment you can skip it and run
   `bridge -n` directly — that is what
   [`systemd/protonmail-bridge.service`](../systemd/protonmail-bridge.service) does. If you installed `bridge` from a `.deb`, the launcher path is
   `/usr/lib/protonmail/bridge/proton-bridge`; with a manual build it is
   wherever you copied it.
4. **Updates.** `make build-nogui` gives you a binary with
   `Revision=NOREPO`, so the built-in updater will not recognise the release
   stream. Upgrade by rebuilding from a new tag.
5. **Do not set `CGO_ENABLED=0`.** The Makefile sets
   `export CGO_ENABLED=1` and the secret-service/fido2 bindings need cgo.

## Cross-check: the two builds compared

| | shipped `.deb` | `make build-nogui` |
|---|---|---|
| `bridge` | 46,261,480 B | 44,483,872 B |
| `proton-bridge` | 13,619,612 B | 13,500,424 B |
| `bridge-gui` | 28,628,752 B | not built |
| Qt libs needed | no for CLI, yes only for `bridge-gui` | no for anything |
| `ldd bridge` count | 17 | 17 |

The `.deb` only drags in Qt *packaging dependencies* (`libxcb-cursor0`,
`libegl1`, `libopengl0`, ...) because the same package ships `bridge-gui`.
The `bridge` binary itself is identical in linkage in both cases. So if all
you want is a headless server, the practical gain of building it yourself is
dropping ~29 MB of GUI binary and the GUI's package deps — not removing any
runtime dependency from the IMAP/SMTP engine.
