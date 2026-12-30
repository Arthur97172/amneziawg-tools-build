**English** | [中文](README.md)

# amneziawg-tools OpenWrt Core Builder

This repository automatically checks for new official amneziawg-tools releases every three days.
> Upstream source: <https://github.com/amnezia-vpn/amneziawg-tools>  
> OpenWrt packaging files: <https://github.com/amnezia-vpn/amneziawg-openwrt>

When a new version is detected, the workflow automatically:

1. Fetches the latest amneziawg-tools source code
2. Cross-compiles static musl binaries for OpenWrt devices
3. Packages `awg`, `amneziawg_watchdog` and `amneziawg.sh` (netifd protocol helper)
4. Publishes a GitHub Release for each supported architecture together with `SHA256SUMS`

Designed to work together with:

👉 https://github.com/Arthur97172/luci-app-amneziawg

The LuCI app can update amneziawg-tools online from **Overview → Core operations**, without rebuilding the firmware.

### Features

- Automatic amneziawg-tools version monitoring
- Automatic static musl cross-compilation for OpenWrt
- Automatic GitHub Release publishing with checksum files
- Online core updates from LuCI on the device
- Wide architecture support
- Netifd protocol helper supports AmneziaWG 2.x/3.x options (S3/S4, I1-I5, RandomTrailers, etc.)

### Supported Architectures

| Architecture | Package | Build method |
|-------------|---------|---------|
| x86_64 | amneziawg-tools_*_linux-x86_64.tar.gz | Zig + musl |
| aarch64 | amneziawg-tools_*_linux-aarch64.tar.gz | Zig + musl |
| armv7l | amneziawg-tools_*_linux-armv7l.tar.gz | Zig + musl |
| mips-softfloat | amneziawg-tools_*_linux-mips-softfloat.tar.gz | OpenWrt toolchain |
| mipsel-softfloat | amneziawg-tools_*_linux-mipsel-softfloat.tar.gz | OpenWrt toolchain |
| mips64-softfloat | amneziawg-tools_*_linux-mips64-softfloat.tar.gz | Zig + musl |
| mips64el-softfloat | amneziawg-tools_*_linux-mips64el-softfloat.tar.gz | Zig + musl |
| riscv64 | amneziawg-tools_*_linux-riscv64.tar.gz | Zig + musl |
| loongarch64 | amneziawg-tools_*_linux-loongarch64.tar.gz | Zig + musl |

> 32-bit MIPS is built with the official OpenWrt 24.10 musl toolchain; other architectures use Zig 0.14.1 musl targets with static linking.

### Archive Contents

```
amneziawg-tools_<version>_linux-<arch>/
├── awg                  # amneziawg-tools main program, installed as /usr/bin/awg
├── amneziawg_watchdog   # dynamic endpoint watchdog, installed as /usr/bin/amneziawg_watchdog
├── amneziawg.sh         # OpenWrt netifd protocol helper, installed as /lib/netifd/proto/amneziawg.sh
├── COPYING              # Upstream GPL-2.0 license
└── LICENSE
```

### Manual Trigger

Open **Build amneziawg-tools Core → Run workflow** on GitHub Actions, tick `force_build` to ignore version detection and rebuild/publish.

---

## Related Projects

- LuCI App: https://github.com/Arthur97172/luci-app-amneziawg
- Upstream source: https://github.com/amnezia-vpn/amneziawg-tools
- OpenWrt packaging: https://github.com/amnezia-vpn/amneziawg-openwrt

## License

[GPL-2.0](LICENSE) (`amneziawg.sh` comes from amneziawg-openwrt and is licensed under Apache-2.0)
