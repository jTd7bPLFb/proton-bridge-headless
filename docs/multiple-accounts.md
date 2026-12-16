# Multiple accounts and addresses

**The default and expected setup: one Bridge process with several Proton
accounts registered in it.** Adding a second account means running `login`
again in the same Bridge — not starting a second Bridge. All accounts share
the same listeners (1143/1025) and the same self-signed certificate; each has
its own bridge password. There is no per-account port.

> A second Bridge *instance* on one host is possible but is an outlier — see
> [Two instances on one host](#two-instances-on-one-host-outlier) at the end.
> You do not need it to hold more than one account.

## The model (from the source)

`internal/services/useridentity/state.go`, `CheckAuth`:

```go
// CheckAuth returns whether the given email and password can be used to
// authenticate over IMAP or SMTP with this user.
// It returns the address ID of the authenticated address.
func (s *State) CheckAuth(email string, password []byte, bridgePassProvider BridgePassProvider) (string, error) {
	...
	if subtle.ConstantTimeCompare(bridgePassProvider.BridgePass(), dec) != 1 {
		return "", fmt.Errorf("invalid password")
	}
	for _, addr := range s.AddressesSorted {
		if addr.Status != proton.AddressStatusEnabled {
			continue
		}
		if strings.EqualFold(addr.Email, email) {
			return addr.ID, nil
		}
	}
	return "", fmt.Errorf("invalid email")
}
```

Three consequences, all from that one function:

1. **The bridge password belongs to the *account*** (`BridgePass` is a field on
   the vault `User`), not to each address. Every address on the account shares
   it.
2. **The username is the address**, and it is matched case-insensitively
   against the account's enabled addresses. So an alias works as a login.
3. Disabled addresses are skipped — a disabled alias fails with `invalid email`
   even if the password is right.

`list` in the CLI shows one row per *account*:

```
#   account              status           address mode
0:  you@protonmail.com   connected        combined
1:  other@proton.me      connected        combined
```

## Registering another account (same Bridge)

In the CLI (`bridge -c`), `login` prompts for username/password/2FA and adds a
new account to the running Bridge — the same command, run again. In the GUI it
is the `+` icon. No new service, no second port, no second instance.

```
>>> login
Username: other@proton.me
Password:
...
>>> list
>>> info other@proton.me
```

Each account gets its own `info` output with its own bridge password. Both
accounts answer on the same `127.0.0.1:1143` / `:1025`; the mail client tells
them apart by the username in the LOGIN command.

The `info` command takes the account as an argument — either the index shown
by `list` or the account's address. With no argument it prompts for one.

## Address mode: combined vs split

A Proton account can have several addresses (aliases, custom-domain addresses).
The mode decides how those appear over IMAP:

| Mode | What the client sees |
|---|---|
| **combined** (default) | one IMAP account, one inbox, all addresses fold into it; a From picker when composing |
| **split** | each address gets its own IMAP connection / mailbox tree, as if separate accounts |

The default is combined — `internal/vault/types_user.go`:

```go
const (
	CombinedMode AddressMode = iota
	SplitMode
)
```

Switch it per account in the CLI:

```
>>> change mode
```

(`change` and `mode` are both aliases of the same command; it asks for the
account first.) Verified behaviour in `internal/frontend/cli/accounts.go`,
`changeMode`: it flips `CombinedMode` -> `SplitMode` or back, asks for
confirmation, then calls `SetAddressMode`.

Where split mode actually matters (`internal/services/smtp/smtp.go`,
`internal/services/imapservice/service.go`):

- In **split** mode an SMTP message is only accepted if the `From` address is
  the address the connection authenticated as — you cannot send "as" a sibling
  address on that connection.
- In **combined** mode the allowed-address check is the whole account, so the
  single connection can send from any address.

**Changing mode invalidates the client's connection.** The set of mailboxes
changes under it, and the client will not reconcile that on its own — remove the
account from the mail client and re-add it with the same host/port/username/
password. This is the cause of "an address I see in webmail doesn't appear in
my client".

## Two instances on one host (outlier)

**You do not need this for multiple accounts** — one Bridge holds all of them.
This section is here only for the case where two Linux users must not share a
vault.

Separate Bridge instances under separate Linux users work, and are genuinely
isolated — each has its own vault (`~/.config/protonmail/bridge-v3`,
`~/.local/share/protonmail/bridge-v3`), its own keychain entry (`bridge-v3`),
and its own account list. The reason to do it is a real separation of trust
(two admins who must not share a vault) — not "one account per instance": a
single instance happily holds all of them.

The catch is that ports are global, so the second instance needs different
ones:

```
>>> change imap-port
>>> change smtp-port
```

or set them in the vault before starting. Then give the second instance its own
unit (a copy of `systemd/protonmail-bridge.service` with `User=` changed).

## hydroxide differs here

hydroxide is **one account per config dir**. `hydroxide auth <user>` stores a
single credential set in `$XDG_CONFIG_HOME/hydroxide/auth.json`; a second
account means a second `XDG_CONFIG_HOME` (or a second config dir), a second
`serve`, and different `-imap-port` / `-smtp-port`. There is no multi-account
list.

## Quick checklist

```bash
bridge -c
>>> login                          # repeat in the SAME bridge per Proton account
>>> list                           # one row per account, shows address mode
>>> info you@protonmail.com        # bridge password for that account
>>> change mode <account>          # only if you need split addresses
>>> exit
```

One Bridge, several accounts, one set of ports. Per account: IMAP
`127.0.0.1:1143`, SMTP `127.0.0.1:1025`, STARTTLS, username = the Proton
address, password = that account's bridge password.
