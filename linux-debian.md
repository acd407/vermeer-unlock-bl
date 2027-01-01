# Redmi K70 (vermeer) Debian Linux 适配记录

本文记录 Redmi K70（`vermeer`，SM8550）的最终 Linux 路线。测试设备最终状态：A 槽不经过 U-Boot，直接由 ABL 启动 mainline 内核和 Debian 13.8；B 槽保留诊断救援 U-Boot；桌面使用 Phosh 0.46。

本仓库只保留最终路线记录，不包含镜像、日志和一次性构建脚本。

## 最终路线

1. **解锁 Bootloader**：按第三方 `18xjul08` 解锁包完成解锁，并恢复原始 LUN4 GPT 与 bootloader。
2. **修正设备树**：K60 Pro 改包写入的 dtbo 不是 vermeer 的设备树，会导致 Android 和 Linux 都无法引导；把设备树分区重刷为 vermeer 的正确版本后，后续 Linux 才能启动。
3. **LUN0 重分区**：通过临时 `fastboot boot` 的 auto-UMS U-Boot 暴露 LUN0，将其重新分区为：
   - `esp`：1 GiB，FAT32，挂载为 `/boot`；
   - `root`：约 234 GiB，ext4，Debian 根文件系统；
   - `logfs`：454 MiB，FAT32，保存 UEFI 启动日志。
4. **准备系统**：使用 [`zuwwik/vermeer-mainline`](https://github.com/zuwwik/vermeer-mainline) 的 mainline 内核（`7.2.0-vermeer-stable`）和 DTB；用 debootstrap 构建 Debian 13.8 arm64 rootfs，配置 systemd、SSH、WiFi 和用户 `acd407`（uid 1000）。
5. **部署 A 槽直启**：
   - `boot_a`：Android boot image v2，包含 mainline `Image.gz`、mainline DTB 和 Debian initramfs；
   - `vendor_boot_a`：包含 mainline DTB 的最小 vendor_boot；
   - `init_boot_a`：同一个 Debian initramfs；
   - `dtbo`：vermeer 的正确设备树；
   - initramfs 挂载 `root` 分区并 `switch_root` 到 Debian systemd。
6. **启用硬件与桌面**：GPU/Vulkan（Mesa/Turnip）、ADSP/CDSP、显示与触屏、CPU/GPU 电源档位、音频、20 秒无 USB 深睡；桌面使用 Phosh 0.46，显示为 1440x3200 @2x（逻辑分辨率 720x1600），WiFi 由 NetworkManager 管理，开机直接进入 Phosh 锁屏。
7. **保留救援槽**：B 槽使用诊断救援 U-Boot（USB CDC-ACM shell），B 槽的 stock `vendor_boot_b`、`dtbo_b`、`init_boot_b` 保持不变。

## 启动链

```text
XBL/ABL → boot_a（mainline kernel + DTB + initramfs）
        → initramfs 挂载 LUN0 root → switch_root → Debian 13.8 systemd → Phosh
```

A 槽不再经过 U-Boot。最终启动镜像的 cmdline 不依赖 `root=`，由 initramfs 通过 PARTUUID 查找 root；USB 串口 gadget 已移除以缩短启动时间。

## 上游源码与项目

- Linux 内核：<https://github.com/zuwwik/vermeer-mainline>
- U-Boot（临时 auto-UMS 与 B 槽救援）：<https://github.com/zuwwik/vermeer-u-boot>
- 用户空间：<https://github.com/zuwwik/vermeer-userspace>
- 项目状态页：<https://github.com/zuwwik/vermeer-linux-status>

## 验证结果

- `systemctl is-system-running` 为 `running`，无 failed unit；根文件系统 `rw,noatime`。
- GPU/Vulkan：`vulkaninfo` 识别 `Turnip Adreno (TM) 740`，Mesa 25.0.7，Vulkan 1.4。
- ADSP/CDSP 均为 `running`；音频、触屏、电源档位和深睡已验证。
- Phosh 0.46 开机进入锁屏，WiFi、SSH 正常。
