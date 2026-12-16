# OpenColor Project manifest

OpenColor Celadon (17) for the Motorola Edge 30 Pro (`hiphi`, XT2201-1, SM8450).
Based on AOSPA `calcite` (Android 17), with the ColorOS framework, SystemUI,
Settings and proprietary apps ported from the OnePlus 15.

Versioning is by gemstone: 17 Celadon, 18 Diamond, 19 Emerald, 20 Amethyst,
21 Garnet, 22 Opal. The branch name is the codename in lowercase.

## Sync

```bash
mkdir opencolor && cd opencolor
repo init -u https://github.com/OpenCOS-Project/manifest -b celadon --git-lfs
repo sync -c -j$(nproc) --no-clone-bundle --no-tags
```

## Build

```bash
source build/envsetup.sh
lunch aospa_hiphi-userdebug
m bacon
```

Signing keys are not in this manifest and never will be. Builds made from a
public sync are unsigned test builds unless you provide your own keys.

## Layout

- `default.xml` - remotes and includes, based on the AOSPA `calcite` manifest
- `system.xml`, `vendor.xml`, `wlan.xml`, `aosp.xml`, `aospa.xml`,
  `obsolete.xml` - upstream AOSPA/CLO snippets, kept in sync with `calcite`
- `opencolor.xml` - OpenColor overrides: OpenCOS-Project forks on branch
  `celadon`, hiphi device trees, vendor blobs and kernel from `annelinaro`
  on branch `penguin-hiphi` (`sm8450-common` on `celadon`)

## Known gaps in a public sync

A public sync is not yet identical to the maintainer tree:

- `build/soong`, `system/core` and `hardware/qcom/audio` live in private
  `annelinaro` repositories. This manifest falls back to the AOSPA upstream
  for `build/soong` and `system/core`, and has no public source for
  `hardware/qcom/audio` yet, so audio may not build or work.
- `frameworks/av` and `frameworks/opt/telephony` carry local OpenColor fixes
  that have no public repository yet. A public sync gets the AOSPA upstream
  versions.
- `vendor/aospa` carries large Git LFS payloads. The public branch can lag
  behind the maintainer tree while those uploads are pending.

These gaps close as the remaining repositories are published. Until then,
treat public builds as experimental.
