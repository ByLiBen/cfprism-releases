# cfprism v1.1.22

## 优选入口一致性修复

- 所有非跳过测速入口都执行每个端口的全量候选复核，不再因入口不同退回 100 个候选。
- 跨端口最终数量超过 N2 时，只复用每个端口已有的下载、TTFB、延迟、丢包和 Colo 结果排名，不重复下载复测。
- 裂变阶段按原始节点名称或国旗匹配对应的 Colo IP 池。香港节点使用 HKG，美国节点使用 LAX/SJC 等匹配池。

## Windows AMD64 离线包

- 文件名为 cfbest-sub-gui-offline-windows-amd64.zip
- ZIP SHA-256 为 5fc30c846b4e749be5d37e2c9cf2636cd6db2b2bda25de2dd84ebc1f8fa76b4f
- GUI SHA-256 为 56217adf39327f178488696d457552f4bce849607857e464b7f5f08dd1681159
- 随包提供 CloudflareSpeedTest v2.3.5 和 Mihomo v1.19.34

请完整解压后运行 cfbest-sub-gui.exe。
