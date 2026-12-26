# Mesa: Lima fixes for desktop OpenGL

Two Mesa bugs in the Lima driver (the Mali-400/450 GPU in the A10/A20 and many other SoCs) that we found
with a CAD viewer using legacy desktop OpenGL. The patches here are against Debian Trixie's Mesa 25.0.7.

**Status (December 2026): use Armbian's Mesa 27, not the packages here.**
- **Lighting (0001): not needed with Mesa 27.** Mesa 27 renders it correctly without the patch (below).
- **BO list scan (0002): still needed with Mesa 27.** A faster version is in Armbian's Mesa package since
  [armbian/external#346](https://github.com/armbian/external/pull/346) (merged 2026-12-26).

Armbian builds Mesa 27 for armhf in [armbian/external](https://github.com/armbian/external) since
[#306](https://github.com/armbian/external/pull/306) (2026-12-20); its llvmpipe crash on armhf
([#322](https://github.com/armbian/external/issues/322)) is fixed since
[#323](https://github.com/armbian/external/pull/323) (2026-12-22). For Trixie, these packages
(`27.0.0~git…+armbian2`) are in Armbian's beta repository (component `trixie-desktop`) now, and are expected
in the stable repository in February 2027.

## 0001: fixed-function lighting renders lit objects black

With legacy desktop OpenGL lighting (`glEnable(GL_LIGHTING)`, no shaders), every lit object on Lima comes out
as the ambient term only, i.e. almost black. llvmpipe renders the same program correctly.

| Stock Mesa 25.0.7 (Lima) | With the patch |
|---|---|
| ![stock](lima-ff-lighting-stock.png) | ![patched](lima-ff-lighting-patched.png) |

(A CAD viewer with fixed-function lighting, Cubietruck A20, Mali-400 MP2.)

**Cause:** Mesa 25.0's generated fixed-function vertex program writes the colour output (`VARYING_SLOT_COL0`)
twice: first the clamped scene colour, later the lit colour. Lima's GP compiler turns every `store_output`
into an independent `store_varying` node, with no ordering between stores to the same output, so the first
store wins. GLSL shaders don't hit this, because the GLSL linker already lowers outputs to temporaries.

**Fix:** lower the vertex shader outputs to temporaries before `nir_lower_io`, so each output is stored
exactly once (plus `nir_lower_var_copies` for the copy the pass leaves behind).

**Mesa 27 doesn't need it.** Mesa 27 no longer generates the double write: in the vertex shaders Mesa 27
compiles for the reproducer below, each output component is stored exactly once. Lima's compiler would
still keep the first of two stores, but we found nothing in Mesa 27 that produces them (a vertex program
written in ARB assembly that writes `result.color` twice renders correctly on both 25.0.7 and 27, so that
path doesn't reach the bug). Tested on a Cubietruck (A20) with Armbian's Mesa 27 packages (`+armbian2` of
#323, and `+armbian4` of #346): a 5-variant version of the reproducer below (positional and directional
light, specular, `GL_COLOR_MATERIAL`, GLSL) gives the same pixels as llvmpipe; Debian's 25.0.7 shows only
the ambient term in 3 of the 5.

**Tested** with Mesa 25.0.7 on a Cubietruck (A20) with the installed packages `25.0.7-2+deb13u1+lima1` (below):
- **A GLX reproducer** (`gluSphere`, one light; 14 variants): stock Lima returns only the ambient term
  (centre pixel 2 13 23; llvmpipe 31 153 255). With the patch every variant matches llvmpipe within 1 LSB.
  Rows: stock Debian Mesa, the patched packages, llvmpipe as reference; the last column is the same lighting
  written in GLSL, which was always correct:

  ![lighttest](lima-ff-lighting-lighttest.png)
- **The CAD viewer above** renders correctly.
- **GLSL is unchanged:** `glmark2-es2 --validate` passes every scene that has a reference image.

## 0002: O(draws x BOs) per frame in the job BO list

`lima_job_add_bo()` and `lima_job_has_bo()` scanned the job's whole BO list for every BO of every draw. With
many draws from client-side vertex arrays this dominated the draw path. This bug is still in Mesa 27 and
in Mesa main.

The patch here (for 25.0.7) keeps a hash table from BO handle to list position. Later measurements showed
that the hash table is 9-13 % slower than the plain scan for jobs with a few hundred BOs. The version in
[#346](https://github.com/armbian/external/pull/346) (merged) uses an array per pipe of the job, indexed by the GEM
handle, instead. On a Cubietruck, Armbian's Mesa 27 packages without (`+armbian2`) and with it (`+armbian4`):

| Test | Without | With | |
|---|---|---|---|
| CAD viewer, large model (about 550 BOs per job) | 4.41 fps | 5.53 fps | +25 % |
| CAD viewer, smaller model (about 220 BOs per job) | 10.99 | 11.77 | +7 % |
| 200 draws per frame from client-side arrays | 139.3 | 144.4 | +4 % |
| 2000 draws per frame | 11.61 | 17.46 | +50 % |
| 2000 draws, 500 textures | 4.89 | 8.99 | +84 % |

The more small draws a frame has, the bigger the gain.

## Packages (superseded)

Debian Trixie armhf packages of Mesa `25.0.7-2+deb13u1+lima1` (Debian's packaging and flags, plus these two
patches) are in the releases of this repository. **Use Armbian's Mesa 27 instead:** it renders the lighting
correctly, and on a Cubietruck it was faster than these packages in our later tests (CAD viewer, smaller
model: 11.1 vs 7.7 fps). That test also found these packages slower than Debian's own 25.0.7 (11.3 fps);
we did not find out why.

To move from these packages to Armbian's Mesa 27, remove any apt pin you set for them and run
`sudo apt full-upgrade` once Armbian's Mesa 27 is in your configured repository (its version sorts above
these packages).

## Upstream

Not sent to Mesa. These patches were prepared with an AI assistant (`Assisted-by: Claude:claude-opus-5-5`)
and tested on the hardware.

Licence: MIT, like the Mesa files they change.
