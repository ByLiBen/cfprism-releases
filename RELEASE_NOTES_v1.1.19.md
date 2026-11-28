# cfprism v1.1.19

## Colo 识别与线路优选

- Windows 桌面版按端口复核全部初筛候选，每个端口取该组的前几名。排名同时考虑首字节等待和下载速度，Colo 优先取自同一次下载响应。
- 「高级设置 → 挖掘策略」新增「每组优选数量」和「最终优选数量」，默认分别为 10 和 60。各组入围总数超过最终数量时统一复测，取最终排名靠前的 IP 和端口组合。入围总数在限额内时直接合并。
- 一键优化按订阅实际使用的端口决选，并用入围组合生成优选节点。升级后的首次 Colo 识别会重新生成画像。全量复核的耗时取决于候选数量。

## Windows AMD64 离线包

- 文件名为 cfbest-sub-gui-offline-windows-amd64.zip
- ZIP SHA-256 为 32e851db1a1d9b4dfa0230ab25883920723a9c3743f923d3ae7531ecfe1c0f67
- GUI SHA-256 为 587b11562668aea3ed132db75a65d5cff0ac7b278bdcb9392e0e98e57ae4ee28
- 随包提供 CloudflareSpeedTest v2.3.5 和 Mihomo v1.19.34

请完整解压后运行 cfbest-sub-gui.exe。
