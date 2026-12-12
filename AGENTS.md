# Agent State Log — horizon-oc-lite

## 🗂️ Project
- **Path**: E:\Folders\Opencode\horizon-oc-lite\
- **Theme**: Horizon OC Lite（普通超频版，个人自用）
- **Created**: 2026-12-13

## 🎯 Current Goal
基于 Horizon OC 2.6.0-rel 源码做 Lite 版：去掉极限超频内容，保留到 Safe Max 的普通 CPU/GPU/内存超频，并编译成可替换的 overlay。

## 📋 TodoList
- [x] Task 1: 建立独立源码树（保留 libultrahand 源码，不依赖 submodule）
- [x] Task 2: 频率选择按 Safe Max 过滤（CPU/GPU/内存/显示）
- [x] Task 3: 删除 Experimental、Display、Uncapped、High/Extreme UV、GPU 自定义电压表、RAM 时序/延迟、SOC 电压表、DVB、SoC Max Volt、充电流覆盖
- [x] Task 4: CPU/GPU/内存上限收紧，移除官方更新入口，版本后缀改为 Lite
- [x] Task 5: 放入 634 条简体中文语言文件
- [x] Task 6: 推到 imalti0r/Horizon-OC fork，复用上游 build.yml
- [x] Task 7: GitHub Actions 编译 overlay | Output: run 49015857000 成功，run 49006945528/49007306751/49009189853/49010748478/49012253124/49014029128 分别暴露 workflow 缺目录、KIP 补丁不匹配等问题
- [x] Task 8: 下载 artifact，和 2.6.1 原版 KIP/系统模块 + 中文语言文件打包 | Output: build/Horizon-OC-2.6.1-Lite-zhCN-overlay.zip、...-full.zip
- [x] Task 9: 掌机 GPU 768MHz 硬上限 | Output: clock_manager.cpp 的 GetMaxAllowedHz 在非 Docked 时把 GPU max 压到 768MHz；构建 run 49039053452 成功，exefs.nsp SHA256 57F25F01A50EE044D5DA466C21FB33D076801F530AB641E7515301F44585FCB4
- [x] Task 10: 重新打包（overlay + 补丁 sysmodule + 中文） | Output: build/Horizon-OC-2.6.1-Lite-zhCN-gpu768.zip、...-gpu768-full.zip
- [ ] Task 11: 用户实机验证 | Status: Pending

## 🗂️ Current Log
### [2026-12-13] 源码与构建
- **Target**: 生成 Lite overlay 并打包
- **Process**: 从 v260 复制源码树；改 freq_choice_gui.cpp / misc_gui.cpp / global_override_gui.cpp / main_gui.cpp / base_gui.cpp；复用 fork 上游 build.yml。为让上游 workflow 跑通：用 v261 的 ams_ver/loader 补丁仍不匹配，改为清空 OC loader 补丁（KIP 用 stock，仅取 overlay）；补 dist/atmosphere/kips 目录；Makefile 把产物复制到字面量 `$DIST_DIR` 目录供 upload-artifact 使用。
- **Method**: force-push 到 imalti0r/Horizon-OC main，workflow_dispatch 触发；run 49015857000 成功并产出 artifact。
- **Result**: overlay SHA256 FCC44E72216D559EA4801A45688D0F646A47707DA300053F9791E75499147123；overlay 包 511,577 B / full 包 1,645,795 B。
### [2026-12-13] 掌机 GPU 768MHz 硬上限
- **Target**: 非底座模式 GPU 最高 768MHz；底座不限。
- **Process**: 在 sysmodule 的 clock_manager.cpp 拆出 GetBaseMaxAllowedHz，新增 GetMaxAllowedHz 包装；非 Docked 且 maxHz 为 0 或 >768MHz 时压到 768MHz。overlay Makefile 把 sysmodule/out/hoc-clk.nsp 复制到 artifact 的 $DIST_DIR/exefs.nsp。
- **Method**: run 49039053452（commit 217a50b）编译成功。
- **Result**: exefs.nsp 181,203 B，SHA256 57F25F01A50EE044D5DA466C21FB33D076801F530AB641E7515301F44585FCB4；新包 652,963 B / 1,646,885 B。

---

## 📜 Archive
- 2.6.1 release 的 overlay 实际来自 2.6.0-rel；Lite 以 v260 为基准，保证与 2.6.1 的 KIP/系统模块 API 兼容。
- 极限内容只在 UI/选项层删除，底层 KIP 仍保留高频补丁；普通使用不会触发。
