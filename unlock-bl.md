# Redmi K70 (vermeer) — Bootloader 解锁方法

本文记录在一台 Redmi K70（`vermeer`，`anti: 1`，`current-slot: a`）上完成 Bootloader 解锁的实测过程。

**测试结果**：`fastboot getvar unlocked` 返回 `yes`。解锁后 Android 无法启动并退回 fastboot，
随后该设备转向 Linux。请勿在已经解锁的设备上重复执行，也不要运行 `fastboot oem lock` 或
`fastboot flashing lock`。

## 方法

1. 临时 root：以 `nokaslr` + `androidboot.selinux=permissive` 启动，用 GPU 漏洞取得 root（见 [`root-method.md`](root-method.md)）。
2. 写工厂 ABL：把解锁包 `K70_UBL` 中 `K70_UBL_key/B1_2/abl.elf`（8 MiB，sha256 以 `3253fa76` 开头）
   写入 `abl_a` 和 `abl_b`，回读并逐字节校验。
3. 刷 `K70_6SPro_ENG_FIX`（2022-12-15 工程固件，K60 Pro 改包）；刷完后 fastboot 显示
   `product: socrates` 是预期现象。
4. 刷修改版 LUN4 GPT（`gpt_both4.bin`，移除了 `vbmeta`/`qupfw` 条目），再 `fastboot boot unlock.img`；
   重进 fastboot 后 `unlocked: yes`。
5. 恢复官方 GPT 与解锁前的 bootloader/boot 镜像，擦除 `userdata` 和 `metadata`。
6. 发现官方 GPT 清掉了 A/B slot 属性，导致 bootloop；用解锁前备份重建精确的原始 LUN4 GPT
   （`gpt_both4_current.bin`）刷回后 slot 状态恢复。
7. Android 仍无法启动并退回 fastboot。解锁状态保存在 RPMB 中，与 Android 是否能启动无关。

## 解锁前的备份

在写入任何分区之前，备份了以下内容：

- 固件分区与设备唯一分区（`abl`、`xbl`、`boot`、`vendor_boot`、`init_boot`、`dtbo`、`vbmeta`、
  `persist`、`modemst1/2`、`fsg`、`devinfo`、`frp`、`cdt` 等）；
- LUN4 GPT 的原始主、备扇区，分区清单与 SHA-256 哈希。

这些备份及第三方解锁包（`K70_UBL.7z`、`K70_6SPro_ENG_FIX.zip`、`8gen2.7z` 等）不包含在本仓库中。

## 注意事项

- 解锁前必须检查 `fastboot getvar anti`。本测试机为 `1`；`anti > 1` 时刷降级固件或工程包存在硬砖风险。
- 不要把 K60 Pro 改包中的 B3/B5 GPT 覆盖到该机型的 LUN0。恢复 LUN4 时只使用根据备份重建的
  `gpt_both4_current.bin`。
- 解锁流程会擦除 `userdata`，个人数据需要另行备份。
- 第三方解锁包未经逐行审计，使用前应自行评估风险并核对哈希。
