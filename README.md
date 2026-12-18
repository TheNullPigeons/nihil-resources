nihil-resources is the shared resource catalog for Nihil. It holds the operator material that belongs on disk rather than in an image (PowerShell scripts, webshells, privesc helpers, agent binaries, small curated wordlists, cheat sheets) and declares in a reviewable catalog the resources that are fetched on demand. Nihil mounts it read-only at `/opt/resources` in every container.

Want to know more? Go to the [project website](https://thenullpigeons.org).

## Getting started

Install Nihil from the [getting started guide](https://thenullpigeons.org/docs/installation/linux), then run `nihil resources install` and `nihil resources sync`.

The documentation for commands, the catalog, profiles, and configuration is available on the [documentation site](https://thenullpigeons.org/docs/resources).

## License

The original works of TheNullPigeons in this repository are licensed under the GNU General Public License v3.0 or later (GPL-3.0-or-later). See [LICENSE](LICENSE) and [NOTICE](NOTICE). Versions published before this change remain available under the MIT License they were released with.

Third-party tools, binaries, wordlists, vendored files, and submodules are not covered by this license and remain subject to their own terms. Check each resource's provenance before redistributing it.
