# KRP IMX568 Mono Library (Raspberry Pi 5)

**Sensor:** Sony IMX568-AAQJ-C (5 MP global shutter), The Imaging Source **DFM 36SX568-ML**, 22-pin MIPI CSI-2
**Target:** Raspberry Pi 5 (BCM2712)
**Mode:** Monochrome (8-bit), full resolution 2464 × 2064
**Based on:** Vision Components *vc_mipi_raspi* driver (GPL v2). See `LICENSE` and `NOTICE`.

---

## 1. What this is

A Linux kernel camera driver that brings up The Imaging Source DFM 36SX568-ML
(Sony IMX568) sensor on a Raspberry Pi 5 and delivers full-resolution monochrome
frames over MIPI CSI-2.

The Raspberry Pi stack has no stock IMX568 support, and the sensor board does not
carry the Vision Components module controller (I²C 0x10) the upstream driver
expects. This library adapts the upstream VC MIPI driver to run **without** that
controller, by synthesizing the sensor descriptor in software and configuring the
MIPI link, timing and readout directly.

### Verified working
- Sensor detection, probe and bind
- Streaming, full 2464 × 2064 frames
- 4-lane MIPI at 891 Mbps, D-PHY timing configured
- Correct line timing (HMAX) for complete full-height frames
- Exposure and gain control
- Clean monochrome image output

> **Note:** This is the **mono** library. Colour (Bayer/debayer) output is not
> enabled in this build.

---

## 2. Hardware requirements

- Raspberry Pi 5 (any variant)
- The Imaging Source **DFM 36SX568-ML** (Sony IMX568) MIPI module
- Connected to the Pi 5 **CAM/DISP 1** connector (the one nearer the USB ports),
  22-pin FPC, 4-lane
- Sensor responds on I²C bus 11 at address **0x1a**

Confirm the hardware is seen before installing:
```bash
sudo i2cdetect -y 11
# expect a device at 0x1a (sensor); 0x42 / 0x50 are the board FPGA/EEPROM
```

---

## 3. Software requirements

- Raspberry Pi OS (64-bit, Bookworm or Trixie based)
- Kernel headers that **match the running kernel** (DKMS needs these to build the module)
- Tested on kernel `6.18.34+rpt-rpi-2712`

Install the build tools:
```bash
sudo apt update
sudo apt install -y dkms build-essential device-tree-compiler \
    dpkg-dev debhelper dos2unix v4l-utils i2c-tools
```

**Kernel headers.** Do not rely on the old `raspberrypi-kernel-headers`
package name (it is not present on Trixie). The headers must match your
**running** kernel. On most Pi OS images they are already installed. Check:
```bash
ls /lib/modules/$(uname -r)/build  && echo "headers present"
```
If that path exists, you are done. If not, install the matching headers:
```bash
sudo apt install -y "linux-headers-$(uname -r)"
```
If the repositories only offer headers for an older kernel than the one you are
running (`uname -r`), update the system (`sudo apt full-upgrade` and reboot) so
the kernel and its headers match, then retry.

---

## 4. Build the driver package

From the library root (the folder containing `src/`, `overlays/`, `createDebianPackage.sh`):

```bash
# If the tree came from Windows, normalise line endings first (one time):
find . -path ./.git -prune -o -type f \( -name '*.sh' -o -name '*.c' -o -name '*.h' \
    -o -name 'rules' -o -name 'control' \) -print | xargs dos2unix 2>/dev/null

# Build all target packages
bash createDebianPackage.sh
```

The Pi 5 package is produced at:
```
build/vc-mipi-driver-bcm2712_0.7.0_arm64.deb
```

---

## 5. Install

```bash
sudo dpkg -i ./build/vc-mipi-driver-bcm2712_0.7.0_arm64.deb
```

DKMS builds the module against your running kernel. If dependencies are missing:
```bash
sudo apt -f install
```

---

## 6. Configure the boot overlay

The package installs an example config at
`/boot/firmware/config_vc-mipi-driver-bcm2712.txt`.

> **Important — the shipped default config is wrong for this sensor.**
> Out of the box it enables CAM 0 and sets the manufacturer to Onsemi
> (`cam1_manu_os`), which points the driver at I2C address **0x36**. The Sony
> IMX568 is at **0x1a**. If you leave the default, streaming hangs and `dmesg`
> shows writes `... to 0x36 failed` with error -5. You **must** set the
> manufacturer to Sony and remove the stray CAM 0 overlay.

Edit the config so it reads exactly (4-lane Sony sensor on CAM 1):

