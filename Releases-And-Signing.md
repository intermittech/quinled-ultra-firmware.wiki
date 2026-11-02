# Releases and signing

For maintainers. The full procedures are in the repository:

- [`tools/release/RELEASING.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/tools/release/RELEASING.md):
  versions, what a release contains, making a release, production, the repo setup checklist.
- [`tools/release/KEY_MANAGEMENT.md`](https://github.com/intermittech/quinled-ultra-firmware/blob/main/tools/release/KEY_MANAGEMENT.md):
  the two signing keys, setting them up, rotating, lost or compromised keys.

## In short

- **Firmware 0.7.2 is a source release:** `tools/build_release.sh` stops before packaging. There is no release tag, so the
  release workflow doesn't run until the hardware qualification is done.
- **Versions** are semver tags:
  - `v0.7.3-alpha.3`: alpha;
  - `v0.7.3-beta.1` / `-rc.1`: beta;
  - `v0.7.3`: stable.

  Versions stay below 1.0 for now.

  The version is also in each image's descriptor, and the boards compare it.
- **A tag starts the release workflow** (`.github/workflows/release.yml`):
  1. build, host tests;
  2. the update images and factory hex files;
  3. a GitHub release;
  4. the channel manifests (`stable.json`, `beta.json`, `alpha.json` with `.sig`) on the `channels` branch.
  - Each channel points at the newest release that is at least as stable as the channel.
- **Two keys** (ECDSA P-256):

  | Key | Signs | Lives |
  |---|---|---|
  | release key | stable (and may sign every channel) | offline, on the maintainer's PC: never in the repository |
  | CI key | alpha and beta | a GitHub Actions secret |

  - A stable release stays a draft until the release key signs its manifest on the signing PC.
  - `publish-stable.yml` then checks the signature and publishes it.
  - ESPHome only accepts a manifest signed by a key that may sign that channel.
- **Never in the repository:** production private keys. The `.gitignore` keeps `*.pem` out except the test keys and
  the production *public* keys, and the release workflow fails if a private key outside `tools/release/keys/test/`
  is committed.
- **Test keys** (`tools/release/keys/test/`) are public on purpose, for development and the bench. ESPHome only
  accepts them with `public_keys: test`.
- **Production** programs the factory hex and write-protects the bootloader: [Flashing over SWD](Flashing-Over-SWD).
