# Flint 2 二级路由实践

**交给 Agent**：先读 [AGENTS.md](AGENTS.md)，按 [复现实操](replicate.md) 和 [站点参数](site.example.json) 做只读差异检查，最后填写 [验收表](verification.md)。示例不含可用节点，请在本地补齐参数。

保留家庭主路由，用 Flint 2 为两个网段提供不同的网络出口。验收的关键是指定路径失效时能否阻止未经许可的直连。

**2027-01-01 版** · 参考 GL-MT6000、原厂 OpenWrt 21.02 系固件、fw3/iptables、OpenClash 0.48.002 与 Mihomo 1.19.36。不同版本以实际生成规则为准。本文不包含节点或安装脚本。

## 先划分网络，再验证出口

家庭主路由 LAN 接 Flint 2 WAN。日常办公设备可留在主路由。二级路由采用路由模式，主网与访客网分别提供 DHCP 和 DNS。

| 入口 | 正常路径 | 故障要求 |
|---|---|---|
| 主网 | 仅必要例外直连，其余受保护流量交给上游 A | 不借用 B 或原生 WAN |
| 访客网 | 按批准清单直连，其余交给上游 B | 不借用 A，不能访问主网或管理面 |
| 未知来源 | 默认拒绝 | 不能落入专用策略组 |

参考实现用 OpenClash 透明接管，Mihomo 按来源网段选择两条回环监听的 SSH 本地转发，远端服务分别处理两种出口。SSH 本地转发仅承载 TCP。即使有两条隧道，共用中转仍会产生共同故障。

1. 离线备份、保留现场管理入口，先用非生产终端。不要在唯一远程管理路径上做断网实验。
2. 核对每个物理口所属网桥、DHCP、网关和 DNS。独立 WAN 架构不能套用单臂旁路由的关 DHCP 教程。
3. 检查发给路由器的 INPUT、经路由器转发的 FORWARD 和路由器代发的 OUTPUT。代理链消失后不能仍有宽泛的 WAN 放行。
4. 验证 DNS 与透明接管。访客只开放必要服务，不要为修复断网而放开整个管理面。
5. 按[验收表](verification.md)分别测试正常、单路故障、共同故障和恢复。

## 踩过的坑

- **两层代理影响归因。** 同一 Wi-Fi 下，终端 TUN 开启时两个 HTTPS 目标出口不同，暂时退出后两个目标一致。两轮执行环境也不同，只能提示本机分流参与。浏览器、CLI 和子进程应分别测。
- **检测绿灯可能是误报。** STUN 失败、测试权限受限或 DNS 失败都可能表现为零响应。需要正向对照和防火墙计数。
- **访客经代理访问内网。** 单看 FORWARD 可能漏掉代理代发的 OUTPUT。直连与经代理路径都要检查。
- **隧道有监听，服务仍然可能中断。** 分层观察进程、端口、终端请求、出口身份及恢复耗时。

## DNS 模式取舍

已有 fake-ip 稳定时保留现状。虚拟地址是本地映射，仅凭检测到映射不能推断公网泄漏。若出现可复现的兼容性问题，再对照 redir-host 的生成配置、非标准端口、共享 CDN、冷缓存及单路故障。

[OpenClash 配置生成](https://github.com/vernesong/OpenClash/blob/v0.48.002/luci-app-openclash/root/usr/share/openclash/yml_change.sh#L547-L572) 会按开关设置 respect-rules 和 sniffer。[fw3 分支](https://github.com/vernesong/OpenClash/blob/v0.48.002/luci-app-openclash/root/etc/init.d/openclash#L2357-L2364) 对常用端口集合之外的流量可执行 RETURN，后续行为取决于调用链。两种模式都可能受共享上游影响。参考 [Mihomo DNS](https://wiki.metacubex.one/config/dns/) 和[解析器缓存](https://github.com/MetaCubeX/mihomo/blob/v1.19.36/dns/resolver.go#L151-L182)。

## 是否换成 WireGuard

[WireGuard](https://www.wireguard.com/) 经 UDP 承载 IP 包。传输方式改变后，出口授权、DNS、故障策略仍须另行设计。先量化丢包、恢复时长和维护成本，再决定是否迁移。

[社区文章](https://x.com/i/article/2137112996006834176)及[配套项目](https://github.com/ywachao/openwrt_luci_ui)提供按设备选择模式的思路。作者自述用新版 OpenWrt 和 nftables。本文未审计其安装程序，fw3 上不能直接照搬。时延和出口评分不能用于预测第三方账号处罚。使用服务应遵守其条款和地区要求。
