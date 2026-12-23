# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **An input goes in `main`'s `.const()` only if the rendered config depends on it.** Anything the health checks alone read is watched with `.onChange` into a local, so a toggle does not restart `turnserver`.
- **Never render a TURN address with `addressInfo.toUrl`.** It produces `scheme://host:port`; a TURN URI has no authority component (RFC 7065) and must be `turn:host:port`, so build it from the hostname and port. The health-check messages use `toUrl` deliberately — they name an address for the user to find in the StartOS UI, which renders that form.
- **Test with coturn's own client from inside the container:** `start-cli package attach coturn -n coturn-sub -- sh -c 'S=$(grep -m1 "^static-auth-secret=" /var/lib/coturn/turnserver.conf | cut -d= -f2); turnutils_uclient -t -c -y -n 1 -p 3478 -W "$S" 127.0.0.1'`. Under `-y` the channel bind must succeed; `channel bind: error 403` means `denied-peer-ip` is refusing the container's own address, so `allowed-peer-ip` has gone missing. `Cannot complete Allocation` is a failed login. If you run the client from the image with `docker run` instead, pass `--entrypoint turnutils_uclient` — the upstream entrypoint evals its arguments and the client ends up dialing localhost.
