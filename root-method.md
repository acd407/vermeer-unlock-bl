# Redmi K70 (vermeer) — Android 临时 Root 方法（历史归档）

> **状态：已结束使命。** 设备 BL 已经解锁，Android 目前无法启动，A 槽运行 Debian。
> 本仓库只记录「BL 锁定且不改 boot」条件下的临时 root 方法。它不是当前设备的维护步骤，
> 也不要在已解锁 BL 的设备上重复执行。

## 为什么还需要它

BL 解锁本身依赖这套临时 root：先用 GPU 漏洞取得内核内存读写和 root，才能写工厂 ABL、
刷工程包并完成解锁。解锁完成后不再需要每次开机 root，因此相关脚本和 exploit 产物已在
2026-12-31 的清理中删除；本仓库保留的是**方法、常量、步骤与踩坑记录**，不是可直接运行的二进制。

## 适用环境（历史实测）

| 项目 | 值 |
|---|---|
| 机型 / SoC | Redmi K70 (`vermeer`) / SM8550, Adreno 740 |
| 系统 / 内核 | HyperOS OS1.0.20.0.UNKCNMX, Android 14, Linux 5.15.123 |
| 漏洞 | CVE-2025-21479（Adreno A7xx SMMU 微码缺陷）→ GPU 任意物理读写 |
| 关键注入 | `fastboot oem set-gpu-preemption 0 nokaslr androidboot.selinux=permissive` |
| 内核物理基址 | `KPHYS = 0xa8000000`（关闭 KASLR 后跨重启稳定） |
| 内核虚拟基址 | `_text = 0xffffffc008000000` |

## 方法 A：改代码，由 CPU 写 cred（已验证可靠）

1. 以 `nokaslr` + `androidboot.selinux=permissive` 启动，确认 KASLR 关闭。
2. 用 `dma_heap` 独占一块带已知物理基址的 CMA 内存作锚点，建立伪造 SMMU 表，获得稳定的 GPU 物理读写。
3. GPU 把 cred shellcode 写到 `__do_sys_capset`（物理地址 `0xa81498cc`，19 个字），
   并把 `selinux_state`（物理地址 `0xaad020f8`）写 0。
4. 调用 `capset(NULL, NULL)`，内核执行 shellcode，把当前进程的 uid/gid 和 caps 全部改为 root。

可靠性来自：**真正写 cred 的是 CPU**，不存在 GPU 写与 CPU 读缓存不一致的问题。
副作用：`__do_sys_capset` 被永久修改，任何进程调用 capset 都会触发 shellcode；应在 patch 前保存原 19 字并在使用后恢复。

## 方法 B：纯数据改 cred（未打通）

遍历 `init_task.tasks` 找到自身进程并直接改 `cred`。GPU 能读回 `cred.uid=0`，但 CPU 侧
`getuid()` 仍返回 2000，卡在 GPU/SMMU 写与 CPU 缓存不一致。后来临时成功过一次，但不可靠，最终改用方法 A。

## bootless MagiskSU（已验证）

在方法 A 得到完整 caps 的 uid=0 后，不需要改 boot、不需要解锁 BL：

1. 解包 Magisk v30.7 APK 的 `lib/arm64-v8a/*`（改名为 magisk、magiskpolicy、magiskinit、magiskboot、busybox）
   及 `assets/*.sh`、`stub.apk`，推到 `/data/local/tmp/magisk/`。
2. 由全 caps root shell 执行 `magisk_setup.sh`：`MAGISKTMP=/debug_ramdisk` 挂 tmpfs；
   `magiskpolicy --live --magisk`；启动 `magiskd` 的 `--post-fs-data` / `--service` / `--boot-complete`。
3. 安装完整 Magisk App，首次 `su` 点允许；或用 `magisk --sqlite` 给 uid 2000 写入 ALLOW 策略。
4. 结果：`su -c id` 得到 uid=0 与 `CapEff/CapBnd=ffffffffffffffff`，magic-mount 出 `/product/bin/su`。

持久性：magiskd、live sepolicy、`/debug_ramdisk` 和 magic mount 全在 RAM，重启即消失；
没有 boot hook，未改任何分区，因此不会 bootloop。

## 关键地址 / 偏移（KPHYS=0xa8000000，链接地址）

| 符号 | 相对 `_text` 偏移 | 物理地址 |
|---|---:|---|
| `_stext` | 0x10000 | 0xa8010000 |
| `__do_sys_capset` | 0x1498cc | 0xa81498cc |
| `swapper_pg_dir` | 0x27d3000 | 0xaa7d3000 |
| `linux_banner` | 0x208cda0 | 0xaa08cda0 |
| `init_cred` | 0x2b5c738 | 0xaab5c738 |
| `init_task` | 0x2ba1f80 | 0xaaba1f80 |
| `selinux_state` | 0x2d020f8 | 0xaad020f8 |

物理地址换算：`PA = KPHYS + 偏移`。镜像头 `ARMd` 不在 RAM 中，定位内核应扫 `_stext` 的 `paciasp`
或 `linux_banner`，不要扫 `ARMd`。

## 目录

- [HANDOFF 附录 7–9 原文](../root-method/docs/handoff-appendix-7-9.md)（过程材料，留在磁盘不入库）：含完整步骤、
  缓存不一致分析、风险说明与当时的一键脚本清单。
- 原始 exploit 源码（`root.c`、`root2.c`、`root3`、`magisk_setup.sh` 等）已于清理时删除，
  当前不可运行；如确需复现，需按上述记录重写。
- 更早的 GPU 原语研究、失败方向和物理内存禁区见顶层 [`../HANDOFF.md`](../HANDOFF.md) 与
  [`../k70/AGENTS.md`](../k70/AGENTS.md)。
