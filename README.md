# Redmi K70 (vermeer) Root 与 BL 解锁方法

本仓库只记录方法，不包含任何脚本、日志、镜像或编译产物。

## 文档

- [`root-method.md`](root-method.md)：BL 锁定、未改 boot 时的 Android 临时 root 方法
  （GPU 物理读写 → 关闭 KASLR → 修改 `__do_sys_capset` 执行 cred shellcode → bootless Magisk）。
- [`unlock-bl.md`](unlock-bl.md)：Bootloader 解锁方法、结果、关键备份与注意事项。

## 两者的关系

临时 root 是 BL 解锁的前置步骤：解锁流程需要先取得 root，才能写工厂 ABL、刷工程包并完成解锁。
解锁完成后 root 不再需要；当前设备 BL 已解锁、Android 无法启动、A 槽运行 Debian。

**不要再次执行解锁流程，也不要运行 `fastboot oem lock` / `fastboot flashing lock`。**

可运行的 exploit 源码（`root.c`、`root2.c`、`root3`、`magisk_setup.sh` 等）已在清理中删除，
因此这里只保留方法文档，不提供脚本。原始过程记录、日志和备份仍在磁盘上：
`../root-method/docs/`、`../k70/ubl/`、`../k70/backup/`、`../k70/firmware/`、`../HANDOFF.md`。
