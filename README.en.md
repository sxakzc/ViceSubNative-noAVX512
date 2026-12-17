[中文](README.md) | **English**

# ViceSub Native 0.3.2 — no-AVX-512 build (x86-64-v3)

> Upstream project: [KeJunMao/ViceSub](https://github.com/KeJunMao/ViceSub) · Related issue: [KeJunMao/ViceSub#7](https://github.com/KeJunMao/ViceSub/issues/7)
> This repo / release is not an official release. It is the official `native-v0.3.2` source rebuilt with a different CPU target.

## The problem

On CPUs **without AVX-512**, the official ViceSub Native 0.3.2 `ViceSubNative.asi` fails to initialize as soon as the game starts:

```
[ERROR] plugin init faulted: EXCEPTION_ILLEGAL_INSTRUCTION (0xC000001D) at ViceSubNative.asi+0xA027
[ERROR] plugin 'ViceSubNative.asi' faulted during vise_plugin_init: EXCEPTION_ILLEGAL_INSTRUCTION (0xC000001D)
```

Symptom: the VISE menu (F4 / Insert) opens, but **Ctrl + Alt + E** does nothing and no subtitles appear in game.

Cause: `zig cc` in `native/tools/build.py` does not pin a CPU target. The CI runner supports AVX-512, so the produced `.asi` contains AVX-512 instructions (at `+0xA027`: `62 F1 7C 48 10 01` = `vmovups zmm0, [rcx]`).

Affected CPUs: AMD Zen 1/2/3 (all Ryzen 1000–5000), Intel 12th gen and later consumer parts — anything without AVX-512.

## The fix

A single change (see `build.py.patch`):

```diff
--- a/native/tools/build.py
+++ b/native/tools/build.py
@@ -23,8 +23,9 @@ def compile_binary(sdk, files, output, *, shared=False, testing=False):
                f'-DVSN_VERSION="{VERSION}"', "-I", str(sdk), "-I", "src"]
     command += ["-O0", "-UNDEBUG"] if testing else ["-O2", "-s"]
     if shared:
         command += ["-shared"]
     else:
         command += ["-municode"]
+    command += ["-mcpu=x86_64_v3"]
     command += [*map(str, files), "-lcabinet", "-lgdi32", "-luser32", "-o", str(output)]
     subprocess.run(command, cwd=ROOT, check=True)
```

Rebuild `ViceSubNative.asi` with `ziglang==0.17.1` (the version pinned by the upstream `pyproject.toml`):

```
pip install ziglang==0.17.1
cd native
python -m tools.build
```

Verification (this repo's artifact is byte-identical to a local rebuild):

| Item | Official 0.3.2 | This build |
| --- | --- | --- |
| Size | 181,760 bytes | 190,464 bytes |
| SHA-256 | `3cf1e31c9f7cf6b742240b0fd41efe3e93097c2769fcff55be844a06c0be9502` | `f295aa3392987122cca8f3eca877d5cb137b58ee14c52688c03f87ff36265a3c` |
| AVX-512 (`zmm`) in `.text` | present | none (only `ymm`, i.e. AVX2) |

## Install

1. Install VISE 0.5.2 and the official ViceSub Native 0.3.2 as usual (use the official installer for `catalog.vsc` and `settings.ini`).
2. Replace `<runner>\plugins\ViceSubNative.asi` with the `ViceSubNative.asi` from this repo.
3. Set `"sha256"` in `<runner>\plugins\ViceSubNative\program.json` to:

   ```
   "sha256": "f295aa3392987122cca8f3eca877d5cb137b58ee14c52688c03f87ff36265a3c"
   ```

   (or just use the `program.json` from this repo — all other fields are unchanged.)

4. Launch the game normally and press **Ctrl + Alt + E** to open the subtitle editor.
5. To go back to the official build: re-run the official Program installer, or restore the original `ViceSubNative.asi` (the installer keeps a backup under `ViceSubNative-backups\`).

CPU requirement is now **x86-64-v3** (AVX2 / BMI1 / BMI2 / FMA3 / MOVBE — mainstream CPUs since 2013).

## Files

| File | Description |
| --- | --- |
| `ViceSubNative.asi` | Fixed plugin (sha256 `f295aa33…5a3c`) |
| `program.json` | Matching program manifest (sha256 updated; all other fields identical to official 0.3.2) |
| `build.py.patch` | The single change to the official `native/tools/build.py` |
| `ViceSubNative-0.3.2-noavx512-source.zip` | Full `native/` source with the patch applied (corresponding source for GPL-3.0) |

## License

ViceSub Native is GPL-3.0-only. This build is based on the official `native-v0.3.2` tag, only the compiler target flag was changed, and the corresponding source is included (see above). The VISE SDK headers remain MIT (see `third_party/vise/LICENSE` in the source).