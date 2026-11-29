# cfprism v1.1.24

## 桌面端工作台重构与优选体验升级

- 重构 Windows 桌面端整体 UI 为深色石墨极客工作台，统一控制台、订阅管理、任务中心、高级设置四大模块布局与窄屏响应式体验。
- 控制台展示 443 / 2053 / 2083 / 2087 / 2096 / 8443 六端口真实本地最佳 Colo、Colo 分布可视化、Top IP 明细及默认折叠的降级候选，保留持久内联出口 IP 检测面板与缓存复用决策条。
- 订阅管理改为单输入框导入（支持订阅 URL、本地文件、拖拽、Base64、VMess / VLESS / Hysteria2、Clash YAML、sing-box JSON），自动迁移旧版 `@Colo` 配置并展示 8 大地区 Colo 池映射与识别摘要；导出页新增产物状态表与默认折叠的本地订阅服务面板。
- 任务中心提供 12 阶段标准优化流水线、六端口任务监控、支持搜索与按端口/异常过滤的彩色日志终端，以及自动刷新计划；高级设置按测速路径、筛选数量漏斗、输出策略清晰分组。

## Windows AMD64 离线包

- 文件名为 cfbest-sub-gui-offline-windows-amd64.zip
- ZIP SHA-256 为 0d298f0c289fdda832dfa79b471b65f0cc406e3a07a687f74b47aa156a691bd5
- GUI SHA-256 为 c720479c30bf83338b4829fe8f860a5f329509c22024d2c07e9737b5e932e523
- 随包提供 CloudflareSpeedTest v2.3.5 和 Mihomo v1.19.34

请完整解压后运行 cfbest-sub-gui.exe。
