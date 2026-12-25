<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/olliemaller/joyhome-knx-kernel/main/images/banner-dark.png">
    <img src="https://raw.githubusercontent.com/olliemaller/joyhome-knx-kernel/main/images/banner.png" alt="JoyHome KNX Kernel" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/olliemaller/joyhome-knx-kernel/releases"><img src="https://img.shields.io/github/v/release/olliemaller/joyhome-knx-kernel?style=for-the-badge&color=FFFFFF&labelColor=000000" alt="Release"></a>
  <a href="https://github.com/olliemaller/joyhome-knx-kernel/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/olliemaller/joyhome-knx-kernel/build.yml?branch=main&style=for-the-badge&label=build&labelColor=000000" alt="Build"></a>
  <img src="https://img.shields.io/badge/Linux-6.18%20LTS-FFFFFF?style=for-the-badge&logo=linux&logoColor=white&labelColor=000000" alt="Linux 6.18 LTS">
  <a href="https://github.com/olliemaller/joyhome-knx-kernel/blob/main/LICENSE"><img src="https://img.shields.io/badge/licence-GPL--2.0-FFFFFF?style=for-the-badge&labelColor=000000" alt="Licence: GPL-2.0"></a>
  <a href="https://maller.com.au/projects/joyhome-knx-kernel/"><img src="https://img.shields.io/badge/Read-the%20write--up-FFFFFF?style=for-the-badge&labelColor=000000" alt="Read the write-up"></a>
  <a href="https://maller.com.au/"><img src="https://img.shields.io/badge/Site-maller.com.au-FFFFFF?style=for-the-badge&labelColor=000000" alt="maller.com.au"></a>
</p>

<p align="center">
  <b>Linux 6.18 LTS for the JoyHome "KNX HOME SERVER".</b><br>
  An Orange Pi CM4 v1.4 (Rockchip RK3566) on JoyHome's carrier board, running Debian with Home Assistant Supervised, knxd and a TP-UART KNX interface.
</p>

---

The box shipped with Orange Pi's 5.10.160 kernel (a 2022 base that no longer gets fixes). Orange Pi has nothing newer for this board, and ready-made kernels such as Armbian's can't boot it. This repo builds a current long-term kernel that can, and rebuilds it within a week of each new 6.18 stable release.

## Why a ready-made kernel won't boot

JoyHome's carrier board has an **external hardware watchdog** on GPIO4_C3. It resets the whole board unless that pin is toggled about every second, starting from the first moments of boot. JoyHome's own kernel has the GPIO watchdog driver built in at the earliest boot stage (`CONFIG_GPIO_WATCHDOG=y`, `CONFIG_GPIO_WATCHDOG_ARCH_INITCALL=y`). Armbian's kernels either don't have it or load it as a module, which is seconds too late. So the board resets before the kernel gets anywhere.

## What's here

