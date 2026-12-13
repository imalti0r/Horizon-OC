Horizon OC KIP for Atmosphère 1.12.3
====================================

本包是 Horizon OC 2.6.1 的自定义 loader KIP，按 **Atmosphère 1.12.3** 的 loader 源码重新编译。
只替换 KIP，不改 Horizon OC 的 overlay / hoc-clk 系统模块。

适用
----
- Atmosphère 1.12.3（1.12.2 的 loader 源码与 1.12.3 相同，理论上也可用；优先 1.12.3）
- Horizon OC 2.6.1 原版，或 Horizon OC Lite（overlay + hoc-clk 系统模块保持原样）

安装
----
1. 备份原文件 `sd:/atmosphere/kips/hoc.kip`
2. 用本包的 `atmosphere/kips/hoc.kip` 覆盖
3. 重启 Switch（KIP 只在启动时加载，重载 overlay 无效）

说明
----
- 源码基座：Atmosphère 1.12.3 的 `stratosphere/loader`
- 补丁：Horizon OC 2.6.1 的 `Source/Atmosphere` loader 补丁
- 为适配 1.12.3，删除了已被 `oc/pcv` 取代的旧 loader timing 源文件：
  `oc/mariko/`、`oc/erista/`、`oc/pcv/pcv_erista.cpp`、`oc/pcv/pcv_mariko.cpp`
- 构建工具链：devkitA64 r30（GCC 16.1）+ libnx master（含 1.12.3 需要的 `FsStorageForBatchRead`）
- SHA256：6FE2DF15105E60D37214CD960F7305DE779A9B027D3B88111929810281361553

回滚
----
把备份的 `hoc.kip` 放回 `sd:/atmosphere/kips/hoc.kip`，重启。
