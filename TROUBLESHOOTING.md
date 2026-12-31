# Troubleshooting / 故障处理

**Stop on unexpected output; do not compensate for errors by forcing writes.**

| Symptom | What to do |
| --- | --- |
| OEM unlocking is on, but BL remains locked | The switch grants eligibility only. Verify lock status and the device/firmware-specific official unlock procedure; no flashing while locked. |
| Reboot to bootloader instead returns to Android | This occurred during preparation on a locked ColorOS 17 device. Stop; do not assume Fastbootd is equivalent or attempt arbitrary partition downgrades. Revalidate the supported route. |
| Fastbootd appears as an unknown Windows device / ossi | During the successful run, the signed driver was installed and both modes tested. Use the correct trusted driver; no disabling driver-signature enforcement. |
| ARB differs, or partition sizes do not match | Stop. Do not downgrade by bypassing rollback protection or recreating the partition table without verified device-specific evidence. |
| One write fails or USB disconnects | Stop after recording the actual failure and device state. Do not randomly reboot, retry all writes or claim completion. |
| Initial Google information check hangs | If permitted by the setup UI, use offline setup and skip account sign-in. In the successful case offline setup eventually reached the desktop. If the owner must authenticate, use the legitimate account; do not bypass FRP. |
| No mobile service or camera errors | Verify the exact PKX110-specific donor/adaptation version and original commands. Do not flash someone else's private modem/calibration data. |
| An OTA is offered after conversion | Do not install it until the exact converted image and compatibility of the new update are verified. The appearance of an update is not proof of safety. |
| User wants to relock BL | Not supported by this conversion record. Do not relock with modified or cross-region partitions. |
| EDL / hard brick | No verified authorized EDL rescue was available in the successful case. Seek authorized service or a proven manufacturer rescue route; do not promise recovery or circumvent authentication. |

## 中文
没有可靠救砖能力时必须提前告知。已刷完并能进桌面只是一个阶段；还要验证 SIM 注册、实际通话、移动数据、相机拍照/录像、无线连接、重启和安全状态。未验证的情况不得写成“全部正常”。
