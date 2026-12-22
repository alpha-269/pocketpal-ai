# SM7450 (Snapdragon 7 Gen 1) Hexagon v69 NPU Support

Experimental patches and cross-build tooling to enable PocketPal AI's
`ggml-hexagon` NPU backend on **SM7450 / Snapdragon 7 Gen 1** (Hexagon **`v69`**
DSP architecture, e.g. Samsung Galaxy M55s `SM-M558B`).

## What the audit found

- **Device features verified on `SM-M558B` (`SM7450`, `taro`, Android 16 / SDK 36):**
  - CPU supports `asimddp` (`dotprod`), `fphp`/`asimdhp` (`fp16`), and `i8mm`, matching `rnllama_jni_v8_2_dotprod_i8mm_hexagon_opencl`.
  - `/vendor/lib64/libcdsprpc.so`, `/vendor/lib64/libOpenCL.so`, and `/dev/adsprpc-smd` are present.
- **Why stock PocketPal AI / `llama.rn@0.13.0-rc.11` cannot use SM7450's NPU:**
  1. `llama.rn/scripts/build-hexagon-htp.sh` skips `v69` and only builds `v73 v75 v79 v81 v85`.
  2. `vendor/llama.cpp/ggml/src/ggml-hexagon/ggml-hexagon.cpp` hard-caps `opt_arch < 73` to `73`, so it always tries to load `libggml-htp-v73.so`.
  3. `vendor/llama.cpp/ggml/src/ggml-hexagon/htp/` uses four unguarded v73+ int↔float HVX conversion intrinsics (`Q6_Vsf_equals_Vw`, `Q6_Vw_equals_Vsf`, `Q6_Vhf_equals_Vh`, `Q6_Vh_equals_Vhf`). All v75/v79/v81 float intrinsics (`Q6_Vsf_vadd/vsub/vmpy`, `Q6_Vhf_vadd/vsub/vmpy`, `Q6_Wsf_vmpy*`, `Q6_Vsf_vfneg`, `Q6_Vqf32_equals_Vsf`) are already guarded by `__HVX_ARCH__`.
  4. `RNLlama.java` omits `libggml-htp-v69.so` from `HTP_LIBS` and fails all HTP extraction if any single entry is missing from assets.
  5. `src/utils/hexagonDetection.ts` does not map `SM7450` / `Snapdragon 7 Gen 1`.

## Files included

- `sm7450/patches/llama.rn-sm7450-v69.patch` — clean patch against `mybigday/llama.rn@v0.13.0-rc.11`:
  - Adds `htp/hvx-v69-compat.h` with HVX v68/v69 polyfills for the 4 conversion intrinsics (guarded by `__HVX_ARCH__ < 73`).
  - Lowers the `opt_arch` floor in `ggml-hexagon.cpp` from `73` to `69`.
  - Adds `HTP_DSP_VERSIONS` / `BUILD_HTP_V69` / `HEXAGON_HTP_DISABLE_WERROR` knobs to `scripts/build-hexagon-htp.sh`.
  - Adds `SM7450` and optional per-file `libggml-htp-v69.so` extraction to `RNLlama.java`.
- `.github/workflows/build-sm7450-npu.yml` — GitHub Actions workflow (`workflow_dispatch`) that builds `libggml-htp-v69.so`, `libOpenCL.so` link stub, `rnllama` arm64-v8a libraries, and optionally the PocketPal AI APK.
- `sm7450/Dockerfile.hexagon-v69` — x86_64 Docker build for local PC/WSL2.
- `src/utils/hexagonDetection.ts` — maps `SM7450` / `Snapdragon 7 Gen 1` under the v69-era group (`730`, alongside `SM8450`).

## Build via GitHub Actions

1. Push this branch to your fork (`alpha-269/pocketpal-ai`).
2. Open **Actions → Build SM7450 Hexagon v69 NPU → Run workflow**.
3. Leave `htp_dsp_versions` as `v69 v73` (keeps `v73` for the shared FastRPC host stub) and toggle `build_apk` if you want the APK artifact too.

## Build via Docker (x86_64 Linux / WSL2 / macOS)

```bash
docker build -f sm7450/Dockerfile.hexagon-v69 -t pocketpal-sm7450-hexagon .
docker run --rm -v "$PWD/out:/out" pocketpal-sm7450-hexagon
```

## Notes & caveats

- **Status:** The `hvx-v69-compat.h` polyfills were math-verified in Python, and the patch was verified against `mybigday/llama.rn@v0.13.0-rc.11`, **but have not yet been compiled with Qualcomm's x86_64 Hexagon SDK 6.7.0.0** (unavailable on Termux/arm64). Check the **"Inspect Hexagon SDK v69 toolchain support"** step in the workflow log first—some 6.x SDK drops omit `computev69` QuRT libraries or `toolv21_v69`, in which case an earlier Hexagon SDK (e.g. 5.x/6.x drop with v69) may be required.
- **Quantization & memory limits:** `ggml-hexagon` supports specific quantizations (primarily `Q4_0`, `Q8_0`, `IQ4_NL`, `MXFP4`) and is constrained by the ~3.5–4 GB Hexagon process domain mapping window—target small models (1B–3B/4B) with modest context.
- **Unsigned PD:** On Android 16 devices, FastRPC unsigned PD loading (`DSPRPC_CONTROL_UNSIGNED_MODULE`) depends on OEM SELinux/firmware policy; check `logcat` for `ggml-hex:` lines when testing on-device.
