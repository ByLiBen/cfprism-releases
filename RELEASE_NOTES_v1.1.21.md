# cfprism v1.1.21

## 优选流程修复

- 保留每个端口对全部初筛候选的下载复核，完整复核使用同一批已测数据。
- 跨端口最终数量超过 N2 时，只按已经测出的速度、TTFB、延迟、丢包和 Colo 排名，不再重复发起下载复测。
- 裂变阶段按原始节点名称或国旗匹配地区，直接使用对应 Colo 的已验证 IP 池。香港节点使用 HKG，美国节点使用 LAX/SJC 等匹配池。
- 同一个 IP 出现在不同端口时按独立的 IP/端口组合参与排名。

## Windows AMD64 离线包

- 文件名为 cfbest-sub-gui-offline-windows-amd64.zip
- ZIP SHA-256 为 15c81babcfcbf7b8815181d5c957bae68dd0512c860a67436401c96311afb1a8
- GUI SHA-256 为 9dc361f0ef6c0fff4f2e2fea6e1b638f098b671474b2f3ebbd7726cef269b659
- 随包提供 CloudflareSpeedTest v2.3.5 和 Mihomo v1.19.34

请完整解压后运行 cfbest-sub-gui.exe。
