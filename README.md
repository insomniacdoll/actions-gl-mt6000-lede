# LEDE for GL.iNet GL-MT6000

GitHub Actions builds [Lean's LEDE](https://github.com/coolsnowwolf/lede) from `master` every Thursday at 00:00 UTC (08:00 in Shanghai). The GL-MT6000 uses the `glinet_gl-mt6000` profile on `mediatek/filogic`. The default LAN address is `192.168.88.1`.

## Build outputs

The workflow keeps the three latest [GitHub Releases](https://github.com/insomniacdoll/actions-gl-mt6000-lede/releases). In **Actions**, download `OpenWrt_firmware_*` for the firmware and metadata or `OpenWrt_bin_*` for the full build output, including compiled packages.

| File | Purpose |
| --- | --- |
| `*-glinet_gl-mt6000-squashfs-sysupgrade.bin` | Upgrade a compatible OpenWrt installation on the GL-MT6000. |
| `config.full` | Resolved build settings. |
| `*.manifest` | Packages included in the firmware. |

## Copy and customize

1. Fork the repository or copy all files, including `.config` and `.github/`. Enable GitHub Actions.
2. Edit [`.config`](.config) to select packages and set the root filesystem partition size (448 MiB by default). Review the [network package checks](.github/scripts/check-network.sh) when changing defaults.
3. Adjust the [package feeds](feeds.conf.default), [LAN address](diy-part2.sh) or [build schedule](.github/workflows/build-openwrt.yml).
4. Commit your changes to the default branch. Select **Actions → Build OpenWrt → Run workflow**.

## Main packages

- **Administration** — LuCI with Simplified Chinese translations, Argon, system statistics, ttyd and Wake-on-LAN.
- **Networking** — firewall4, nftables, dnsmasq-full, AdGuard Home, SmartDNS, HQoS, OpenVPN and ZeroTier.
- **Proxies** — PassWall2 with Xray and sing-box, OpenClash and HomeProxy.
- **File services** — aria2, rclone and vsftpd.

HQoS starts disabled. Run `hqos status` to check the available backend. Disable hardware flow offloading before using the CPU backend.

## Licence

The build scripts are based on [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) and use the [MIT Licence](LICENSE). LEDE and its packages retain their respective licences.
