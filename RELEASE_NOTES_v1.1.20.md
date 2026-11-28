# cfprism v1.1.20

## 全量复核耗时修复

- 修复 v1.1.19 将端口的全部初筛记录都逐个下载复核的问题。完整复核现在遵循候选池上限，默认每端口最多 100 个候选。
- 443 端口初筛可能产生数千条记录，但不会再把全部记录串行下载。每组仍会完整复核配置允许的候选池，再参与每组和最终优选。
- 修复保留每组优选数量和最终优选数量的决选逻辑。

## Windows AMD64 离线包

- 文件名为 cfbest-sub-gui-offline-windows-amd64.zip
- ZIP SHA-256 为 53d235df143447024413480c3e6b678dd81939155b721a5b71f330750be083f4
- GUI SHA-256 为 1235369019ae57eed0ba2639cd1621a19527d951f568e8a51074d9dabe74f145
- 随包提供 CloudflareSpeedTest v2.3.5 和 Mihomo v1.19.34

请完整解压后运行 cfbest-sub-gui.exe。
