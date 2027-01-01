# Redmi K70 (vermeer) Root、解锁与 Debian Linux 方法

本文记录在一台 Redmi K70（代号 `vermeer`，SoC SM8550）上的最终路线：Android 临时 root →
Bootloader 解锁 → 修正设备树 → 直接启动 Debian Linux → Phosh 桌面。

> **测试设备最终状态**：BL 已解锁；A 槽直接启动 Debian 13.8；B 槽保留诊断救援 U-Boot。
> 文档中的步骤是特定机型和系统版本上的实测记录，不要在日常使用的设备上重复执行。

## 文档

- [`root-method.md`](root-method.md)：BL 锁定且不改 boot 时，通过 GPU 漏洞取得临时 root 的方法
  （GPU 物理读写 → 关闭 KASLR → 修改 `__do_sys_capset` 执行 cred shellcode → bootless Magisk）。
- [`unlock-bl.md`](unlock-bl.md)：基于第三方 `18xjul08` 解锁包的 Bootloader 解锁过程、测试机踩坑与风险说明。
- [`linux-debian.md`](linux-debian.md)：LUN0 重分区、mainline 内核、A 槽无 U-Boot 直启、硬件功能与 Phosh 桌面的最终路线。
- [`source-patches.md`](source-patches.md) 与 [`patches/`](patches/)：适配过程中对 U-Boot 等上游源码的补丁说明与补丁文件。
- [`reproduce.md`](reproduce.md)：上游仓库锁定 commit、构建命令与重建步骤。

## 相互关系

临时 root 是本次 BL 解锁的前置步骤；解锁完成后必须把设备树分区（dtbo）修正为 vermeer 的正确版本，
否则 Android 和 Linux 都无法引导。之后 A 槽直接启动 Debian Linux，不再需要开机执行 root，
B 槽保留诊断救援 U-Boot。

## 范围与免责声明

- 本仓库只保留最终路线文档和源码补丁，不提供 exploit 源码、脚本、镜像或解锁包。
- 这些步骤涉及 bootloader 与分区写入，可能变砖或清除数据；请先自行备份并确认风险。
- 不要在已经解锁的设备上重复执行解锁流程，也不要运行 `fastboot oem lock` 或 `fastboot flashing lock`。
