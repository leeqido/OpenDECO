# OpenDECO

OpenDECO is a custom firmware for home mesh routers, built on OpenWrt: mesh Wi-Fi, parental
controls and VPN, managed from its own app and web dashboard. It is inspired by today's consumer
mesh systems, but it is an independent project and contains no code from them.

**Hardware:** the first supported model is the TP-Link Deco X60 v2. More models are planned.

OpenDECO is not affiliated with, endorsed by or supported by TP-Link or any other router maker.
"TP-Link", "Deco" and other product names are trademarks of their owners, used here only to
name the hardware OpenDECO runs on.

**Status: no public release yet.** OpenDECO is in development and runs on test units. Releases
appear here once their licence material (below) is complete.

## Source code

OpenDECO's own source code (the router service, the app and web dashboard, the build scripts)
is kept private for now and will be published in this repository when it is ready.

The firmware is built on OpenWrt and the Linux kernel, which are free software under the GNU
GPL and other licences. Every release published here will come with the complete corresponding
source code of those components, including OpenDECO's changes to them, and a notice of all
third-party licences. A binary is never published here without its source.

## How routers use this repository

Routers running OpenDECO check here once a day:

    https://github.com/leeqido/OpenDECO/releases/latest/download/opendeco-x60.json

A release contains:

| File | What it is |
|---|---|
| `opendeco-<version>-<build>-…-squashfs-sysupgrade.bin` | the firmware image |
| `opendeco-x60.json` | the manifest: version, build, size, SHA-256 and the image's address |
| `opendeco-x60.json.sig` | the manifest's Ed25519 signature (usign/signify format) |
| source and licence files | the corresponding source and the third-party notices |

## Trust

A router installs nothing on its own. It tells its admins that a newer build exists, and when
they install it, the router first checks:

- the manifest's signature against the keys built into its own firmware (release key
  `4354ca968153c064`);
- the image's size and SHA-256 against the signed manifest;
- the image itself (`sysupgrade -T`).

A release that is changed or replaced here would therefore be refused. The repository is public
so that routers can fetch without an account; the signature, not the repository, decides what
a router accepts.
