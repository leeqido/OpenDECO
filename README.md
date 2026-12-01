# OpenDECO releases

Signed firmware releases of OpenDECO, a custom OpenWrt-based firmware for the TP-Link Deco X60 v2
(mesh, parental controls, VPN, managed from its own app and web dashboard). OpenDECO is an
independent project, not affiliated with TP-Link.

This repository holds only the releases. Routers running OpenDECO check here once a day:

    https://github.com/leeqido/opendeco-releases/releases/latest/download/opendeco-x60.json

## What a release contains

| File | What it is |
|---|---|
| `opendeco-<version>-<build>-…-squashfs-sysupgrade.bin` | the firmware image |
| `opendeco-x60.json` | the manifest: version, build, size, SHA-256 and the image's address |
| `opendeco-x60.json.sig` | the manifest's Ed25519 signature (usign/signify format) |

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

## Installing by hand

Use More → Firmware in the OpenDECO app or web dashboard. The first install from TP-Link's
firmware is a different procedure and is not covered here.
