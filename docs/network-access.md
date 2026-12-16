# Reaching the bridge from another machine

The bridge listens on **127.0.0.1 only**. That is not a default you can
override with a flag — it is compiled in.

## Where the address comes from

`internal/constants/constants.go`:

```go
// Host is the hostname of the bridge server.
Host = "127.0.0.1"
```

Both listeners are built from that one constant in
`internal/services/imapsmtpserver/listener.go`:

```go
func newListener(port int, useTLS bool, tlsConfig *tls.Config) (net.Listener, error) {
	if useTLS {
		tlsListener, err := tls.Listen("tcp", fmt.Sprintf("%v:%v", constants.Host, port), tlsConfig)
		...
	}
	netListener, err := net.Listen("tcp", fmt.Sprintf("%v:%v", constants.Host, port))
	...
}
```

There is no `--host`, `--bind` or `--listen` flag. The only address-related
settings are the **port numbers** (`Set IMAP port` / `Set SMTP port`).

Verified on 3.27.2 by running the shipped binary:

```
LISTEN 0 4096 127.0.0.1:1025    users:(("bridge",fd=11))
LISTEN 0 4096 127.0.0.1:1143    users:(("bridge",fd=10))
```

(There is also a gRPC listener on a random loopback port — internal, not
relevant here.)

## Option 1 — tunnel (recommended)

Nothing to change on the server. From the client:

```bash
ssh -N -L 1143:127.0.0.1:1143 -L 1025:127.0.0.1:1025 you@server
```

Point the mail client at `localhost:1143` / `localhost:1025`. Put it in
`~/.ssh/config` under an alias so it is one command. Auth is your SSH key, not
the bridge password.

## Option 2 — forward with socat / nginx stream

If the client cannot run `ssh -L` (a phone app, for example), put a listener in
front:

```ini
# /etc/systemd/system/bridge-proxy.service
[Service]
ExecStart=/usr/bin/socat TCP-LISTEN:1143,bind=10.10.20.5,reuseaddr,fork TCP:127.0.0.1:1143
```

Same for 1025. Then firewall the host so only the WireGuard subnet reaches it.

nginx can do the same with TLS termination if a client insists on a trusted
certificate:

```nginx
stream {
    server {
        listen 1143 ssl;
        ssl_certificate     /etc/ssl/bridge.crt;
        ssl_certificate_key /etc/ssl/bridge.key;
        proxy_pass 127.0.0.1:1143;
    }
}
```

Both are simple, first-party-ish tools, and they leave the bridge on loopback.

## Option 3 — patch and rebuild (what "self compile" changes)

Because the address is a single constant, it is a one-line patch:

```bash
git clone https://github.com/ProtonMail/proton-bridge.git
cd proton-bridge
git checkout v3.27.2
# edit internal/constants/constants.go
#   Host = "127.0.0.1"   ->   Host = "0.0.0.0"
make build-nogui
```

Verified: rebuilding after that edit moves both listeners:

```
LISTEN 0 4096 *:1143    users:(("bridge",fd=9))
LISTEN 0 4096 *:1025    users:(("bridge",fd=10))
```

### What else that constant touches

`constants.Host` is used in more places than the two listeners:

| File | Use |
|---|---|
| `internal/services/imapsmtpserver/listener.go` | the two listeners (what you want) |
| `internal/services/imapsmtpserver/smtp.go` | `smtpServer.Domain = constants.Host` — the SMTP HELO/EHLO domain becomes `0.0.0.0` |
| `pkg/ports/ports.go` | `isOccupied(...)` — port-in-use check now tests `0.0.0.0:<port>` |
| `internal/frontend/cli/accounts.go` | the `info` command prints `Address: 0.0.0.0` |
| `internal/bridge/configure.go` | Apple Mail autoconfig uses it as the host |
| `internal/frontend/grpc/service_methods.go` | exposed as the "Hostname" gRPC method |

So after the patch `info <account>` will tell you the config is for
`0.0.0.0`, and the SMTP EHLO greeting carries `0.0.0.0`. Clients connect to
`0.0.0.0` — which they resolve to localhost — so this is only a cosmetic
mismatch, but it is worth knowing before you see it.

If you want the listeners wide but `info` and SMTP still saying `127.0.0.1`,
that is a two-constant patch: leave `Host` alone and change only the two
`net.Listen` / `tls.Listen` calls to use `"0.0.0.0"` literally.

### Why this is still not the recommended path

- **No TLS on the wire by default.** You are exposing plaintext-then-STARTTLS
  IMAP and SMTP, with a self-signed certificate, and the bridge password as the
  only credential. No rate limiting, no lockout, no auth throttling.
- **You lose update provenance.** A locally built binary reports
  `Revision=NOREPO`, so the built-in updater does not recognise it. You own
  every future rebuild.
- **Binding `0.0.0.0` means every interface** — including whatever faces the
  internet. Put it behind a firewall rule, or bind the WireGuard address
  explicitly instead of `0.0.0.0`:
  `Host = "10.10.20.5"`.

## What does it actually take

The `info` output is the same either way — address, port, username, bridge
password, security. Only the address line changes.

## Not Caddy

Caddy's `reverse_proxy` is HTTP-only and cannot carry IMAP/SMTP. The `layer4`
module that would (`github.com/mholt/caddy-l4`) is a third-party plugin that
must be compiled in with `xcaddy`; the stock Debian build has no
`layer4` in `caddy list-modules`. It also adds a component you have to
maintain for no benefit over socat or nginx `stream`.
