# Redmi K70 (vermeer) BL 解锁方法（归档）

**结果：已解锁**（`fastboot getvar unlocked` = `yes`，`anti: 1`，`current-slot: a`）。
Android 解锁后无法启动，随后转向 Linux。**不要再次执行解锁流程，也不要运行
`fastboot oem lock` / `fastboot flashing lock`。**

## 方法

1. 临时 root：以 `nokaslr` + `androidboot.selinux=permissive` 启动，用 GPU 漏洞拿 root（见 [`root-method.md`](root-method.md)）。
2. 写工厂 ABL：把 `K70_UBL_key/B1_2/abl.elf`（8 MiB，sha256 `3253fa76…`）写入 `abl_a` 和 `abl_b`，回读校验。
3. 刷 `K70_6SPro_ENG_FIX`（2022-12-15 工程固件，K60 Pro 改包），执行 `run_phase2_eng_flash.sh`；
   结束后 fastboot 显示 `product: socrates`，属预期。
4. 刷修改版 LUN4 GPT（`gpt_both4.bin`，去除 `vbmeta`/`qupfw`），再 `fastboot boot unlock.img`；
   重进 fastboot 后 `unlocked: yes`。
5. 恢复官方 GPT 与解锁前 bootloader/boot 镜像，擦除 `userdata`/`metadata`。
6. 发现 A/B slot 属性被官方 GPT 清零，导致 bootloop；用备份重建精确的原 LUN4 GPT（`gpt_both4_current.bin`）刷回后 slot 状态恢复。
7. Android 仍无法启动并退回 fastboot。解锁状态在 RPMB 中，与 Android 是否能启动无关。

## 关键备份与恢复文件（留在磁盘，不入库）

- `../k70/backup/20261230_pre_unlock/`：解锁前固件/设备唯一分区备份、LUN4 GPT 原始主备扇区、
  重建的 `gpt_both4_current.bin`、分区清单与哈希。
- `../k70/firmware/`：原厂固件与 B 槽诊断救援 U-Boot 镜像。
- 解锁包（`K70_UBL.7z`、`K70_6SPro_ENG_FIX.zip`、`8gen2.7z`、`K70_UBL_key/`）已删除，清单与哈希见
  [`../k70/ubl/PACKAGE_INVENTORY.md`](../k70/ubl/PACKAGE_INVENTORY.md)。

## 注意事项

- `fastboot getvar anti` 必须为 `1`；anti > 1 时执行降级/工程包有硬砖风险。
- 不要把 K60 Pro 改包的 B3/B5 GPT 覆盖到本机 LUN0；恢复 LUN4 只用 `gpt_both4_current.bin`。
- 完整原始计划、结果、阶段日志和一次性脚本保留在磁盘的 `../k70/ubl/`：`UNLOCK_PLAN.md`、`UNLOCK_RESULT.md`、
  `phase*.log`、`run_phase*.sh`；本仓库不跟踪这些过程材料。
- 时间线与失败诊断见顶层 [`../HANDOFF.md`](../HANDOFF.md) 附录 10–13。
