# Xiaomi AX3000E with NSS offload

This repository is [kuncy7/openwrt-nss-edma](https://github.com/kuncy7/openwrt-nss-edma)
(OpenWrt with Qualcomm NSS offload for IPQ5018) with support for the Xiaomi AX3000E (RN07).
The original README of that tree follows below this section.

## Branches

| Branch | Mode | Use it for |
|---|---|---|
| `ax3000e-nss-ap` (default) | Access point. The switch runs without a CPU tag, so all four ports form one flat LAN. | Dumb APs behind another router. The author's production APs run this mode. |
| `ax3000e-nss` | Router. The switch uses the `yt921x-8021q` tagger from [kuncy7/openwrt-nss-edma#72](https://github.com/kuncy7/openwrt-nss-edma/pull/72), so `wan` is separate and NAT is offloaded. | Running the AX3000E as the main router. |

## Hardware

- Qualcomm IPQ5018 (2x Cortex-A53, 1.0 GHz), 256 MB RAM
- 64 MB SPI-NAND (FORESEE F35UQA512M)
- 4x 1 Gbit/s through a Motorcomm YT9215S switch
- IPQ5018 2.4 GHz 2x2 and QCN6122 5 GHz 2x2, 802.11ax

The case numbers the ports 1-4 and marks none as WAN; the vendor firmware picks the WAN port at
runtime. Here port 1 is `wan` and ports 2-4 are `lan2`-`lan4`. In the AP branch they are all one
LAN anyway.

## What is specific to this board

- The CPU link runs at 1000BASE-X, not the vendor's 2500BASE-X. At 2500BASE-X the switch drops
  part of the bursts the CPU sends towards a 1G port.
- MDC runs at 3.125 MHz, within the YT9215S limit of 4 MHz.
- MACs follow the vendor firmware: LAN from `0:art` offset 0x6, WAN from offset 0x0 (the label MAC).
- The NAND uses 4-bit ECC, set in the DTS, as the vendor bootloader writes it. The flash table
  entry uses the datasheet value (1 bit).
- The vendor bootloader boots `rootfs` or `rootfs_1` depending on U-Boot environment flags.
  bootcount confirms the booted bank, and sysupgrade writes `rootfs`.
- In AP mode, STP is off on `br-lan`. With no CPU tag the switch sends the bridge's own BPDUs back,
  and STP would keep the trunk blocked.

## Measured

On one unit, NSS firmware 12.5, Wi-Fi client linked at 2.4 Gbit/s (160 MHz, 2x2):

| Path | Branch | Result | Router CPU |
|---|---|---|---|
| Wi-Fi to wired, bridged | `ax3000e-nss-ap` | about 940 Mbit/s each way (1 Gbit/s wire limit) | near idle, NSS core ~3% |
| Wi-Fi to WAN, routed and NATed | `ax3000e-nss` | 935 Mbit/s up, 898 Mbit/s down | 1-7% |
| Wi-Fi to the router itself | `ax3000e-nss-ap` | 500-650 Mbit/s | both cores busy; host-terminated traffic is not offloaded |

Not tested yet: wired LAN to WAN routing, PPPoE, multi-day stability.

## Building

Follow **Building** in the original README below. In `make menuconfig`, choose target `qualcommax`,
subtarget `ipq50xx`, profile **Xiaomi AX3000E**, and set `nss-tools-dwmac` to `<*>`.

## Installing

From the stock firmware:

1. Get SSH access, for example with [xmir-patcher](https://github.com/openwrt-xiaomi/xmir-patcher).
2. Write `...-squashfs-factory.ubi` to the bank that is not running. With `flag_boot_rootfs=0` that is
   `rootfs_1`: `ubiformat /dev/mtdX -y -f <image>`, where mtdX is `rootfs_1` in `/proc/mtd`.
3. Boot that bank once, and OpenWrt confirms the boot:

   ```
   nvram set flag_boot_rootfs=1
   nvram set flag_last_success=0
   nvram set flag_try_sys1_failed=0
   nvram set flag_try_sys2_failed=0
   nvram set flag_ota_reboot=1
   nvram unset flag_boot_success
   nvram commit
   reboot
   ```

From an earlier build of this repository, run `sysupgrade` with the sysupgrade image, in the
foreground, keeping settings. Check first that `/etc/fw_env.config` exists. Without it the upgrade
writes the image but cannot switch the boot bank. Builds before the port rename used other port
names. A one-time migration in `ax3000e-nss-ap` rewrites a kept config and keeps the unit's MAC.

The router branch uses a different topology. Install it with a fresh config (`sysupgrade -n`),
not over an AP config.

## Known issues

- **256 MB is tight.** About 20-35 MB stays available with Wi-Fi offload on. Do not add large
  packages.
- **Root has no password and Wi-Fi is off** after a fresh install, as in OpenWrt. Set a password
  first.
- **PAUSE frames.** If a wired device sends Ethernet PAUSE frames (some USB adapters do), the switch
  cannot pass them on to the CPU link and drops traffic towards that port, so uploads to it collapse.
  Turning PAUSE off on that port fixes it. This needs the full `ethtool`:
  `ethtool -A <port> autoneg off rx off tx off`.

## Credits

- [kuncy7/openwrt-nss-edma](https://github.com/kuncy7/openwrt-nss-edma) and the NSS feed: the IPQ5018
  NSS port this builds on.
- Julius Bairaktaris: the NSS-on-upstream-ethernet work it descends from.
- Anton ([ExtremeBoy](https://github.com/ExtremeBoy)): the `yt921x-8021q` tagger
  ([#72](https://github.com/kuncy7/openwrt-nss-edma/pull/72)), used unchanged in the router branch.
- Georg Seema: the ath11k RX fragment-cache patch for 256 MB boards.

Parts of the AX3000E work and this README were written with an AI coding assistant (Claude) and
tested on the hardware.

---

# OpenWrt with NSS hardware offload for IPQ50xx (IPQ5018)

This is OpenWrt main with Qualcomm NSS hardware offload for IPQ5018
routers. The NSS firmware runs on top of the upstream `stmmac` ethernet
driver on kernel 6.18, and the switch keeps its DSA driver. It does not use
the out-of-tree `qca-nss-dp` and `qca-ssdk` drivers.

Offloaded: IPv4 NAT and routing through ECM, PPPoE, 802.1Q VLAN and
VLAN-aware bridges, the NSS qdiscs for SQM, and ath11k Wi-Fi offload. It is
validated on the GL.iNet GL-B3000 and the TP-Link Archer AX55 v1, and users
run it on more IPQ5018 boards.

Everything else is in **[README.ipq50xx.md](README.ipq50xx.md)**: what the
commits are, how to build, how the plane comes up, the two topologies, the
support matrix, the boards, and how to port another IPQ5018 board.

- Prebuilt images are on the
  [Releases page](https://github.com/kuncy7/openwrt-nss-edma/releases).
- The NSS packages (driver, ECM, qdiscs, firmware) are in the
  [kuncy7/nss-packages](https://github.com/kuncy7/nss-packages/tree/ipq50xx-rebase)
  feed, branch `ipq50xx-rebase`. `feeds.conf.default` already names it.
- Discussion and test reports are in the
  [forum thread](https://forum.openwrt.org/t/ipq5018-nss-offload-on-kernel-6-18-with-the-upstream-ethernet-stack-gl-b3000/253014).

## Where this tree comes from

The tree is a fork of Julius Bairaktaris's `nss-edma-rework`: OpenWrt main
with the vendor NSS stack (`qca-nss-drv`, ECM, the NSS qdiscs, ath11k
offload) on the upstream `qca_edma` and `qca_ppe` drivers of IPQ807x and
IPQ60xx. The IPQ5018 port is layered on it. The idea is the same, the
ethernet driver and the glue module are different.

In October 2026 that project became
[PPE-NSS](https://github.com/JuliusBairaktaris/openwrt-ppe-nss): NSS offload
without the vendor stack, with the wired traffic in the hardware PPE. Its
vendor-stack line is archived. IPQ5018 has no PPE, and its wired
acceleration is the NSS firmware itself, so this branch stays on the vendor
stack and carries that line by itself from here on. There is no upstream of
it left to sync with. The base is `nss-edma-rework` as it was archived under
the `vendor-nss-archive` tag, which sits on OpenWrt main of 9 October 2026.

The IPQ807x and IPQ60xx parts of that line are still in the tree as they
were, but nothing here builds or tests them. For those SoCs use
[openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss).

## Branches

| Branch | What |
|---|---|
| `c3po-tag-8021q` | The default branch. Pull requests go here. |
| `ipq50xx-rebase` | Frozen on 2026-09-17. It proved that the offload works with the upstream ethernet driver. |
| `ipq50xx-nss` | Archive of the series before the rebase. |
| `julius-archive/vendor-nss-archive` | The base of the default branch: `nss-edma-rework` at its `vendor-nss-archive` tag. |
| `julius-archive/nss-edma-rework` | The final state of `nss-edma-rework`, with its archive notice. |
| `julius-archive/nss-edma-7.3-vendor-20261011` | The vendor stack with the 7.3 testing kernel. |

The feed has the matching branches (`julius-archive/vendor-nss-archive`,
`julius-archive/edma-nss`, `julius-archive/edma-nss-7.3-feed-20261011`) and
a copy of the pinned source archives in its `nss-source-tarballs` release.
[kuncy7/mac80211-nss-staging](https://github.com/kuncy7/mac80211-nss-staging)
is a fork of the repository the mac80211 NSS patch series was exported
from. The `julius-archive` branches are kept as they were and take no
changes.

## Building

```sh
git clone https://github.com/kuncy7/openwrt-nss-edma.git
cd openwrt-nss-edma
./scripts/feeds update -a && ./scripts/feeds install -a
make menuconfig   # qualcommax/ipq50xx, nss-tools-dwmac as <*>
make -j$(nproc)
```

The *Quick start* section of [README.ipq50xx.md](README.ipq50xx.md) has the
details and the checks worth doing on a fresh image.

## Acknowledgements

- [Julius Bairaktaris](https://github.com/JuliusBairaktaris) for the tree
  this is layered on, and for the idea of running NSS on the upstream
  drivers. His work can be supported through
  [GitHub Sponsors](https://github.com/sponsors/JuliusBairaktaris) or
  [PayPal](https://paypal.me/JuliusBairaktaris).
- [George Moussalem](https://github.com/georgemoussalem) for the ipq50xx
  target and the upstream stmmac and uniphy conversion.
- [Robert Marko (robimarko)](https://github.com/robimarko) for maintaining the
  OpenWrt qualcommax target.
- [qosmio](https://github.com/qosmio/openwrt-ipq) for the NSS packaging and
  firmware tarballs the feed builds on.
- Qualcomm and CodeLinaro for the open-source NSS host components.

The people who tested, reported and contributed boards are named in
[README.ipq50xx.md](README.ipq50xx.md).

## License

GPL-2.0, see [LICENSE](LICENSE). The NSS components keep their upstream
licenses.