```
dtoverlay=vc-mipi-bcm2712-cam1
dtparam=cam1_lanes4
dtparam=cam1_manu_sony
dtparam=cam1_libcamera_off
dtoverlay=vc-mipi-common-memory-contiguous
```

Make sure there is **no** active `dtoverlay=vc-mipi-bcm2712-cam0` line and that
the manufacturer is `cam1_manu_sony`, not `cam1_manu_os`. You can fix a
freshly-installed default in place:

```bash
sudo sed -i 's/^dtparam=cam1_manu_os/dtparam=cam1_manu_sony/' \
    /boot/firmware/config_vc-mipi-driver-bcm2712.txt
sudo sed -i 's/^dtoverlay=vc-mipi-bcm2712-cam0/#dtoverlay=vc-mipi-bcm2712-cam0/' \
    /boot/firmware/config_vc-mipi-driver-bcm2712.txt
grep -E "^dtoverlay=vc-mipi|^dtparam=cam1" \
    /boot/firmware/config_vc-mipi-driver-bcm2712.txt   # verify
```

Then include this config from the main firmware config if your image requires
it, and reboot:
```bash
sudo reboot
```

> **Important:** reinstalling the `.deb` overwrites this config file. Keep a copy
> (e.g. `~/my_vc_config_backup.txt`) and restore it after each reinstall, before
> rebooting.

---

## 7. Verify and capture

After reboot, confirm the sensor bound and the video node exists:
```bash
dmesg | grep -i vc_mipi          # expect "Probe successful"
ls /dev/video*                   # expect the CFE capture nodes
v4l2-ctl -d /dev/v4l-subdev2 --list-ctrls   # exposure, gain, etc.
```

Set exposure and capture one frame (adjust the subdev/video node numbers if they
differ on your boot):
```bash
v4l2-ctl -d /dev/v4l-subdev2 --set-ctrl=exposure=5000
v4l2-ctl -d /dev/video0 --set-fmt-video=width=2464,height=2064,pixelformat=GREY
v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=3 --stream-to=/tmp/mono.bin
```

Convert the raw capture to a viewable PNG:
```bash
python3 -c "
import numpy as np
from PIL import Image
d = np.frombuffer(open('/tmp/mono.bin','rb').read()[:2464*2064], dtype=np.uint8).reshape(2064,2464)
print('min', int(d.min()), 'max', int(d.max()), 'mean', round(float(d.mean()),1))
Image.fromarray(d, 'L').save('/tmp/mono.png')
"
```

A good frame has a spread of values (not all 0 or all 255) and shows your scene.

---

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Capture hangs; `dmesg` shows writes `... to 0x36 failed` (error -5) | Config still set to Onsemi (`cam1_manu_os`, I2C 0x36). Set `cam1_manu_sony` (sensor is at 0x1a) and reboot. See section 6. |
| `No cameras available!` / no `/dev/video0` | Overlay not applied, or wrong CAM connector. Check section 6, confirm 0x1a on bus 11. |
| `raspberrypi-kernel-headers` not found | Old package name; not on Trixie. Use headers matching the running kernel. See section 3. |
| `VIDIOC_STREAMON returned -1` | Format/pipeline mismatch. Reboot to reset the pipeline, then retry the capture in section 7. |
| Build fails with `dh_missing: ... .bak` | Remove stray `*.bak`/`*.orig` files from `src/` before building. |
| `$'\r': command not found` during build | Windows line endings. Run the `dos2unix` step in section 4. |
| Frames all black | Check exposure/gain are set and there is light; confirm the capture `pixelformat=GREY`. |
| Device node numbers shifted after reboot | The CFE media/video node numbers can change between boots. Re-check with `ls /dev/video*` and `media-ctl -d /dev/mediaN -p`. |

---

## 9. Known limitations

- **Monochrome only.** Colour/Bayer output is not enabled in this build.
- Device node numbering (`/dev/mediaN`, `/dev/videoN`) can change between reboots.
- Reinstalling the package overwrites the boot config (see section 6).

---

## 10. Licence & attribution

This library is distributed under the **GNU General Public License v2** (see
`LICENSE`).

It is derived from the Vision Components *vc_mipi_raspi* driver. The original
copyright and licence are retained as required by the GPL. The IMX568 / DFM
36SX568-ML Raspberry Pi 5 mono adaptation in this package is the work of
**Karun R Pillai**.

Register values used in this driver are derived from publicly available
open-source drivers for sibling Sony sensors. No confidential Sony
documentation is included in or required by this repository.

See `NOTICE` for the full attribution statement.