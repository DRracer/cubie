# cubie: mainline Linux desktop and video for Allwinner A10/A20 boards

Kernel patches, device-tree overlays, a patched X server, a VDPAU video driver and build notes
that turned an Armbian image (Linux 6.18) on an A20 Cubietruck or an A10 MK802 into a usable
desktop: working GPU, VGA and dual head, a 2D engine, zero-copy hardware video playback, and
hardware H.264 and JPEG encoding and decoding.

This is an umbrella repository: the patches live here until they are merged into Armbian or the
mainline kernel; 28 Armbian kernel PRs and 7 [armbian/external](https://github.com/armbian/external) PRs
are merged so far (2027-01-01), which is every set meant for Armbian (see [Upstream status](#upstream-status)).
Everything was tested on a Cubietruck (A20, 2 GiB) and a Rikomagic MK802 (A10,
1 GiB) running Armbian Trixie with kernel 6.18.56; parts were first tested on a Cubieboard2 (A20,
1 GiB). Other A10/A20 boards are untested; the kernel patches are written for the A10/A20 in
general, the overlays and Bluetooth notes are board specific.

> Status: hobby work, no warranty. **All of it is now in Armbian** except the MK802 board support and an
> optional code-generation tweak: a current Armbian beta image with the edge kernel (`sunxi-7.4`) gives an
> A10/A20 board the GPU fix for 2 GiB boards, the lima hang fixes, VGA and dual head, the hardware cursor,
> async page flips, the frontend scaler fixes, the overlay plane for video players (off by default), the VE
> clock and 256 MB window fixes, H.264 encoding on the A10/A20 with rate control and per-MB motion vectors,
> 4:2:2 (M)JPEG decoding (UVC webcams), JPEG encoding on the A10/A20, cached video buffers on the A20, the SoC
> temperature in `sensors`/htop, the RTC crystal, the Bluetooth UART setting, the DE1 blend-mode fix and the
> A20 2D engine driver. armbian/external packages [vdpau-sun4i](https://github.com/DRracer/vdpau-sun4i),
> Mesa with the Lima fixes and an X server whose glamor copies run on the 2D engine. The `sunxi-7.3`
> (current) kernel has all of this except the 2D engine. Only for the MK802 you still need a self-built
> kernel ([`armbian/README.md`](armbian/README.md)).

## What works

| Feature | Stock mainline 6.18 | With this repository | Patches |
|---|---|---|---|
| GPU (Mali-400, lima, Mesa) | **broken on 2 GiB boards** (black screen, `gpmmu page fault`); rare GPU hangs on all boards | works: Xorg/glamor, SDDM, LXQt, kmscube, glmark2; the hang was root-caused and fixed on the A10, the A20 fault is very likely the same bug | 0005, 0009, 0042-0046 |
| VGA (Cubietruck) | not supported | works, EDID over DDC, hot-plug by polling | 0010-0012 |
| HDMI + VGA dual head | - | works (1080p + 1280x1024 tested) | 0010-0013 |
| Hardware cursor | software cursor | 32x32 cursor plane on each head | 0014 |
| Async page flips | no | fullscreen GL without vsync flips instead of copying (1080p: 29 -> 108 FPS; the DRAM clock also differed between the runs, see the Cubietruck guide) | 0015 |
| 2D engine (G2D, "mixer processor") | no driver | driver `sun4i-mp`; the patched X server copies with it (scrolling ~4x faster) | 0018-0022, 0038 + [`userspace/xserver-g2d/`](userspace/xserver-g2d/) |
| Video overlay scaling | aliasing; >2x vertical downscale corrupts the screen | filtered; skips lines or refuses cleanly beyond the frontend's throughput | 0004, 0016, 0017 |
| H.264 / MPEG-2 hardware decode (cedrus) | half clock after boot; B-frames wrong on ARM32 (cache alias); no X player path | bit-exact on real content, VE at 192 MHz; zero-copy playback in mpv/MPlayer via VDPAU (or GStreamer via `sun4iximagesink`) on an overlay plane | 0023-0030, 0001, 0002 + [vdpau-sun4i](https://github.com/DRracer/vdpau-sun4i) (**security:** 0001/0002 let any X client draw over the whole screen, lock screen included; see the [patch index](kernel/sunxi-6.18/README.md)) |
| H.264 hardware encode | no encoder | V4L2 M2M encoder up to 1920x1088, CBR rate control (FFmpeg `h264_v4l2m2m`), per-MB motion vectors, encode and decode at once; A10 output bit-identical to the A20 | 0023, 0024, 0031, 0032 |
| (M)JPEG hardware decode / encode | no | stateful decoder `cedrus-jpeg` (e.g. UVC webcam MJPEG, up to 4096x4096) and encoder `cedrus-jpeg-enc` | 0033-0036 + [`userspace/gstreamer/`](userspace/gstreamer/) |
| Cubietruck Bluetooth (AP6210) | setup fails on about half the boots; cannot scan or pair | works (crystal-gated power-up) | 0006-0008 + [`boards/cubietruck/bluetooth/`](boards/cubietruck/bluetooth/) |
| RTC accuracy (A20) | internal RC oscillator, -3.2 % | 32 kHz crystal, -28 ppm | 0006-0008 |
| HDMI audio (A10) | stream open times out; DMA channel leak per modeset | works | 0040, 0041 |
| SoC temperature | every read busy-waits 100 ms (10 % CPU on the A10); no hwmon device; oops after a GPADC module reload | fixed; `sensors`/htop show the SoC temperature (`cpu_thermal`) | 0039, 0047-0049 |
| MK802 board support | no PMIC (no DVFS), WiFi of the RTL8188EUS revision dead | AXP209, WiFi on PH3 | 0037 |

Wayland: zero-copy video works on a patched Weston, not on wlroots compositors; the desktop stays
on Xorg for now ([`userspace/wayland/`](userspace/wayland/)).

## Layout

| Path | What |
|---|---|
| [`kernel/sunxi-6.18/`](kernel/sunxi-6.18/) | the series 0001-0049 for Linux 6.18.56 as Armbian userpatches, with an index |
| [`kernel/upstream/`](kernel/upstream/) | series prepared for the mainline kernel (not sent yet) |
| [`armbian/`](armbian/) | Armbian build configs (A20, A10), the Cubietruck DRAM 432 MHz u-boot patch, build and install steps |
| [`overlays/`](overlays/) | device-tree overlays (CMA pools, Cubietruck Bluetooth, A20 1008 MHz) |
| [`boards/cubietruck/`](boards/cubietruck/) | Cubietruck guide (measurements, limits, verification, Bluetooth, DRAM, tips, troubleshooting) and the Bluetooth service |
| [`boards/mk802/`](boards/mk802/) | MK802 (A10) notes |
| [vdpau-sun4i](https://github.com/DRracer/vdpau-sun4i) (own repository) | VDPAU driver `libvdpau_sun4i-drm` for zero-copy H.264 playback, with test scripts and Debian packages |
| [`userspace/xserver-g2d/`](userspace/xserver-g2d/) | patch for Debian Trixie's X server: glamor copies on the 2D engine |
| [`userspace/mesa/`](userspace/mesa/) | two Mesa Lima fixes for Mesa 25.0.7: fixed-function lighting rendered lit objects black (not needed with Mesa 27); a per-draw BO list scan (for Mesa 27 merged in armbian/external#346) |
| [sun4iximagesink](https://github.com/DRracer/sun4iximagesink) (own repository) | GStreamer video sink: zero-copy playback on an overlay plane under X, with Debian packages |
| [`userspace/gstreamer/`](userspace/gstreamer/) | two small GStreamer format-mapping patches |
| [`userspace/wayland/`](userspace/wayland/) | experimental Weston and waylandsink patches |
| [`tools/check-public.sh`](tools/check-public.sh) | consistency check of the patch headers |
| [`LICENSES.md`](LICENSES.md) | licences per directory |

## Quick start

1. Build a kernel with the series: [`armbian/README.md`](armbian/README.md).
2. Install it and the overlays, then follow the board guide:
   [Cubietruck](boards/cubietruck/README.md), [MK802](boards/mk802/README.md).
3. For the desktop: the patched X server ([`userspace/xserver-g2d/`](userspace/xserver-g2d/)) and
   the VDPAU driver ([vdpau-sun4i](https://github.com/DRracer/vdpau-sun4i)).

## Upstream status

**Armbian.** These patches are merged into Armbian's `sunxi-6.18`, `sunxi-7.3` and `sunxi-7.4` kernels
("sunxi-7.3 only" below means not in 6.18; the bump to 7.4 carried all of them into `sunxi-7.4`). A kernel
built from current Armbian main already contains them: leave them out of the userpatches when you
build from it (the series here was made for 6.18.56).

| Armbian PR | Merged | Patches | What |
|---|---|---|---|
| [#11372](https://github.com/armbian/build/pull/11372) | 2026-11-17 | 0005 | Mali GPU on 2 GiB boards (MBUS DMA offset) |
| [#11373](https://github.com/armbian/build/pull/11373) | 2026-11-20 | 0009 | MBUS DMA offset after a driver binds again |
| [#11407](https://github.com/armbian/build/pull/11407) | 2026-11-18 | 0040, 0041 | A10 HDMI audio |
| [#11409](https://github.com/armbian/build/pull/11409) | 2026-11-20 | 0039 | GPADC busy-wait: megous' equivalent fix from sunxi-7.3 was backported in place of 0039 (6.18 only) |
| [#11464](https://github.com/armbian/build/pull/11464) | 2026-11-22 | 0042-0046 | lima: recover from GPU page faults |
| [#11465](https://github.com/armbian/build/pull/11465) | 2026-11-22 | 0006-0008 | Cubietruck RTC from the 32k crystal |
| [#11466](https://github.com/armbian/build/pull/11466) | 2026-11-24 | 0004, 0016, 0017 | frontend: tiled offset, scaler filters, throughput limit |
| [#11467](https://github.com/armbian/build/pull/11467) | 2026-12-07 | 0010-0013 | Cubietruck VGA and video on a second head |
| [#11757](https://github.com/armbian/build/pull/11757) | 2026-12-14 | 0001, 0002 | overlay plane for a video player under X (one patch, off by default) |
| [#11851](https://github.com/armbian/build/pull/11851) | 2026-12-14 | 0034 | v4l2-jpeg header parser |
| [#11864](https://github.com/armbian/build/pull/11864) | 2026-12-14 | - | Armbian's own cedrus JPEG decoder (sunxi-7.3): 4:2:0 only on the A10/A20 |
| [#11891](https://github.com/armbian/build/pull/11891) | 2026-12-15 | 0028 | VE clock rate at every power-up, for the stock cedrus driver |
| [#11903](https://github.com/armbian/build/pull/11903) | 2026-12-15 | - | `SERIAL_8250_16550A_VARIANTS`: Cubietruck Bluetooth UART |
| [#11890](https://github.com/armbian/build/pull/11890) | 2026-12-18 | 0014 | hardware cursor (sunxi-7.3 only) |
| [#11902](https://github.com/armbian/build/pull/11902) | 2026-12-18 | 0047 | GPADC: unregister the thermal zone with the IIO device |
| [#11936](https://github.com/armbian/build/pull/11936) | 2026-12-18 | 0025 | VE 256 MB window, for the stock cedrus driver |
| [#11951](https://github.com/armbian/build/pull/11951) | 2026-12-18 | 0025 | VE 256 MB window: also the internal VE buffers |
| [#11972](https://github.com/armbian/build/pull/11972) | 2026-12-20 | 0015 | async page flips (sunxi-7.3 only) |
| [#11996](https://github.com/armbian/build/pull/11996) | 2026-12-22 | 0025 | VE window check for the buffers of Armbian's H.264 encoder (sunxi-7.3 only) |
| [#12005](https://github.com/armbian/build/pull/12005) | 2026-12-22 | 0024 | the A10/A20 variant of Armbian's H.264 encoder, fixed QP (sunxi-7.3 only) |
| [#12066](https://github.com/armbian/build/pull/12066) | 2026-12-24 | - | Armbian's JPEG decoder: 4:2:2 and 4:4:4 JPEGs into the tiled 4:2:2 format `ST16` on the A10/A20; cached (non-coherent) buffers on the A20 (sunxi-7.3 only) |
| [#12061](https://github.com/armbian/build/pull/12061) | 2026-12-24 | 0032 | per-MB information (motion vectors, MB modes) of the A10/A20 encoder; control IDs at `V4L2_CID_USER_BASE + 0x2000` (sunxi-7.3 only) |
| [#12110](https://github.com/armbian/build/pull/12110) | 2026-12-26 | 0036 | JPEG encoder for the A10/A20, node `cedrus-jpeg-enc`, ported onto Armbian's encoder (sunxi-7.3 only) |
| [#12113](https://github.com/armbian/build/pull/12113) | 2026-12-27 | 0048, 0049 | GPADC hwmon interface: SoC temperature `cpu_thermal` for `sensors` and htop (sunxi-7.3 only) |
| [#12169](https://github.com/armbian/build/pull/12169) | 2026-12-29 | - | DE1 planes declare their pixel blend mode: no "blend mode not setup" warnings at boot since 7.3 (sunxi-7.3 only) |
| [#12149](https://github.com/armbian/build/pull/12149) | 2026-12-30 | - | H.264 frame-level rate control for the A10/A20 encoder (JM 19.1 frame layer; replaces the rate control of 0024) (sunxi-7.3 and 7.4) |
| [#12167](https://github.com/armbian/build/pull/12167) | 2026-12-31 | - | on top of #12149: carry and buffer bounds, initial QP and first-P handling from the A20 vendor encoder library (no burst after a long quiet scene) (sunxi-7.3 and 7.4) |
| [#12223](https://github.com/armbian/build/pull/12223) | 2027-01-01 | 0018-0022 | A20 2D engine driver `sun4i-mp` (render node, BLIT ioctl, implicit sync, reset and recovery, runtime PM) and its MBUS entry (sunxi-7.4 only) |

**armbian/external** (packages built by Armbian):

| PR | Merged | What |
|---|---|---|
| [#306](https://github.com/armbian/external/pull/306) | 2026-12-20 | Mesa for armhf (32-bit container on the arm64 runner) |
| [#319](https://github.com/armbian/external/pull/319) | 2026-12-20 | build fix: keep the GNU coreutils for armhf under emulation |
| [#320](https://github.com/armbian/external/pull/320) | 2026-12-20 | [vdpau-sun4i](https://github.com/DRracer/vdpau-sun4i) as a package |
| [#323](https://github.com/armbian/external/pull/323) | 2026-12-22 | Mesa: llvmpipe crashed on armhf ([#322](https://github.com/armbian/external/issues/322)) |
| [#346](https://github.com/armbian/external/pull/346) | 2026-12-26 | Mesa Lima: no scan of the BO list of the job for every BO (+25 % in a CAD viewer, up to +84 % with many small draws) |
| [#370](https://github.com/armbian/external/pull/370) | 2026-12-31 | `xorg-server` with glamor copies on the A20 2D engine and core-font text drawn on the CPU ([`userspace/xserver-g2d/`](userspace/xserver-g2d/)) |
| [#380](https://github.com/armbian/external/pull/380) | 2027-01-01 | `xorg-server`: a slow `EBUSY` from `sun4i-mp` (the fence wait ran out) counts as a stall, so 3 in a row turn the 2D engine hook off |

**Open:** none at the moment.

Every set meant for Armbian is merged; what follows is polishing and fixes. Still to come: 0038 (the
2D engine on the A10, a device-tree node), after a test of the merged driver on an A10 board. Staying local: 0037 (the MK802 is not a supported Armbian board), 0003 (optional code generation tuning). Not needed any
more: 0029 (fixed upstream in 6.18.66 and 7.3), the Mesa lighting fix (Mesa 27 renders it correctly by itself), 0035 on sunxi-7.3 (Armbian has its own JPEG decoder
there, now also for 4:2:2), 0023/0024, 0032 and 0036 on sunxi-7.3 (Armbian merged a different cedrus encoder;
the A10/A20 support and the per-MB export went on top of it instead). The per-MB controls of 0032 (6.18)
use the older range `V4L2_CID_USER_BASE + 0x1230`; Armbian's sunxi-7.3 uses `+ 0x2000` with the same
data layout.

**Mainline.** Nothing has been sent yet. Series are prepared for the lima fixes, the v4l2-jpeg parser
fix, the sun4i frontend/backend work (second pipeline, cursor, async flips, scaler), VGA (as an RFC),
the RTC crystal and the GPADC hwmon interface; see [`kernel/upstream/`](kernel/upstream/). The 2D
engine driver needs an RFC first (new uAPI). The video engine work builds on Bootlin's unmerged cedrus
rework, so upstreaming it needs coordination with its authors. 0001-0003 and 0037 are local only;
0040/0041 fix patches that only Armbian carries.

## Credits

Written by D.R.racer `<drracer@seznam.cz>` with the help of an AI assistant (Claude); every change
was reviewed and tested on the hardware, and every patch says so with an `Assisted-by:` trailer.
The VGA device tree builds on Chen-Yu Tsai's 2019 device tree work for the same board. The frontend
filter table (0016) and several register settings come from Allwinner's GPL-licensed 3.4 kernel as
published by the linux-sunxi project. The video engine driver builds on Paul Kocialkowski's
(Bootlin) cedrus rework and H.264 encoder (0023/0024) and on the cedrus driver by Bootlin and
others; the A20 encoder and JPEG work used Jens Kuske's research on the A20 video engine. The VDPAU
driver follows the structure of Jens Kuske's libvdpau-sunxi for the 3.4 kernel. The lima fixes
follow what ARM's Mali-400 r3p0 kernel driver does.

Licences: [`LICENSES.md`](LICENSES.md) (kernel patches GPL-2.0, X server patch MIT/X11, VDPAU
driver MIT, documentation CC-BY-4.0).
