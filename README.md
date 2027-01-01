# Redmi K70 (vermeer) 临时 Root 与 BL 解锁方法

本文记录在一台 Redmi K70（代号 `vermeer`，SoC SM8550）上完成的 Android 临时 root 与
Bootloader 解锁过程，供同类机型或其他开发者参考。

> **测试设备最终状态**：BL 已解锁；最终由 A 槽直接启动 Debian Linux。
> 文档中的步骤是特定机型和系统版本上的实测记录，不要在日常使用的设备上重复执行。

## 文档

- [`root-method.md`](root-method.md)：BL 锁定且不改 boot 时，通过 GPU 漏洞取得临时 root 的方法
  （GPU 物理读写 → 关闭 KASLR → 修改 `__do_sys_capset` 执行 cred shellcode → bootless Magisk）。
- [`unlock-bl.md`](unlock-bl.md)：基于第三方 `18xjul08` 解锁包的 Bootloader 解锁过程、测试机踩坑与风险说明。

## 两者的关系

临时 root 是本次 BL 解锁的前置步骤：解锁流程需要先取得 root，才能写工厂 ABL、刷工程包并完成解锁。
解锁完成后不再需要每次开机执行 root；该测试设备最终转向了 Debian Linux。
解锁后还必须把设备树分区（dtbo）修正为 vermeer 的正确版本，详见 [`unlock-bl.md`](unlock-bl.md)。

## 范围与免责声明

- 本仓库只保留方法文档，不提供 exploit 源码、脚本、镜像或解锁包。
- 这些步骤涉及 bootloader 与分区写入，可能变砖或清除数据；请先自行备份并确认风险。
- 不要在已经解锁的设备上重复执行解锁流程，也不要运行 `fastboot oem lock` 或 `fastboot flashing lock`。
