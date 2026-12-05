# libfprint-gaokun

A device-specific `libfprint` 1.94.10 build for the Huawei Gaokun3
(SC8280XP) Goodix GDIX5125 fingerprint sensor on `/dev/gaokun3_fpcmd`.

- Source: upstream tag `v1.94.10`.
- Patch: `autobuild/patches/0001-libfprint-add-gaokun3-fpcmd-driver.patch`
  adds the driver (a port of the Gaokun3 Android HAL matcher and the
  `gaokun3_fpcmd` ioctl header) and registers it in `libfprint/meson.build`.
- Only the `gaokun3_fpcmd` driver is built.  This package is meant to replace
  the distro `libfprint` on this machine; it provides/conflicts/replaces
  `libfprint` and keeps the same soname/ABI, so the distro fprintd 1.94.5 and
  `pam_fprintd.so` keep working.
- The device is discovered as a virtual libfprint device via the
  `FP_GAOKUN3_FPCMD` environment variable.  The companion
  `fprintd-gaokun-config` package installs the fprintd systemd drop-in that
  sets this variable and allows `/dev/gaokun3_fpcmd` and `/dev/gpiochip4`.

Source provenance: the driver was developed in
`/home/chiyuki/gk-thermal-fix/.goodix-port/upstream/libfprint` against
v1.94.10; the matcher is the pure-C port of the Android HAL
`gaokun-android/device/huawei/gaokun3/fingerprint` sources.
