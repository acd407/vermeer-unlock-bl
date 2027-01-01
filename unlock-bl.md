# Redmi K70 (vermeer) — Bootloader 解锁过程

> **这套解锁方法不是原创的。** 解锁流程、降级固件、修改版 GPT 和 `unlock.img` 都来自第三方社区仓库
> [`18xjul08/xiaomi_ubl`](https://github.com/18xjul08/xiaomi_ubl) 与
> [`18xjul08/xiaomi_eng_rom`](https://github.com/18xjul08/xiaomi_eng_rom)。
> 本文记录的是：在一台 Redmi K70（`vermeer`）上按这些包执行的过程、把 Windows `flash_all.bat` 步骤换成
> Linux `fastboot` 命令的做法，以及实际遇到的坑。

**测试结果**：`fastboot getvar unlocked` 返回 `yes`。解锁后 Android 无法启动并退回 fastboot，
之后该测试机转向 Linux。不要在已经解锁的设备上重复执行，也不要运行 `fastboot oem lock` 或
`fastboot flashing lock`。

## 上游仓库与解锁包

| 包 | 上游仓库 / release | 用途 |
|---|---|---|
| `K70_UBL.7z` | [`xiaomi_ubl`](https://github.com/18xjul08/xiaomi_ubl)，release `ublxiaomi` | B1/B2 工厂 ABL、B3 降级固件、B4 修改版 GPT + `unlock.img`、B5 官方 GPT |
| `K70_6SPro_ENG_FIX.zip` | [`xiaomi_eng_rom`](https://github.com/18xjul08/xiaomi_eng_rom)，release `engmini` | K70/Pad 6S Pro 的降级工程包，带 anti-rollback 检查；本次实际用于 B3 步骤 |
| `8gen2.7z` | [`xiaomi_ubl`](https://github.com/18xjul08/xiaomi_ubl)，release `ublxiaomiv2` | 8 Gen 2 EDL/9008 兜底工具；fastboot/ADB 路线不需要 |

这些是第三方社区包，不是小米官方工具，也没有经过逐行审计。使用前应自行核对哈希、确认机型；本次使用的哈希记录在原始档案中（这里不随仓库发布）。

## 包内流程

上游包的 `flash_all.bat` 把解锁分成 B1–B5 几个阶段：

- **B1/B2**：进入 fastboot 并注入 `nokaslr` + `permissive` 启动参数取得临时 root，然后通过 root 把 8 MiB 工厂
  `abl.elf`（sha256 `3253fa76d06833819bd612c12b052c5df71342a145797a0906412ad1cd04c602`）写入 `abl_a`/`abl_b`。
- **B3**：刷入 2022-12-15 前后的降级固件（旧签名 ABL/XBL/TZ 等），让后续的 unlock payload 可用。
- **B4**：刷修改版 LUN4 GPT（移除 `vbmeta_a/b`、`qupfw_a/b` 条目），再 `fastboot boot unlock.img` 写入解锁状态。
- **B5**：刷回包内官方 GPT，恢复分区表。

## 实际执行过程

1. **前置检查与备份**：确认 `product=vermeer`、`current-slot=a`、`unlocked=no`、`fastboot getvar anti=1`；
   备份解锁前固件分区、设备唯一分区以及 LUN4 GPT 的主/备扇区。上游包的降级脚本会擦除 `userdata`，
   个人数据必须另行备份。
2. **取得临时 root**：本次没有走上游 B1/B2 里依赖厂商服务的 root 路径——该路径要求 uid 2000 调用
   `miui.mqsas.IMQSNative`，在这台 HyperOS 1.0 上被拒绝。改用 GPU 漏洞取得临时 root，方法见
   [`root-method.md`](root-method.md)。
3. **工厂 ABL**：用 root shell 把 `K70_UBL_key/B1_2/abl.elf` `dd` 到 `abl_a` 和 `abl_b`，回读 sha256 校验一致。
4. **B3 降级**：使用 `K70_6SPro_ENG_FIX.zip`（而不是通用的 `K70_UBL/B3` 脚本），把其中的 `flash_all.bat`
   翻译成 Linux `fastboot` 命令执行。刷完后 fastboot 显示 `product: socrates`，这是 K60 Pro 改包的预期现象。
5. **B4 解锁**：`fastboot flash partition:4 gpt_both4.bin`，再 `fastboot boot unlock.img`。过程中屏幕显示异常，
   等待约 10 秒后强制进 bootloader；此时 `fastboot getvar unlocked` 为 `yes`。
6. **B5 恢复 GPT**：按包内 B5 刷回官方 GPT。
7. **恢复原始 boot 链**：从解锁前备份恢复原始 ABL、XBL、boot/vendor_boot/init_boot、misc 等，擦除
   `userdata` 和 `metadata`。
8. **修正设备树**：K60 Pro 改包写入的 dtbo 不是 vermeer 的设备树，导致 Android 和 Linux 都无法引导。
   最终把设备树分区重刷为 vermeer 正确的 dtbo 后才成功引导。

## 踩过的坑（该测试机特有）

- **B5 官方 GPT 清掉了 A/B slot 属性**：刷回上游 B5 GPT 后 `slot-retry-count`、`slot-successful` 等属性丢失，
  导致 Android 启动后退回 fastboot。用解锁前备份的 LUN4 GPT 主/备扇区重建了精确的原始 GPT
  （`gpt_both4_current.bin`）并刷回，slot 状态恢复。上游 B5 的 GPT 与该测试机 GPT 在分区名和边界上相同，
  但属性标志不同，**不是逐字节还原**。
- **设备树分区错误是引导失败的关键原因**：K60 Pro 改包中的 dtbo 不是 vermeer 的设备树，导致 Android 和
  Linux 都无法引导。最终把设备树分区重刷为 vermeer 正确的 dtbo 后才成功引导。早期曾怀疑是“只按分区恢复、
  未刷完整官方 ROM”导致 Android 无法启动，但真正阻塞点是设备树分区；找到并重刷正确的 dtbo 后才解决。
  解锁本身是成功的，解锁状态保存在 RPMB 中，与能否引导无关。
- **通用 B3 脚本没有 anti 检查**：`K70_UBL/B3/flash_all.bat` 不检查 anti，`K70_6SPro_ENG_FIX` 会检查。
  anti > 1 时使用降级包属于经典硬砖场景。
- **包是 K60 Pro 改的**：完成后 `product` 显示 `socrates`；该测试机是 `vermeer`，不要与 K70 Pro（`manet`）混淆。
- **不要用 B3/B5 的 GPT 覆盖该测试机 LUN0**，也不要用 B5 的 GPT 覆盖 LUN4；恢复 LUN4 只用备份重建的那一份。
- **第三方 root 路径不可用**：B1/B2 的 `mqsas` 路径在该测试机被 uid 门拦住，必须准备替代 root 方法（本文用 GPU 漏洞）。

## 解锁前的关键备份

- 固件分区与设备唯一分区：`abl`、`xbl`、`xbl_config`、`boot`、`vendor_boot`、`init_boot`、`dtbo`、`vbmeta`、
  `persist`、`modemst1/2`、`fsg`、`devinfo`、`frp`、`cdt` 等。
- LUN4 GPT 的原始主、备扇区，分区清单与 SHA-256 哈希，以及根据这两份扇区重建的 `gpt_both4_current.bin`。

这些备份和第三方解锁包都不包含在本仓库中。

## 参考

- `18xjul08/xiaomi_ubl`：<https://github.com/18xjul08/xiaomi_ubl>（release `ublxiaomi`、`ublxiaomiv2`）
- `18xjul08/xiaomi_eng_rom`：<https://github.com/18xjul08/xiaomi_eng_rom>（release `engmini`）
- 上游指南（XDA 帖）明确说明 K70/Pad 6S Pro 包由 K60 Pro 改包而来，专用工程包仍在寻找中。
