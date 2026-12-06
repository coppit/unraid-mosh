# Mosh plugin for Unraid

Installs `mosh-server`, the server side of [Mosh](https://mosh.org/), the mobile shell. Mosh is an improved SSH that
stays connected through sleep, roaming and flaky networks such as a VPN on a phone.

The plugin installs a statically linked `mosh-server` from
[blinksh/mosh-static-multiarch](https://github.com/blinksh/mosh-static-multiarch), so it doesn't depend on the Slackware
libraries that ship with a particular Unraid release. The binary is pinned by version and SHA256 in `mosh.plg`, and a
copy is kept on the flash drive so it reinstalls at boot without a network connection.

## Connecting

Use any Mosh client, such as Termius or Blink on iOS, or the `mosh` command on a computer. The client logs in over SSH,
starts `mosh-server`, and then talks to it over UDP ports 60000-61000, so those ports must be reachable from the client.

## Upgrading mosh-server

Change `moshrelease`, `moshurl` and `moshsha256` in `mosh.plg` to a newer blinksh release, using the SHA256 listed in
that release's notes, and bump `version`.
