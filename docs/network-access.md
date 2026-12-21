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

## Option 2b — reach it from a Docker container (e.g. Chatwoot)

If the consumer is a container on a Docker bridge network, `ssh -L` is not an
option and binding `127.0.0.1` is invisible to it: inside the container,
`localhost` is the container itself, not the host.

A container reaches the host through the **gateway IP of the network that
container is on** — not always `docker0`. `docker compose` creates a network
per project (`chatwoot_default` for a project called `chatwoot`), and that is
where your containers actually are:

```bash
docker network inspect chatwoot_default -f '{{range .IPAM.Config}}{{.Gateway}} {{.Subnet}}{{end}}'
# 172.18.0.1 172.18.0.0/16
```

Use that gateway. Binding to `docker0`'s `172.17.0.1` in this case is
pointless — the chatwoot containers are not on that bridge.

Which networks a given container is attached to:

```bash
docker inspect <chatwoot-rails-container> -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
# chatwoot_default
```

Only if the consumer really is on the default bridge (plain `docker run` with
no `--network`) is it `docker0`:

```bash
ip -4 addr show docker0 | grep inet
# inet 172.17.0.1/16 ...
```

Then forward, bound **only** to that address (example: 172.18.0.1):

```bash
socat TCP-LISTEN:1143,bind=172.18.0.1,fork,reuseaddr TCP:127.0.0.1:1143
socat TCP-LISTEN:1025,bind=172.18.0.1,fork,reuseaddr TCP:127.0.0.1:1025
```

and point the container at `172.18.0.1:1143` / `172.18.0.1:1025` (or at
`host.docker.internal` with `extra_hosts: ["host.docker.internal:host-gateway"]`
in the compose file, which resolves to the same address).

### The two details that will bite

- **`fork` is required.** Without it socat serves one connection and exits;
  a mail client opens several and reconnects.
- **Bind to the gateway IP, not `0.0.0.0`.** Bound to the gateway, only
  containers on that network can connect. Bound to `0.0.0.0`, the listener is
  also on the LAN interface.

Verify from a container on the same network — that is the only test that
matters:

```bash
docker run --rm --network chatwoot_default busybox nc -w3 172.18.0.1 1143 | head -1
# * OK [CAPABILITY IMAP4rev1 ...] Proton Mail Bridge
```

And the negative case, from the host's LAN address — should be refused:

```bash
nc -w3 <host-LAN-ip> 1143
```

### ufw blocks this until you allow it

ufw's default `INPUT` policy is DROP, and container -> host traffic to the
gateway address goes through `INPUT`. Symptom: socat says it is listening, the
host can connect to `172.18.0.1:1143` itself, but from the container `nc`
**times out** (silently dropped — not `refused`, which would mean nothing
listening).

```bash
ufw status verbose          # expect: Default: deny (incoming)

ufw allow from 172.18.0.0/16 to any port 1143 proto tcp comment 'chatwoot -> proton bridge IMAP'
ufw allow from 172.18.0.0/16 to any port 1025 proto tcp comment 'chatwoot -> proton bridge SMTP'
```

Scope it to the docker subnet as above. Do **not** use `ufw allow 1143/tcp` —
that allows the port from any source, including the internet-facing interface.

Verify:

```bash
docker exec -it <rails-container> nc -vz 172.18.0.1 1143
```

ufw is a frontend for iptables/nftables; Docker adds its own `DOCKER*` chains in
`FORWARD`, while this traffic is `INPUT`, so the ufw rule is what applies. If you
ever `ufw reload`, re-check `ufw status numbered`.

### systemd units for the forwarders

One socat process listens on one port, and systemd **refuses more than one
`ExecStart=`** on a unit that is not `Type=oneshot`:

```
bridge-socat.service: Service has more than one ExecStart= setting, which is
only allowed for Type=oneshot services. Refusing.
```

So: two units (simpler), or a wrapper script. Two units:

```ini
# /etc/systemd/system/bridge-socat-imap.service
[Unit]
Description=socat: Proton Bridge IMAP -> Docker gateway
After=network-online.target docker.service
Wants=network-online.target docker.service

[Service]
# Bound to the gateway of the compose network the consumer is on
# (chatwoot_default -> 172.18.0.1 in the example above).
ExecStart=/usr/bin/socat TCP-LISTEN:1143,bind=172.18.0.1,fork,reuseaddr TCP:127.0.0.1:1143
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

```ini
# /etc/systemd/system/bridge-socat-smtp.service
[Unit]
Description=socat: Proton Bridge SMTP -> Docker gateway
After=network-online.target docker.service
Wants=network-online.target docker.service

[Service]
ExecStart=/usr/bin/socat TCP-LISTEN:1025,bind=172.18.0.1,fork,reuseaddr TCP:127.0.0.1:1025
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now bridge-socat-imap bridge-socat-smtp
```

`After=docker.service` so the docker networks exist before socat binds to them.

(One unit with `Type=oneshot` would allow several `ExecStart=`, but a oneshot
unit is not a long-running service — it would consider itself finished. Not
recommended.)

### Caveats

- **The gateway address is not contractual until the network is pinned.** A
  compose network picks the first free /16 at creation (chatwoot_default came
  out as 172.18.0.0/16 because docker0 already took 172.17). It stays put
  unless the network is removed and recreated. To pin it, declare it in the
  compose file:

  ```yaml
  networks:
    default:
      ipam:
        config:
          - subnet: 172.18.0.0/16
            gateway: 172.18.0.1
  ```

  or set `"bip": "172.17.0.1/16"` in `/etc/docker/daemon.json` for docker0.
- **The forwarder is the only thing between the docker network and your mail.**
  A firewall rule limiting 1143/1025 to that gateway is worth adding: the
  plaintext-then-STARTTLS caveat from Option 3 applies here too — the bridge
  password is the only credential.
- **Prefer this over running the bridge inside Docker.** A container has no
  login session and therefore no unlocked keychain: the official bridge then
  needs either a passphrase prompt at every start or a passphrase-less GPG
  key, which defeats the point of encrypting the vault. On the host the
  keychain is unlocked by your login and none of that machinery exists.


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
