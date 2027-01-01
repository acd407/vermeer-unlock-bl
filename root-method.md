# Redmi K70 (vermeer) — Android 临时 Root 方法

本文记录在一台 BL 锁定、未修改 boot 的 Redmi K70 上取得 Android 临时 root 的实测方法。
测试设备运行 HyperOS 1.0.20.0.UNKCNMX、Android 14、Linux 5.15.123。
之后该设备完成了 BL 解锁并转向 Debian Linux，本文仅作为历史方法记录。

## 适用环境（实测）

| 项目 | 值 |
|---|---|
| 机型 / SoC | Redmi K70 (`vermeer`) / SM8550，Adreno 740 |
| 系统 / 内核 | HyperOS OS1.0.20.0.UNKCNMX，Android 14，Linux 5.15.123 |
| 漏洞 | CVE-2025-21479（Adreno A7xx SMMU 微码缺陷）→ GPU 任意物理读写 |
| 关键注入 | `fastboot oem set-gpu-preemption 0 nokaslr androidboot.selinux=permissive` |
| 内核物理基址 | `KPHYS = 0xa8000000`（关闭 KASLR 后跨重启稳定） |
| 内核虚拟基址 | `_text = 0xffffffc008000000` |

## 方法 A：改代码，由 CPU 写 cred（已验证可靠）

1. 以 `nokaslr` + `androidboot.selinux=permissive` 启动，确认 KASLR 已关闭。
2. 用 `dma_heap` 独占一块带已知物理基址的 CMA 内存作锚点，建立伪造 SMMU 表，获得稳定的 GPU 物理读写。
3. GPU 把 cred shellcode 写到 `__do_sys_capset`（物理地址 `0xa81498cc`，19 个字），
   并把 `selinux_state`（物理地址 `0xaad020f8`）写 0。
4. 调用 `capset(NULL, NULL)`，内核执行 shellcode，把当前进程的 uid/gid 和 caps 改为 root。

可靠性来自：**真正写 cred 的是 CPU**，不存在 GPU 写与 CPU 读缓存不一致的问题。
副作用：`__do_sys_capset` 会被永久修改，任何进程调用 capset 都会触发 shellcode；
应在 patch 前保存原 19 字并在使用后恢复。

## 方法 B：纯数据改 cred（未打通）

遍历 `init_task.tasks` 找到自身进程并直接修改 `cred`。GPU 能读回 `cred.uid=0`，但 CPU 侧
`getuid()` 仍返回 2000，卡在 GPU/SMMU 写与 CPU 缓存不一致。后来曾侥幸成功一次，但不可靠，最终改用方法 A。

## bootless MagiskSU（已验证）

在方法 A 得到完整 caps 的 uid=0 后，不需要修改 boot，也不需要解锁 BL：

1. 解包 Magisk v30.7 APK 的 `lib/arm64-v8a/*`（改名为 magisk、magiskpolicy、magiskinit、magiskboot、busybox）
   及 `assets/*.sh`、`stub.apk`，推到 `/data/local/tmp/magisk/`。
2. 由全 caps root shell 执行 Magisk 的启动流程：`MAGISKTMP=/debug_ramdisk` 挂 tmpfs；
   `magiskpolicy --live --magisk`；启动 `magiskd` 的 `--post-fs-data`、`--service`、`--boot-complete`。
3. 安装完整 Magisk App，首次 `su` 时在设备上允许；或用 `magisk --sqlite` 给 uid 2000 写入 ALLOW 策略。
4. 结果：`su -c id` 得到 uid=0 与 `CapEff/CapBnd=ffffffffffffffff`，magic-mount 出 `/product/bin/su`。

持久性：magiskd、live sepolicy、`/debug_ramdisk` 和 magic mount 全在 RAM 中，重启即消失；
没有 boot hook，未修改任何分区，因此不会导致 bootloop。

## 关键地址 / 偏移（`KPHYS=0xa8000000`，链接地址）

| 符号 | 相对 `_text` 偏移 | 物理地址 |
|---|---:|---|
| `_stext` | 0x10000 | 0xa8010000 |
| `__do_sys_capset` | 0x1498cc | 0xa81498cc |
| `swapper_pg_dir` | 0x27d3000 | 0xaa7d3000 |
| `linux_banner` | 0x208cda0 | 0xaa08cda0 |
| `init_cred` | 0x2b5c738 | 0xaab5c738 |
| `init_task` | 0x2ba1f80 | 0xaaba1f80 |
| `selinux_state` | 0x2d020f8 | 0xaad020f8 |

物理地址换算：`PA = KPHYS + 偏移`。镜像头 `ARMd` 不在 RAM 中，定位内核应扫描 `_stext` 的 `paciasp`
或 `linux_banner`，不要扫描 `ARMd`。

## 其他踩坑记录

- kernel 符号地址以关闭 KASLR 后的链接地址为准；从 `_stext`（`KPHYS + 0x10000`）开始扫描。
- GPU 读原语需要用周期性地重建 GPU context 保持稳定；扫描应避开 hypervisor、modem、ADSP、bootloader
  保留区等物理内存禁区，否则可能直接触发 kernel panic。
- 通过 `adb shell` 执行的进程带 `no_new_privs`，改 cred 后 exec 会被拒绝；需要 root shell 时应使用方法 A。
- 这套方法没有持久化：所有修改都在 RAM 中，重启即恢复。

本仓库只保留方法说明，不包含原始 exploit 源码、shellcode 二进制或 Magisk 脚本。
