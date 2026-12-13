# Agent State Log — horizon-oc-atmo-v260

## 🗂️ Project
- **Path**: E:\Folders\Opencode\horizon-oc-atmo-v260\
- **Theme**: Horizon OC 2.6.1 原版 KIP 适配 Atmosphère 1.12.3
- **Created**: 2026-12-13

## 🎯 Current Goal
把原版 Horizon OC 2.6.1 的 loader KIP 适配到最新 Atmosphère 1.12.3，产出可替换的 `hoc.kip`，并保持原版 overlay / hoc-clk 系统模块不变。

## 📋 TodoList
- [x] Task 1: 拉取原版 Horizon OC 2.6.1，确认 KIP 补丁与 Atmosphère 1.12.3 loader 的差异
- [x] Task 2: 用 v2.6.0 基座 + 2.6.1 loader 补丁 + `ams_ver=1.12.3` 组装源码
- [x] Task 3: 删除与 `oc/pcv` 重复的旧 loader timing/PCV 源文件，解决重复符号
- [x] Task 4: 本地 devkitA64 r30 + libnx master 编译 `loader.kip`，hactool 解压为 `hoc.kip`
- [x] Task 5: 打包 KIP-only、原版全量、Lite 全量 | Output: KIP zip 197,733 B；原版 full 1,912,053 B；Lite full 1,620,142 B；均不含 Atmosphère 的 exosphere.bin
- [ ] Task 6: 用户实机验证

## 🗂️ Current Log
### [2026-12-13] KIP 1.12.3 构建
- **Target**: 产出原版 Horizon OC 2.6.1 的 1.12.3 KIP。
- **Process**: 以 `2.6.0-rel` 为基座（保留原版 overlay/sysmodule 布局），叠加 `2.6.1` 的 `Source/Atmosphere` loader 补丁；`ams_ver` 设为 1.12.3。删除 `oc/mariko`、`oc/erista`（旧 timing）和 `oc/pcv/pcv_erista.cpp`、`pcv_mariko.cpp`（旧 PCV）以消除重复符号。
- **Method**: 本地下载 devkitA64 r30（GCC 16.1）、newlib、switch-tools、general-tools、hactool；构建 libnx master 安装到 `D:\DevEnv\devkitPro`；`make -C stratosphere/loader` 后 `hactool -t kip1 ... --uncompress=hoc.kip`。
- **Result**: `hoc.kip` 441,508 B，SHA256 `6FE2DF15105E60D37214CD960F7305DE779A9B027D3B88111929810281361553`。
- **Packages**: KIP zip SHA256 `8C944821FA041CD8571B091F87BE2C5DAFB7F1E256CA81474B18F6F36C9A4EBC`；原版 full `B6C7D2F0EB5CA057401F1868B06D7335EF750334FA1825222EC6DB7E621931A8`；Lite full `69E4B00B290807E60BF139059389190E30154F57E37D64B81D381FCE0DAE7A86`。

---

## 📜 Archive
- 2.6.1 的 `ams_ver.txt` 仍是 1.11.2，但 loader 补丁实际对应 1.12.x；用 1.11.2 会报 `Npdm::flags0`/`DecompressZstd...` 等错误。
- 2.6.1 源里同时存在旧 `oc/mariko`、`oc/erista` 与新 `oc/pcv`，同时编译会出现 `CalculateTimings`/`InstallHooks` 重复定义；以 `oc/pcv` 为准。
- 最新 Atmosphère 1.12.3 需要 libnx master（`FsStorageForBatchRead`），v4.12.0 会编译失败。
