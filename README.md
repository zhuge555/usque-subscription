# Usque 节点订阅（ZedSecure）

从 Usque 的 VPN Gate 公开池提取，转换为 ZedSecure 可订阅的 sing-box 格式（OpenVPN 节点）。

- `verified.json`：24 小时内隧道测试通过的 740 个节点（推荐，只加这一个）
- `all-1.json` / `all-2.json` / `all-3.json`：公开池全部 4951 个节点（分三份，多数为历史节点可能已失效；为控制文件体积移除了各节点相同的 dummy 客户端证书/私钥）

在 ZedSecure 中添加订阅链接（raw 地址）即可导入。节点为 VPN Gate 志愿者服务器，上下线频繁，出口运营者可见访问地址与未加密内容，慎用。

数据提取时间：2026-12-29，上游采集 2026-12-29T03:29:44Z。
