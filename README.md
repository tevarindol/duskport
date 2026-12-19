# Duskport

I run FreeBSD on my laptop with KDE Plasma on Wayland, ZFS, and Wifibox for Wi-Fi. I keep my configs and notes here so I can set it up again.

## Problems I ran into

| Problem | Status | What I did |
| --- | --- | --- |
| NVIDIA PRIME didn't work | Fixed | Hybrid graphics started working after I installed the NVIDIA DRM kernel module from the 580 driver series. |
| The internal Wi-Fi adapter didn't work | Workaround | I used PCI passthrough to give Wifibox access to the adapter. It works on my laptop with a FreeBSD install from distribution sets. I couldn't get it working with pkgbase. |
| SDDM didn't work | Workaround | When I log in on `/dev/ttyv0`, `.zprofile` starts Plasma Wayland. |
| The desktop lagged badly after waking from sleep | Workaround | Set `kern.timecounter.hardware=ACPI-fast` in `/etc/sysctl.conf`. |
| The brightness keys didn't work on my Lenovo IdeaPad | Fixed | Patched FreeBSD's `acpi_video` driver to recognize the laptop's ACPI video device. |
| No hibernation on my laptop | Open | |
| Desktop apps aren't isolated | Open | |

## Installation

Run the package commands as root on FreeBSD. Use a wired connection or USB tethering if Wi-Fi isn't working yet.

### NVIDIA DRM (580 series)

```sh
pkg install nvidia-drm-kmod-580
```

My hybrid graphics setup loads `i915kms` and `nvidia-drm` from [`etc/rc.conf`](etc/rc.conf) and enables NVIDIA DRM modesetting in [`boot/loader.conf`](boot/loader.conf).

### KDE Plasma

```sh
pkg install kde plasma6-plasma sddm webcamd xorg
sysrc dbus_enable=YES
```

See the [FreeBSD Handbook](https://docs.freebsd.org/en/books/handbook/desktop/#kde-environment) for Plasma setup. I leave SDDM disabled and use Zsh as my login shell so [`home/user/.zprofile`](home/user/.zprofile) starts Plasma Wayland on `/dev/ttyv0`. Install `zsh`, `consolekit2`, and `pipewire` if you want to use the included login and audio configs.

### Wifibox for Realtek RTL8821CE

```sh
pkg install wifibox-rtw88
```

This installs `wifibox-core` and the `wifibox-alpine-rtw88` guest image, which includes the RTL8821CE driver.

Find your adapter with `pciconf -l`. Put its PCI address in `hw.vmm.ppt_devs` in [`boot/loader.conf`](boot/loader.conf) and `passthru` in [`usr/local/etc/wifibox/bhyve.conf`](usr/local/etc/wifibox/bhyve.conf). Use [`etc/rc.conf`](etc/rc.conf) as a reference for enabling Wifibox and DHCP on `wifibox0`. See `man wifibox` for guest configuration.

### Apply the configs

Clone or download this repository. Merge the settings from `boot/`, `etc/`, and `usr/local/etc/` into the matching system files, and copy the files you want from [`home/user/`](home/user/) into your home directory. Check the EFI device in [`etc/fstab`](etc/fstab) and the Wi-Fi PCI address before rebooting. If you use the `acpi_video.ko` entry from `etc/rc.conf`, install the patched module from the project below.

## Related projects

I wrote [ideapad-brightness-fix](https://github.com/tevarindol/ideapad-brightness-fix) to fix brightness control on my Lenovo IdeaPad. It patches FreeBSD's `acpi_video` kernel module. If your IdeaPad has the same issue, you can grab a prebuilt module from the [Releases page](https://github.com/tevarindol/ideapad-brightness-fix/releases).

## License

Duskport uses the BSD 2-Clause License. You can use, modify, and share the files covered by this license.

- If you share source files, keep the copyright notice, the license conditions, and the disclaimer.
- If you share binaries, include the same text in the documentation or other materials you provide with the binaries.

The license provides no warranty. See [LICENSE](LICENSE) for the full terms.
