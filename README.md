[English](README.en.md) | **中文**

# amneziawg-tools OpenWrt Core Builder

## 中文说明

本项目每三天自动检查 AmneziaWG 官方是否发布新版本 amneziawg-tools。
> 官方源码：<https://github.com/amnezia-vpn/amneziawg-tools>  
> OpenWrt 打包文件来源：<https://github.com/amnezia-vpn/amneziawg-openwrt>

当检测到新版本时，将自动：

1. 获取最新 amneziawg-tools 源码
2. 交叉编译适用于 OpenWrt 设备运行的静态 musl 二进制文件
3. 打包 `awg`、`amneziawg_watchdog` 和 `amneziawg.sh`（netifd 协议脚本）
4. 自动发布对应架构的 GitHub Release，并生成 `SHA256SUMS`

配合以下 LuCI 插件使用：

👉 https://github.com/Arthur97172/luci-app-amneziawg

在插件的「概况 → 核心操作」中即可在线更新 amneziawg-tools，无需重新编译固件。

### 功能特点

- 自动检测 amneziawg-tools 新版本
- 自动交叉编译 OpenWrt 可用的静态 musl 二进制
- 自动发布 GitHub Release 与校验文件
- 支持设备端 LuCI 在线更新
- 支持多种 OpenWrt 主流架构
- 协议脚本支持 AmneziaWG 2.x/3.x 参数（S3/S4、I1-I5、RandomTrailers 等）

### 支持架构

| 架构 | 包名 | 编译方式 |
|-------------|---------|---------|
| x86_64 | amneziawg-tools_*_linux-x86_64.tar.gz | Zig + musl |
| aarch64 | amneziawg-tools_*_linux-aarch64.tar.gz | Zig + musl |
| armv7l | amneziawg-tools_*_linux-armv7l.tar.gz | Zig + musl |
| mips-softfloat | amneziawg-tools_*_linux-mips-softfloat.tar.gz | OpenWrt 工具链 |
| mipsel-softfloat | amneziawg-tools_*_linux-mipsel-softfloat.tar.gz | OpenWrt 工具链 |
| mips64-softfloat | amneziawg-tools_*_linux-mips64-softfloat.tar.gz | Zig + musl |
| mips64el-softfloat | amneziawg-tools_*_linux-mips64el-softfloat.tar.gz | Zig + musl |
| riscv64 | amneziawg-tools_*_linux-riscv64.tar.gz | Zig + musl |
| loongarch64 | amneziawg-tools_*_linux-loongarch64.tar.gz | Zig + musl |

> 32 位 MIPS 使用 OpenWrt 24.10 官方 musl 工具链编译；其余架构使用 Zig 0.14.1 的 musl 目标静态编译。

### 压缩包内容

```
amneziawg-tools_<版本>_linux-<架构>/
├── awg                  # amneziawg-tools 主程序，安装为 /usr/bin/awg
├── amneziawg_watchdog   # 动态端点监控脚本，安装为 /usr/bin/amneziawg_watchdog
├── amneziawg.sh         # OpenWrt netifd 协议脚本，安装为 /lib/netifd/proto/amneziawg.sh
├── COPYING              # 上游 GPL-2.0 许可证
└── LICENSE
```

### 手动触发

在 GitHub Actions 页面选择 **Build amneziawg-tools Core → Run workflow**，勾选 `force_build` 可忽略版本检测强制重新编译并发布。

---

## 相关项目

- LuCI 插件：https://github.com/Arthur97172/luci-app-amneziawg
- 上游源码：https://github.com/amnezia-vpn/amneziawg-tools
- OpenWrt 打包：https://github.com/amnezia-vpn/amneziawg-openwrt

## 许可证

[GPL-2.0](LICENSE)（`amneziawg.sh` 来自 amneziawg-openwrt，遵循 Apache-2.0）
