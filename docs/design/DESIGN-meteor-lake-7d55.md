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

## Attribution and licences

Upstream source: `yusufklncc/intel-gpu-macos-driver`; Lunar Lake work:
`yuanshuai2017/intel-gpu-macos-driver` branch `lnl-130v`. Intel MTL PAT/MOCS
values come from Linux `drivers/gpu/drm/xe/xe_pat.c` and `xe_mocs.c` (MIT).
The original repository's NOTICE and file licences remain in force; the
NullMoth-derived portions are noncommercial as described there.
