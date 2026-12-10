# OpenWrt firmware for the GL.iNet GL-MT6000

This repository builds firmware for the GL-MT6000 from [Lean's LEDE](https://github.com/coolsnowwolf/lede). The image includes PassWall2 with both Xray and sing-box, along with AdGuard Home, SmartDNS, and ZeroTier. The default LAN address on a fresh configuration is `192.168.88.1`.

## Download the firmware

Open the latest release and download the file ending in `-glinet_gl-mt6000-squashfs-sysupgrade.bin` for an OpenWrt sysupgrade. The project keeps the three most recent published releases. [GitHub Releases](https://github.com/insomniacdoll/actions-gl-mt6000-lede/releases)

Each successful workflow run also provides two artifacts. `OpenWrt_firmware_…` contains the firmware and its accompanying files. `OpenWrt_bin_…` contains the full build output, including compiled packages.

## Run a build

GitHub Actions is scheduled to build every Thursday at 00:00 UTC (08:00 in Shanghai). To start a build manually, open **Actions → Build OpenWrt**, choose **Run workflow**, select `master`, and confirm. [Build workflow](https://github.com/insomniacdoll/actions-gl-mt6000-lede/actions/workflows/build-openwrt.yml)

Each run fetches the latest LEDE `master` and updates the package feeds. LuCI tracks `openwrt-25.12`, and the official PassWall packages feed tracks `main`. The workflow checks the resolved configuration after `make defconfig`, then verifies the network packages in the GL-MT6000 manifest before uploading the firmware. The firmware directory includes the resolved `config.full` alongside `config.buildinfo`.

## Firewall and per-device limits

The profile uses firewall4 and nftables for PassWall2 transparent proxying. It retains ipset support for existing DNS rules. After upgrading with saved settings, check that PassWall2 prefers nftables and enable only one transparent proxy at a time.

HQoS replaces the old QoS service and starts disabled on a fresh install. Use `hqos status` to check which backend is available. The MediaTek backend requires the kernel's `/sys/kernel/debug/hnat/hqos_clients` interface and active native PPE offload. Disable hardware flow offloading before using the CPU backend. Recreate any old QoS limits in HQoS and test them with a single client first.

## Customize a build

| File | What to change |
| --- | --- |
| [`.config`](.config) | Device profile, root filesystem size, and built-in packages. The current target is `mediatek/filogic` with a 448 MiB root filesystem partition setting. |
| [`feeds.conf.default`](feeds.conf.default) | Package feed sources and tracking branches. |
| [`diy-part1.sh`](diy-part1.sh) | Custom commands to run before the feed update. |
| [`diy-part2.sh`](diy-part2.sh) | Custom commands to run after feed installation, including the default LAN address change. |
| [`build-openwrt.yml`](.github/workflows/build-openwrt.yml) | Build schedule, configuration checks, artifacts, and release settings. |

## License

The build automation is based on P3TERX's Actions-OpenWrt template and is distributed under the MIT License. [Original template](https://github.com/P3TERX/Actions-OpenWrt) · [License](LICENSE)