| Path | What it is |
|---|---|
| `dts/rk3566-joyhome-knx.dts` | Device tree for the box: Orange Pi's CM4 v1.4 tree plus JoyHome's additions (watchdog, three front buttons, second fan, fan table) and the settings JoyHome's overlays turned on (KNX on ttyS3, Zigbee on ttyS7, I2C2 for the OLED and DS1307 RTC, I2C4, PWM11). Ethernet keeps the name `end1`. Checked pin by pin against the running 5.10 system. |
| `dts/rk3566-joyhome-knx-npu.dts` | The same plus the NPU and its IOMMU. The default device tree (booted when `/boot/npu.txt` exists, which a kernel install creates unless `/boot/nonpu.txt` is there); the plain tree above is the fallback. |
| `dts/rk3566-orangepi-cm4-v1.4-opi66.dtsi` | Orange Pi's CM4 v1.4 board file (from their 6.6 branch), which matches this board: VCCIO5 at 1.8 V, Ethernet PHY reset on GPIO4_C4. |
| `config/base-armbian-rockchip64-6.18.config` | Armbian's rockchip64 6.18 kernel config, the starting point. |
| `config/joyhome.config` | The changes on top: watchdog built in, DS1307 RTC, 10 serial ports, no debug info. |
| `config/trim-drivers.py` | Turns off driver modules this box can never use, to keep builds quick. |
| `.github/workflows/build.yml` | Checks every Monday and builds the latest 6.18.y when there's a new one (or by hand), then publishes the `.deb` as a release with a link to the upstream changelog. |
| `patches/` | Fixes applied to the NPU driver so it runs on 6.18 (it's written against Linux 7.2). |
| `box/` | Files installed on the box (see below). |

## On the box

| File on the box | From `box/` | What it does |
|---|---|---|
| `/boot/boot.cmd`, `/boot/boot.scr` | `boot.cmd`, `boot.scr` | u-boot script: picks 6.18 or 5.10 (see trial boots), keeps JoyHome's hardware check (`adc_read 3`). |
| `/etc/kernel/postinst.d/zz-joyhome-boot` | `zz-joyhome-boot` | After a `*-joyhome` kernel installs: copies it to `/boot/Image`, its device trees to `/boot/joyhome/`, turns the NPU device tree on (unless `/boot/nonpu.txt`), and arms a trial boot. |
| `/etc/initramfs/post-update.d/99-uboot` | `99-uboot` | Makes `/boot/uInitrd` for the new kernel; a 5.10 rebuild goes to `/boot/k510/uInitrd`. |
| `/usr/local/sbin/kernel-trial-confirm` + `.service` | same | On a trial boot, waits for Ethernet, `/dev/knx`, Docker and the RTC, then confirms the kernel or reboots back to 5.10. |
| `/usr/local/sbin/joyhome-kernel-update` | same | Installs the latest release from this repo. |
| `/usr/local/sbin/joyhome-npu` | same | NPU support (see below). |
| `/etc/initramfs-tools/scripts/init-{premount,bottom}/k618diag` | `k618diag-*` | During a trial only, saves the kernel log to `/boot` (for diagnosis). |
| `/etc/systemd/system/ap6256-bluetooth.service.d/only-on-5.10.conf` | `ap6256-only-on-5.10.conf` | 6.18 drives the Bluetooth itself; JoyHome's script only runs on 5.10. |

5.10 stays on the box in `/boot/k510/` (kernel, initrd, device trees) as the fallback.

### Trial boots

Flags in `/boot` decide what u-boot boots:

| Flag | Meaning |
|---|---|
| none | 5.10 (safe default) |
| `karmed.txt` | Try the new kernel once: u-boot writes `ktrial.txt` and boots it. |
| `ktrial.txt` | A trial boot started but didn't confirm: u-boot writes `kold.txt` and boots 5.10. |
| `knew.txt` | The new kernel passed its trial: boot it. |
| `kold.txt` | Boot 5.10 whatever else is there. |

A kernel that crashes reboots itself after 10 seconds (`panic=10`), and the hardware watchdog resets the board if it hangs, so a bad kernel always ends up back on 5.10 within a couple of minutes.

### Updating

```bash
sudo joyhome-kernel-update            # install the latest build, reboot when it suits
sudo joyhome-kernel-update --reboot   # install and reboot now
sudo joyhome-kernel-update --check    # just check
```

The first boot of a new kernel is always a trial.

Each release asset has a GitHub build provenance attestation, so you can check a download was built by this repo's workflow:

```bash
gh attestation verify linux-image-6.18.70-joyhome_6.18.70-1+053b279_arm64.deb -R olliemaller/joyhome-knx-kernel
```

`joyhome-kernel-update` doesn't do this on the box; it checks the files against the release's `SHA256SUMS`.

### Ethernet MAC address

JoyHome's 5.10 kernel gave the Ethernet port a fixed MAC address. Mainline gives it a random one each boot, so the box can turn up at a different IP after switching kernels. Pin the box's original MAC (the one your router showed on 5.10) once, in NetworkManager; it survives reboots and kernel updates and makes no difference on 5.10:

```bash
sudo nmcli con modify "Supervisor end1" ethernet.cloned-mac-address XX:XX:XX:XX:XX:XX
sudo nmcli con up "Supervisor end1"
```

### DS1307 RTC

JoyHome's `/etc/rc.local` adds the DS1307 through `/sys/class/i2c-adapter/i2c-2/new_device`, which no longer exists on newer kernels. Use `/sys/bus/i2c/devices/i2c-2/new_device` instead (works on both).

### Going back to 5.10

```bash
echo x | sudo tee /boot/kold.txt && sudo reboot
```

Delete `/boot/kold.txt` and create `/boot/karmed.txt` to try the new kernel again.

## NPU

The RK3566 has a small NPU (the same as the RK3568's). Mainline Linux doesn't support it yet: the open "rocket" driver covers the RK3588, and RK3568 support is still in review. [iav/rk3568-npu](https://github.com/iav/rk3568-npu) has it working on an ODROID-M1 (RK3568) with a fork of the rocket driver and a Mesa Teflon branch: MobileNet v1 in about 5 ms instead of 117 ms on the CPU, YOLOv8n in about 15 ms.

Each release includes `joyhome-npu-<kernel>.tar.gz` with that driver (plus `patches/rocket-*.patch` for 6.18) built for the release's kernel and Mesa's Teflon TensorFlow Lite delegate, from pinned revisions (see `NPU-PINS` inside).

The NPU device tree is the default: each kernel install writes `/boot/npu.txt` and fetches the NPU driver for that kernel, unless you've opted out with `joyhome-npu disable` (`/boot/nonpu.txt`).

```bash
sudo joyhome-npu enable    # driver, Teflon, a Python TFLite runtime and a test model
sudo reboot                # boots the NPU device tree (cma=256M); a trial, like a kernel update
sudo joyhome-npu status
sudo joyhome-npu test      # MobileNet v1, CPU vs NPU
sudo joyhome-npu disable   # back to the normal device tree from the next reboot, and keep it off
```

Every NPU boot is still a trial: `npupending.txt` is written before booting the NPU device tree and deleted by `kernel-trial-confirm` once the box is healthy. If a boot finds it still there, u-boot writes `npuoff.txt` and boots the normal device tree until you run `joyhome-npu enable` again. 256 MB of RAM is set aside for the NPU while it's on. Only quantised TensorFlow Lite image models (classifiers and detectors) run on it.

To go back to the normal device tree by hand (for example from another machine with the boot partition mounted), create `npuoff.txt` in `/boot`.

## Building by hand

Actions → **Build kernel** → Run workflow. Leave the version blank for the latest 6.18.y, or enter one (e.g. `6.18.63`).

## Licence

GPL-2.0, the same as the Linux kernel. See [LICENSE](LICENSE). The kernel source, the Orange Pi device-tree files this builds on and the NPU driver keep their own licences and copyright notices.
