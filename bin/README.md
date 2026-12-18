# bin

Small portable binaries and helper scripts meant to be transferred to a target, such as `nc-linux-x64`.

This directory is not added to `PATH`. Inside a Nihil container it is available at `/opt/resources/bin/`, read-only.

Tools that must run directly in Nihil shells belong in `nihil-images`, not here.
