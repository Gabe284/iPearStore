# iPear Store

**iPear Store** is a legacy-iOS application storefront project, initially targeting the iPhone 4S (iPhone4,1 / N94AP / ARMv7) running iOS 9.3.6.

The app is based on the open-source Veteris iOS client and is being rebranded around the visual identity already developed in [iPearWeb](https://github.com/Gabe284/iPearWeb). This first pass establishes the iPear app identity, icon artwork, and dark forest/mint interface theme.

## Project status

- [x] Forked the Veteris client source.
- [x] Applied the first iPear visual and app-identity pass.
- [ ] Build and inspect the app using a compatible legacy iOS SDK/toolchain.
- [ ] Verify launch, navigation, memory use, and rendering on a physical iPhone 4S / iOS 9.3.6.
- [ ] Replace inherited catalog integration with the independently documented iPear catalog client.
- [ ] Validate the complete IPA installation, update, failure-recovery, and rollback workflow.

This branch is a **visual rebrand**, not a claim that the independent catalog or installer is complete. It is not yet a device-tested release.

## Design system

| Role | Color |
|---|---|
| Main background | `#030A06` |
| Raised surface | `#07120B` |
| Card surface | `#102318` |
| Primary text | `#EDF7F0` |
| Secondary text | `#9DB2A3` |
| Mint accent | `#8FFFC0` |

The app icon uses an original pear silhouette without a bite motif. See [BRANDING.md](BRANDING.md) for asset provenance, design notes, and the preliminary name/mark review.

## Target and build baseline

The inherited Xcode project uses an iOS 5.0 deployment target and includes ARMv7 build support. Those settings make the target worth testing, but do not establish that the current branch builds reproducibly or runs correctly on iOS 9.3.6.

The iPhone 4S is an ARMv7 device. ARMv7s-only and ARM64-only binaries are not acceptable for the initial target.

## Upstream credits and license

This repository is a derivative work of **Veteris**.

- Original Veteris project: **Electimon**
- Current upstream revival/maintenance: **Victor Lobe**
- Upstream source: [victorlobe/Veteris](https://github.com/victorlobe/Veteris)
- License: **GNU General Public License v2.0** (see [LICENSE](LICENSE))

The upstream license and copyright notices remain preserved. Changes and distributed derivative builds must comply with GPL-2.0, including the corresponding-source obligations. The iPear name and artwork do not imply endorsement by, or affiliation with, the original Veteris maintainers.

## Related projects

- [iPearWeb](https://github.com/Gabe284/iPearWeb) — firmware portal and visual identity source.
- [iphone4skernel](https://github.com/Gabe284/iphone4skernel) — iPhone 4S kernel and custom IPSW research.
- [SessionLegacyiOS](https://github.com/Gabe284/SessionLegacyiOS) — planned first-party catalog app.
- [legacySnapChatiOS](https://github.com/Gabe284/legacySnapChatiOS) — planned first-party catalog app.
