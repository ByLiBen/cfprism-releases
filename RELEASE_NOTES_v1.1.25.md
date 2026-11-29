# cfprism v1.1.25

## 分阶段优选

- 每个端口对通过延迟初筛的 IP 做 1 MiB 中测。等中测全部完成后，再根据实测成绩选出长测候选。
- 长测覆盖领先结果、接近入围线的结果及按排名和 Colo 抽查的候选。抽查候选进入端口前 N1 时，增加同一排名区间的长测样本。每批长测和补测全部完成后再选优。
- HTTP 429 触发共享退避和有限重试。任务中心分别显示中测和长测中的限流未测数量。

## Windows AMD64 离线包

- 文件名为 cfbest-sub-gui-offline-windows-amd64.zip
- ZIP SHA-256 为 8044f3af890dafbbf776e85f5cbdf2ae0179cc068aa6a8ba52a6f39a85ca3305
- GUI SHA-256 为 c5b9dc5e22916a67f064f0cee25265a1e5424914e8b9bff084b899103894b6a8
- 随包提供 CloudflareSpeedTest v2.3.5 和 Mihomo v1.19.34

请完整解压后运行 cfbest-sub-gui.exe。
