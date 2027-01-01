# 复现指南

源码和构建产物不再随工作区保存；下列上游仓库与 commit 固定了最终路线使用的版本，可按本文从零重建。

## 锁定版本

| 组件 | 仓库 | commit |
|---|---|---|
| Linux 内核 | <https://github.com/zuwwik/vermeer-mainline> | `92487d38be6f94641899bc67c718685136dce14e` |
| U-Boot | <https://github.com/zuwwik/vermeer-u-boot> | `64346e43f5aefdd43906869cc91ffb89e8e6c2f7` |
| mkbootimg | <https://android.googlesource.com/platform/system/tools/mkbootimg> | `d2bb0af5ba6d3198a3e99529c97eda1be0b5a093` |
| vermeer-userspace（`rootfs-kit`） | <https://github.com/zuwwik/vermeer-userspace> | `763f1da8e96d6ed32fff00eaf80083a0ed038d46` |
| vermeer-audio | <https://github.com/zuwwik/vermeer-audio> | `fa412609f4790ee0d0292956dced690243e55b19` |
| qbootctl | <https://github.com/linux-msm/qbootctl> | `39a6e6daaf029fb0a083777679a15ea2c18f72de` |

取源码时使用浅克隆并检出对应 commit，例如：

```sh
git init u-boot
git -C u-boot remote add origin https://github.com/zuwwik/vermeer-u-boot.git
git -C u-boot fetch --depth 1 origin 64346e43f5aefdd43906869cc91ffb89e8e6c2f7
git -C u-boot checkout --detach FETCH_HEAD
```

## 补丁

U-Boot 补丁在 [`patches/`](patches/)，用途见 [`source-patches.md`](source-patches.md)。最终 A 槽不经过 U-Boot；补丁用于 LUN0 重分区时的临时 auto-UMS 和 B 槽诊断救援。

## U-Boot 构建

在 U-Boot 源码目录下应用所需补丁，再执行（主机 OpenSSL 4.x 需要 `OPENSSL_ENGINE_STUBS`）：

```sh
HOSTCFLAGS=-DOPENSSL_ENGINE_STUBS \
python3 tools/vermeer/build.py \
  --output ../../build/u-boot/output \
  --dist ../../build/u-boot/dist \
  --cross-compile aarch64-elf- \
  --jobs 12 \
  --mkbootimg ../../mkbootimg/mkbootimg.py
```

## Linux 内核构建

```sh
export ARCH=arm64 CROSS_COMPILE=aarch64-elf- KBUILD_BUILD_USER=zuwwiks LOCALVERSION=
make O=out defconfig
make O=out sm8550.config
make O=out -j12 Image.gz dtbs modules
```

产物为 `out/arch/arm64/boot/Image.gz`（`7.2.0-vermeer-stable`）和
`out/arch/arm64/boot/dts/qcom/sm8550-xiaomi-vermeer.dtb`。

## Debian rootfs

- 使用 `debootstrap --arch=arm64 --foreign trixie` 建立 Debian 13.8 arm64 rootfs，再安装 `systemd`、`systemd-sysv`、`udev`、`kmod`、OpenSSH、WiFi 固件等。
- 最终持久安装到 LUN0 的 `root` 分区（ext4）；`vermeer-userspace` 的 `rootfs-kit`（commit `763f1da8`）提供固件加载、systemd 服务、qbootctl 和相关补丁。
- 桌面：安装 Debian trixie 的 `phosh` 0.46，启用 `phosh.service`（tty7 自动登录用户 `acd407`），`/etc/phosh/phoc.ini` 将 DSI-1 设为 2× 缩放（逻辑 720×1600）；WiFi 交由 NetworkManager 管理，USB 串口 gadget 不再启用。
- 硬件功能：GPU/Vulkan 使用 Mesa/Turnip；ADSP/CDSP 固件、音频拓扑/UCM 与固件来自 `vermeer-audio`（commit `fa412609`）和 `vermeer-userspace`；CPU/GPU 电源档位使用 `vermeer-userspace` 中的 `power-profiles-daemon` 补丁。
- `a740_zap.mbn` 必须使用 Vermeer 的 OEM 签名版本（例如 `mint1246/proprietary_vendor_xiaomi_vermeer` 中的版本），通用的 linux-firmware 版本会导致加载失败。

## A 槽直启镜像

用 `mkbootimg` 和上述内核/DTB 生成：

- `boot_a`：Android boot image v2，包含 `Image.gz`、mainline DTB 和 Debian initramfs；
- `vendor_boot_a`：包含 mainline DTB 的最小 vendor_boot；
- `init_boot_a`：同一个 Debian initramfs；
- 设备树分区 `dtbo`：使用 vermeer 的正确设备树（不要使用 K60 Pro 改包的 dtbo）。

initramfs 负责挂载 LUN0 的 `root` 分区并 `switch_root` 到 Debian；B 槽保留诊断救援 U-Boot。
