# Usque 节点订阅（ZedSecure）

从 Usque 的 VPN Gate 公开池提取，转换为 ZedSecure 可订阅的 sing-box 格式（OpenVPN 节点），每天自动刷新。

- `verified.json`：24 小时内隧道测试通过的 1000 个节点（推荐，只加这一个）
- `all-1.json` / `all-2.json` / `all-3.json`：公开池全部 4952 个节点（分 3 份，多数为历史节点可能已失效；为控制文件体积移除了各节点相同的 dummy 客户端证书/私钥）
- `merged.txt`：etoneya.best / alley.serv00.net 的 whitelist、youtube、ytm、gemini、other 五类节点合并去重，共 446 个（vless/ss/vmess/trojan/hysteria2/anytls 链接列表）
- `all-merged.txt`：用户给的 20 个订阅源合并去重，共 5762 个节点（单链接）
- `all-merged-1.txt` / `all-merged-2.txt` / `all-merged-3.txt`：20 个订阅源 + CYBERPORTAL wl 仓库节点全部合并去重，共 24502 个节点（分 3 份）
- 以上链接列表均经真实 Xray 内核整组校验，解析不了的节点已剔除

在 ZedSecure 中添加订阅链接（raw 地址）即可导入。节点为 VPN Gate 志愿者服务器，上下线频繁，出口运营者可见访问地址与未加密内容，慎用。

数据提取时间：2026-12-30，上游采集 2026-12-30T01:06:40.628Z。
