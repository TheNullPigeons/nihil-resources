# bin

Small portable binaries meant to be transferred to a target:

- `nc-linux-x64`: netcat
- `socat-linux-x64`: socat 1.7.4.4, static (relays, forwards, TTY shells)
- `busybox-linux-x64`: BusyBox 1.35.0, static musl (`./busybox-linux-x64 wget ...`)

Chisel and ligolo-ng agents live under `linux/transfer/`, `linux/pivot/` and `windows/pivot/`.

This directory is not added to `PATH`. Inside a Nihil container it is available at `/opt/resources/bin/`, read-only.

Tools that must run directly in Nihil shells belong in `nihil-images`, not here.
