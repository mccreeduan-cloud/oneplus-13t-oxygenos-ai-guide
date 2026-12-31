# Evidence & downloads / 来源与校验

**NOT READY TO FLASH.** Verified means observed in the original records, not universal compatibility.

| Component | Recorded value | Required before a release |
| --- | --- | --- |
| Physical model | PKX110 (CN OnePlus 13T) | Verify same model on the actual pre-conversion device |
| Successful starting point | ColorOS 15.0.2.604 (A.55), BL unlocked | Exact rollback/install path, file metadata and hashes |
| Target | CPH2723, OxygenOS 16.0.10.500 (EX01) | Full OTA archive name, original URL, size, MD5 and SHA-256 |
| Reported ARB | Base 1, target 1 | Original checks plus current device readback and exact tool version |
| PKX110 adaptations | Camera ODM and radio adaptation present | Exact public source, donor version, security patch match and hashes |
| Repacked super | Approx. 10.24 GB; 251 sparse chunks | Exact bytes, expanded size, SHA-256, packing recipe |
| Flashing log | 101 successful writes; final slot A | Complete ordered commands with mode, slot, input file digests and exit status |

## Historical candidate, not a proven rollback chain
- Earlier same-model ColorOS 17→16 rollback package PKX110_16.0.10.500(CN01) C.58 was inspected and downloaded. This is **ColorOS**, not the OxygenOS target and not proof that it led to the successful A.55 base.
- Recorded official download: https://downgradefs.coloros.com/downgrade/26/08/20/6c49fcd52ef74f58a5446463eea82fda.zip
- Recorded length: 10525703246 bytes. Advertised MD5: `8024f3ec8709031a38951c4afc2728d6`.
- OTA metadata: product PKX110; pre-device OP60F5L1; ota-downgrade=yes; wipe=1. This metadata does not prove that the package will install or pass rollback checks.

## Upstream references
- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- [Android bootloader locking and unlocking](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking)
- [Android fastbootd](https://source.android.com/docs/core/architecture/bootloader/fastbootd)
- [Android Windows USB driver information](https://developer.android.com/studio/run/win-usb)
- [Flasher Builder upstream](https://github.com/koaaN/Flasher_Builder): a candidate studied during preparation; not asserted as the actual successful Windows build recipe until checked.
- [13T signal adaptation upstream](https://github.com/muink/fix-signal-oneplus13t): contextual project; exact source/version used in the successful run still needs reconciliation.

Do not substitute the latest release or a random mirror. No firmware or binary is included. Document upstream license and provenance before redistribution.
