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
- [ ] Task 7: GitHub Actions 编译 overlay（run 49006945528）| Status: In progress
- [ ] Task 8: 下载 artifact，和 2.6.1 原版 KIP/系统模块 + 中文语言文件打包
- [ ] Task 9: 用户实机验证

## 🗂️ Current Log
### [2026-12-13] 源码与构建
- **Target**: 生成 Lite overlay
- **Process**: 从 v260 复制 27MB 源码树；改 freq_choice_gui.cpp / misc_gui.cpp / global_override_gui.cpp / main_gui.cpp / base_gui.cpp；删除自定义 workflow，使用 fork 自带的 build.yml。
- **Method**: git force-push 到 imalti0r/Horizon-OC main，workflow_dispatch 触发。
- **Result**: run 49006945528 正在 Build Libnx。

---

## 📜 Archive
- 2.6.1 release 的 overlay 实际来自 2.6.0-rel；Lite 以 v260 为基准，保证与 2.6.1 的 KIP/系统模块 API 兼容。
- 极限内容只在 UI/选项层删除，底层 KIP 仍保留高频补丁；普通使用不会触发。
