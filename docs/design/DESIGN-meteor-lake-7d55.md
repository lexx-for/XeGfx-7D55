# Meteor Lake-H 7D55 bring-up (Precision 5690)

Status: **work in progress, not a supported configuration**. Based on the public
`yuanshuai2017/intel-gpu-macos-driver` `lnl-130v` source tree. Test target:
Dell Precision 5690, Core Ultra 7 165H, Intel Arc Graphics `8086:7d55` rev 08,
internal 3840x2400 eDP, macOS 26.7.5 (25G450), OpenCore.

The upstream tree already had `0x7d55` in `kIdsMTL` and a `mtl()` descriptor,
but `supported` defaulted to false and no kext personality matched the id.
This branch starts the actual bring-up in small, reviewable steps.

## First changes

1. `xe_platform.cpp`: expose the existing Meteor Lake descriptor through the
   explicit tester switch `-intelxe_allow_mtl`. The default is still refusal.
2. `build.py`: add an IntelXe/IntelXeFB tester personality matching **only**
   `0x7d558086`. This mirrors the known-working HP ProBook 7D55 stack's
   `allow_mtl` gate; it is not a claim that the rest of the stack is complete.
3. `IntelXe.cpp::programPatMocs`: add the MTL (Xe_LPG) programming path instead
   of writing the Xe2 tables:
   - PAT: 5 entries from Linux `xelpg_pat_table[]` (`0, 4, 0xc, 2, 3`); no
     PAT_ATS/PAT_PTA writes (Linux `xelpg_pat_ops` has none).
   - GLOBAL_MOCS: 16 `control_value`s from Linux `mtl_mocs_desc[]`, including
     display entry 14 (`0x104`) and CCS entry 15 (`0x100`).
   - LNCFCMOCS: 8 registers at `0xb020`, packing the MTL L3CC values in pairs.
   The MTL MOCS constants were also found verbatim in the HP ProBook 0.1.7
   IntelXe binary (`mtl_mocs` control sequence at file offset `0x106bc0`).
4. `build.py`, `firmware/fetch.sh`, `IntelXe.cpp`: optionally fetch, embed and
   select `i915/mtl_huc_gsc.bin` + `i915/mtl_gsc_1.bin` (`kMtlHucFw` /
   `kMtlGscFw`), mirroring the LNL media-firmware path. Missing blobs remain a
   compile-time no-op; the first real 7D55 package must include both.

## Test arguments for the first trial

The known-working HP ProBook trial used:

```
-vi2c-force-polling amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0
itlwm_he=1 -v keepsyms=1 debug=0x100 -intelxe_allow_mtl -intelxe_nogsc
-nmxkeepmetal nmxgamma=1 intelxe_surfvram=2
```

Treat `-intelxe_nogsc` as experimental: the GSC media path is newly wired here
and HP's tested configuration disabled it. Keep the OpenCore fallback
`config.hp-fallback.plist` (`-intelxe_off`) available before booting any build.

## Still missing / next

- **Integrated memory path**: MTL has no VRAM/BAR2 in the discrete sense; inspect
  and validate the shared-memory, GGTT/PPGTT, LMEMBAR/stolen and WOPCM setup
  against HP behaviour and Linux `xe`.
- **MTL LRC / workarounds / GuC WOPCM**: the descriptor is still generic; check
  generated LRC, GuC WOPCM size/offset, and MTL-specific workarounds.
- **HuC/GSC boot sequencing**: validate GSC boot/HuC auth on 7D55 or make the
  first trial deliberately `-intelxe_nogsc`; never enable both paths blindly.
- **Display**: this repo's IntelXeFB is the LNL bring-up version; HP's MTL
  work (DMC v2.23, DC6/PSR1, PWM/backlight, 4K eDP) has not yet been ported.
  The first goal is to reach a diagnosable kernel log rather than a polished UI.
- **NMXAccel/Metal plugin/Mesa**: compile and test against this kernel; HP's
  published `NMXAccel` uses a larger GPU-wait timeout and other local changes.

## Build verification (2026-12-27)

The branch compiled successfully inside the macOS 26 x86_64 VMware guest after
installing **Command Line Tools for Xcode 26.6** (softwareupdate label
`Command Line Tools for Xcode 26.6-26.6`) and placing the fetched MacKernelSDK
at `external/MacKernelSDK`:

```
python3 kernel/IntelXe/build.py
```

Both bundles were produced: `build/IntelXe.kext` (binary 3,343,480 bytes) and
`build/IntelXeFB.kext` (binary 452,800 bytes). IntelXeFB emitted signedness
warnings from its inherited EDID code, but the build returned to the shell with
no `error:`. Inspecting the built `Info.plist` confirms both have exactly one
`IntelXe-MTL7D55` / `IntelXeFB-MTL7D55` personality with
`IOPCIMatch = 0x7d558086`.

The build used the pinned BMG base firmware (`de81c75f...` GuC, `747452aa...`
HuC) from linux-firmware tag 20261019 plus the two MTL media images above. The
guest had 8 vCPUs and 12 GiB RAM; the host-side build artifact archive is kept
outside git. **Compilation is verified; installation, device attach, GPU
firmware load and actual 7D55 rendering are not yet tested.**

### HP MTL display integration

The second build integrated the HP ProBook repository's published
`SourcePatches/IntelXeFB` display source (`IntelXeFB.cpp`,
`IntelXeBacklight.h`, `IntelXeDmc.h`) and the MTL build extension that embeds
`mtl_dmc.bin` for display 14.00. The MTL DMC image was fetched from
linux-firmware (52,712 bytes, SHA256
`1b3b826195d50fae6611d29e0eb348e641a3ada3e0436ee0b987124f47a0e0db`); its
content is not committed. The tree keeps our MTL HuC/GSC embedding and restricts
the tester personality to `0x7d558086` instead of HP's family-wide matcher.

The resulting `IntelXeFB.kext` binary grew from 452,800 to **502,608 bytes** and
contains the MTL display code markers `mtl_dmc.bin`, `kMtlDmcFw`, and
`mtl-pwm`. The rebuilt `IntelXe.kext` binary is 3,343,480 bytes and contains
the MTL media image names `mtl_huc_gsc.bin` / `mtl_gsc_1.bin`. Both final
Info.plist files again expose only the `MTL7D55` personality with `IOPCIMatch
= 7d558086`. Build warnings were unchanged non-fatal EDID signedness warnings
from inherited source. These are build-only checks: HP's display tuning and the
combined IntelXe + IntelXeFB pair have **not yet been booted on the physical
7D55**.

## Attribution and licences

Upstream source: `yusufklncc/intel-gpu-macos-driver`; Lunar Lake work:
`yuanshuai2017/intel-gpu-macos-driver` branch `lnl-130v`. Intel MTL PAT/MOCS
values come from Linux `drivers/gpu/drm/xe/xe_pat.c` and `xe_mocs.c` (MIT).
The original repository's NOTICE and file licences remain in force; the
NullMoth-derived portions are noncommercial as described there.
