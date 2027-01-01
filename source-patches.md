# Redmi K70 (vermeer) 源码补丁

本仓库只保存 Linux 适配过程中对上游源码的补丁。上游源码仓库：

- Linux 内核：<https://github.com/zuwwik/vermeer-mainline>
- U-Boot：<https://github.com/zuwwik/vermeer-u-boot>
- 用户空间：<https://github.com/zuwwik/vermeer-userspace>
- Android mkbootimg：<https://android.googlesource.com/platform/system/tools/mkbootimg>

最终 A 槽直接启动 mainline 内核，不经过 U-Boot。下列 U-Boot 补丁用于 LUN0 重分区时临时加载 auto-UMS，以及 B 槽诊断救援和调试；它们不属于 A 槽的最终启动链。

## 补丁

| 文件 | 用途 |
|---|---|
| `patches/vermeer-auto-ums-test.patch` | U-Boot auto-UMS：`fastboot boot` 启动后暴露 LUN0，供主机读取/写入 GPT |
| `patches/vermeer-bootmenu-3.patch` | U-Boot 启动菜单（第 3 版，3 秒等待） |
| `patches/vermeer-debian-embed-fit.patch` | 在 U-Boot 中嵌入 Debian 启动用 FIT 镜像（U-Boot 方案使用） |
| `patches/vermeer-debug-usb-console.patch` | U-Boot 调试 USB 控制台 |
| `patches/vermeer-diag-embed-fit.patch` | 诊断/救援 U-Boot 镜像嵌入 FIT（B 槽救援） |
| `patches/vermeer-logshell-usb-console.patch` | 诊断 log shell 的 USB 控制台 |

补丁用于记录源码修改和重建参考。完整构建记录和产物不随本仓库发布。
