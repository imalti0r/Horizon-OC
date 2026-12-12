Horizon OC Lite (normal OC edition)
===================================

个人自用版：去掉极限超频内容，只保留到插件自身标记的 Safe Max。

改动：
- CPU 频率上限：Mariko 1963MHz（未开高降压）/ 2397MHz（开启高降压）；
  Erista 1785MHz（未开降压）/ 2091MHz（开启降压）。
  超过上限的 Unsafe / Absolute 频率不再出现在频率选择列表。
- GPU 频率上限：Mariko 998.4MHz（无降压）/ 1075.2MHz（SLT）/ 1152MHz（HiOPT）；
  Erista 921.6MHz（无降压）/ 960MHz（降压表）。
- 内存频率上限：Mariko 2933MHz，Erista 2133MHz。
- 移除 Experimental Settings 菜单、Uncapped Clocks、充电流/输入电流覆盖、
  显示刷新率超频、SOC 自定义电压表、DVB Shift、RAM 时序/延迟编辑器、
  GPU 自定义电压表、High UV / Extreme UV 表。
- 保留：CPU/GPU/内存常规超频、降压表、调频器、过热保护、Auto CPU RAM OC。
- 移除官方更新菜单，避免一键更新把 Lite 覆盖回原版。

安装：
1. 把 horizon-oc-overlay.ovl 放到 sd:/switch/.overlays/，覆盖原文件。
2. 把 config/horizon-oc/lang/zh-cn.json 放到 sd:/config/horizon-oc/lang/。
3. 重启两次。
