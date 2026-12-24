# Mesa: two Lima fixes for desktop OpenGL

Two patches for Mesa's Lima driver (the Mali-400/450 GPU in the A10/A20 and many other SoCs), against
Debian Trixie's Mesa 25.0.7. Both bugs are still in Mesa main as of December 2026.

Armbian builds Mesa for armhf in [armbian/external](https://github.com/armbian/external) since
[#306](https://github.com/armbian/external/pull/306) (2026-12-20); these two fixes are not in that package
yet. Its llvmpipe crash on armhf ([#322](https://github.com/armbian/external/issues/322)) is fixed since
[#323](https://github.com/armbian/external/pull/323) (2026-12-22).

## 0001: fixed-function lighting renders lit objects black

With legacy desktop OpenGL lighting (`glEnable(GL_LIGHTING)`, no shaders), every lit object on Lima comes out
as the ambient term only, i.e. almost black. llvmpipe renders the same program correctly.

| Stock Mesa 25.0.7 (Lima) | With the patch |
|---|---|
| ![stock](lima-ff-lighting-stock.png) | ![patched](lima-ff-lighting-patched.png) |

(A CAD viewer with fixed-function lighting, Cubietruck A20, Mali-400 MP2.)

**Cause:** Mesa's generated fixed-function vertex program writes the colour output (`VARYING_SLOT_COL0`)
twice: first the clamped scene colour, later the lit colour. Lima's GP compiler turns every `store_output`
into an independent `store_varying` node, with no ordering between stores to the same output, so the first
store wins. GLSL shaders don't hit this, because the GLSL linker already lowers outputs to temporaries.

**Fix:** lower the vertex shader outputs to temporaries before `nir_lower_io`, so each output is stored
exactly once (plus `nir_lower_var_copies` for the copy the pass leaves behind).

**Tested** on a Cubietruck (A20) with the installed packages `25.0.7-2+deb13u1+lima1` (below):
- **A GLX reproducer** (`gluSphere`, one light; 14 variants): stock Lima returns only the ambient term
  (centre pixel 2 13 23; llvmpipe 31 153 255). With the patch every variant matches llvmpipe within 1 LSB.
  Rows: stock Debian Mesa, the patched packages, llvmpipe as reference; the last column is the same lighting
  written in GLSL, which was always correct:

  ![lighttest](lima-ff-lighting-lighttest.png)
- **The CAD viewer above** renders correctly, with no measurable cost (11.4 vs 11.2 fps).
- **GLSL is unchanged:** `glmark2-es2 --validate` passes every scene that has a reference image.

## 0002: O(draws x BOs) per frame in the job BO list

`lima_job_add_bo()` and `lima_job_has_bo()` scanned the job's whole BO list for every BO of every draw. With
many draws from client-side vertex arrays this dominated the draw path. The patch keeps a hash table from BO
handle to list position, allocated and freed with the job. A scene with many such draws went from 3.7 to
5.4 fps (+47 %); smaller scenes are unchanged.

## Packages

Debian Trixie armhf packages of Mesa `25.0.7-2+deb13u1+lima1` (Debian's packaging and flags, plus these two
patches): see the releases of this repository. They replace the whole Mesa package set; install every Mesa
package you have from the release, e.g.:

```sh
sudo apt install ./mesa-libgallium_*.deb ./libgl1-mesa-dri_*.deb ./libglx-mesa0_*.deb ./libegl-mesa0_*.deb ./libgbm1_*.deb
```

The version sorts above Debian's current package and below Debian's next security update, which would replace
it without these fixes until they reach Debian.

## Upstream

Not yet sent to Mesa. These patches were prepared with an AI assistant (`Assisted-by: Claude:claude-opus-5-5`)
and tested on the hardware.

Licence: MIT, like the Mesa files they change.
