# cfprism v1.1.23

## 订阅导入与优选

- 订阅管理提供 345 个 Colo 导入框和一个「自动识别」框，支持按代码、城市及国家或地区搜索。
- 单 Colo 任务可选择「测全部 Colo」或「只测已导入的 Colo」。开启全部 Cloudflare HTTPS 端口后，对六个端口分别测速。
- 同一个 IP 的 Colo 记录可跨端口复用。每个端口完成全部候选的快测后再排序，首批复核数量为每组优选数量的两倍。
- 按 Colo 和端口匹配最终入围 IP 后直接生成节点。满足同一测速路径及 IP 池等条件时，可复用快测排名及合格结果。
- 控制台出口 IP 检测显示 Cloudflare 测速端点看到的公网 IP、目标 IP 和 Colo。

## Windows AMD64 离线包

- 文件名为 cfbest-sub-gui-offline-windows-amd64.zip
- ZIP SHA-256 为 9e4e596f4d160137c8dbfb93ba9c6f9a5a2e8c498ca1034daab44b33c33deb3d
- GUI SHA-256 为 0fee6001c84beacc584bb3df6a12e3f7acc5f9c3bd6adf84996766424167241e
- 随包提供 CloudflareSpeedTest v2.3.5 和 Mihomo v1.19.34

请完整解压后运行 cfbest-sub-gui.exe。
