# Successful run record / 成功实录

**Historical reconstruction, not an executable sequence.** Based on contemporaneous status reports and original preparation records. Exact writes and tools must be checked against the original Windows log files before publishing executable instructions.

Date: 2026-12-30, UTC+08. Host: Windows; physical model: PKX110; target: CPH2723 OxygenOS 16.0.10.500 (EX01).

| Stage | Observed result | Verification level |
| --- | --- | --- |
| Factory firmware rollback | Base ColorOS 15.0.2.604, bootloader unlocked | Real-device readback recorded; exact rollback chain pending original logs |
| Full target OTA | Complete download, matched official MD5; CPH2723 and target build identified | Recorded; exact full OTA URL/MD5 and SHA-256 pending |
| Image extraction | 54 partition images; PKX110 camera ODM and radio adaptation hash verified | Recorded; exact source, versions and hashes pending |
| Read-only checks | ARB = 1 for A.55 base and target, super capacity matched | Recorded; exact tool invocation and byte size pending |
| Windows USB | Fastbootd driver initially missing; signed driver installed; Fastboot/Fastbootd enumerated | Recorded; exact driver/version pending |
| Conversion image | 10.24 GB super image; 251 sparse chunks validated; expanded size matched device | Recorded; exact SHA-256 and builder settings pending |
| Stage 1 | 18 boot-partition writes returned OKAY | Recorded; exact partition names, slots and commands pending |
| Super | 14/14 chunks returned OKAY | Recorded; exact chunk manifest pending |
| Stage 2/3 | Additional firmware and radio/camera adaptations via required modes | Recorded; exact filenames/commands pending |
| Result | 101 writes returned OKAY; active slot A confirmed | Recorded; full logs pending reconstruction |
| User action | Recovery/Fastbootd Format data and reboot, offline setup | Owner approved data wipe and confirmed desktop |
| Verification | CPH2723, OxygenOS 16.0.10.500 / Android 16; baseband, China Mobile 5G SA and both camera enumerations; BL unlocked; no root | Recorded; screenshot/real-use details not fully established |

### Not yet provided / 不能执行的原因
- Exact rollback chain from original device firmware to 15.0.2.604 and BL unlock; no attempt to invent the missing steps.
- Exact full OTA version metadata and digest; 13T-specific ODM and radio image origin, digest, extraction tool and conversion recipe.
- Every write command and exact fastboot mode/slot, full super dimensions and chunk digest, all exit codes.
- Verified rollback/restoration method for a failed conversion; authorized EDL recovery was not demonstrated.

When evidence is available, add an explicit ordered command manifest and per-image digest in MANIFEST.md. Until that point **do not use this file as flashing instructions**.
