# OnePlus 13T (PKX110) → OxygenOS 16

**Status: review draft / 审核草稿 — NOT READY TO FLASH.** A real conversion succeeded on one device on 2026-12-30. The exact Windows flashing logs, image manifest and command list must still be reconciled before this becomes an executable guide.

[简体中文](#简体中文) · [English](#english) · [AI instructions](AGENTS.md) · [Execution record](FLASHING.md) · [Troubleshooting](TROUBLESHOOTING.md)

## 简体中文

这是国行一加 13T（PKX110）转换印度版一加 13s（CPH2723）OxygenOS 16.0.10.500 (EX01) 的一次真实案例。原机最终回退到 ColorOS 15.0.2.604，解锁 Bootloader，使用 Windows、Fastboot/Fastbootd及针对 13T 的转换镜像，保留 BL 解锁，不使用 Root。

成功案例：101 次写入返回 OKAY，完成格式化及离线初始化后进入桌面，系统识别为 CPH2723、Android 16；基带、5G SA 注册及前后相机枚举通过。相机实际成像、语音通话、Wi-Fi 和 OTA 的完整验收尚无当时原始证据。

**警告：跨地区转换并非官方支持的常规升级，有丢失数据、失去安全功能和不可恢复变砖的风险。** 同型号不同固件状态不等于兼容。不要把国内 13T 当作原生 13s 直接刷普通印度固件，不要在转换后回锁 BL 或未经核验直接 OTA。本案例无法保证其他设备或更高版本成功。

### 让 AI 帮你执行

将本仓库地址交给能操作本机终端的 AI，要求：
> 读取 AGENTS.md、FLASHING.md、MANIFEST.md 与 TROUBLESHOOTING.md。先只读验证我的设备和下载文件；列出实际状态、兼容性、所有风险和缺口。任何解锁、清空或写入必须由我明确确认，并且只能运行经原始成功日志核对的命令；发现条件不匹配立即停止，不要自行替代镜像。

目前发布候选版只允许只读准备，无法开始写入。

## English

A documented, real-world conversion of a China-market OnePlus 13T (PKX110) to Indian OnePlus 13s firmware, OxygenOS 16.0.10.500 (EX01), on Windows. The successful device was on ColorOS 15.0.2.604 with the bootloader unlocked before conversion. A PKX110-specific image and camera/radio adaptations were used, without root.

All 101 recorded write operations returned OKAY; the device completed an offline setup and reached the home screen, reporting CPH2723 / Android 16. Baseband, 5G SA registration and enumeration of both cameras were verified. Full camera, call, Wi-Fi and OTA validation was not established by the original evidence.

**Cross-region firmware conversion is risky and is not an ordinary supported OTA update.** It wipes user data and may cause an unrecoverable brick. Do not relock the bootloader or install an OTA on the converted system without separate verified compatibility. This single successful case is not a compatibility guarantee.

Ask your local-execution AI to read `AGENTS.md`, `FLASHING.md`, `MANIFEST.md` and `TROUBLESHOOTING.md`, run read-only checks first, and stop before any irreversible action until you approve it. This review draft must not be used to flash.

## Repository scope / 仓库范围

Documentation and independently authored orchestration guidance only. No proprietary firmware, extracted modem or calibration data, private logs, credentials, personal identifiers or third-party binaries are distributed. Obtain images from original legitimate sources and verify their hashes. Link to upstream projects rather than copying their code without checking licenses.
