**中文** | [English](README.en.md)

# ViceSub Native 0.3.2 无 AVX-512 修复版（x86-64-v3）

> 上游项目：[KeJunMao/ViceSub](https://github.com/KeJunMao/ViceSub) · 相关 issue：[KeJunMao/ViceSub#7](https://github.com/KeJunMao/ViceSub/issues/7)
> 本仓库 / 本发布不是官方发布，只是把官方 `native-v0.3.2` 的源码换了一个编译目标重编了一遍。

## 问题

官方 ViceSub Native 0.3.2 的 `ViceSubNative.asi` 在**不支持 AVX-512 的 CPU** 上，一进游戏就会初始化失败：

```
[ERROR] plugin init faulted: EXCEPTION_ILLEGAL_INSTRUCTION (0xC000001D) at ViceSubNative.asi+0xA027
[ERROR] plugin 'ViceSubNative.asi' faulted during vise_plugin_init: EXCEPTION_ILLEGAL_INSTRUCTION (0xC000001D)
```

表现是 VISE 菜单（F4 / Insert）能开，但按 **Ctrl + Alt + E** 没反应、游戏里也没有字幕。

原因是 `native/tools/build.py` 里的 `zig cc` 没有指定 CPU 目标，CI 构建机支持 AVX-512，产出的 `.asi` 里带了 AVX-512 指令（`+0xA027` 处就是 `62 F1 7C 48 10 01` = `vmovups zmm0, [rcx]`）。

受影响的 CPU：AMD Zen 1/2/3（Ryzen 1000–5000 全系）、Intel 12 代及以后的消费级等一切没有 AVX-512 的 x86-64 处理器。

## 修复

只有一处改动（见 `build.py.patch`）：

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

用上游 `pyproject.toml` 指定的 `ziglang==0.17.1` 重编 `ViceSubNative.asi`：

```
pip install ziglang==0.17.1
cd native
python -m tools.build
```

验证结果（本仓库产物与本机编译一致）：

| 项目 | 官方 0.3.2 | 本修复版 |
| --- | --- | --- |
| 大小 | 181,760 字节 | 190,464 字节 |
| SHA-256 | `3cf1e31c9f7cf6b742240b0fd41efe3e93097c2769fcff55be844a06c0be9502` | `f295aa3392987122cca8f3eca877d5cb137b58ee14c52688c03f87ff36265a3c` |
| `.text` 里 AVX-512（`zmm`） | 有（汇编里大量 `zmm`） | 0 处（汇编里只剩 `ymm`，即 AVX2） |

## 安装

1. 先正常装好 VISE 0.5.2 和官方 ViceSub Native 0.3.2（字幕 `catalog.vsc` 和 `settings.ini` 用官方安装器装，别用这个仓库的）。
2. 用本仓库的 `ViceSubNative.asi` 覆盖 `<运行器目录>\plugins\ViceSubNative.asi`。
3. 把 `<运行器目录>\plugins\ViceSubNative\program.json` 里的 `"sha256"` 改成：

   ```
   "sha256": "f295aa3392987122cca8f3eca877d5cb137b58ee14c52688c03f87ff36265a3c"
   ```

   （或者直接用这个仓库里的 `program.json`，其他字段没变。）

4. 正常启动游戏，进游戏按 **Ctrl + Alt + E** 打开字幕编辑器。
5. 想换回官方版：重新跑一遍官方 Program 安装包，或把 `ViceSubNative.asi` 换回原来的（安装器在 `ViceSubNative-backups\` 里有备份）。

CPU 要求降为 **x86-64-v3**（AVX2 / BMI1 / BMI2 / FMA3 / MOVBE，2013 年以后的主流 CPU 都支持）。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `ViceSubNative.asi` | 修复后的插件本体（sha256 `f295aa33…5a3c`） |
| `program.json` | 对应的程序清单（sha256 已同步为新值，其余字段同官方 0.3.2） |
| `build.py.patch` | 对官方 `native/tools/build.py` 的唯一一处改动 |
| `ViceSubNative-0.3.2-noavx512-source.zip` | 打了补丁的完整 `native/` 源码（对应 GPL-3.0 的源码）|

## 许可

ViceSub Native 为 GPL-3.0-only。本修复版基于官方 `native-v0.3.2` 标签源码，仅修改了编译参数，随附对应源码（见上表），遵循同一许可证。VISE SDK 头文件为 MIT（见源码 `third_party/vise/LICENSE`）。