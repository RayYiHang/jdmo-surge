# JDMO Hosts for Surge

[获取 JDMO.sgmodule](https://raw.githubusercontent.com/RayYiHang/jdmo-surge/main/JDMO.sgmodule)

在 Surge 的「模块」中通过 URL 安装上面的 `.sgmodule`。模块通过 `[Host]` 将下表四个精确域名映射到 JDMO 的 `45.131.65.148`。其它域名继续使用当前 DNS 设置。

| 域名 | JDMO DNS 的 UDP A 应答 | Cloudflare DNS 的 A 记录示例 |
| --- | --- | --- |
| `api-ubiservices.ubi.com` | `45.131.65.148` | `3.173.11.203` |
| `public-ubiservices.ubi.com` | `45.131.65.148` | `3.173.11.203` |
| `public-ws-ubiservices.ubi.com` | `45.131.65.148` | `166.117.116.173`、`166.117.137.155` |
| `ubiservices.ubi.com` | `45.131.65.148` | `216.98.48.115` |

2026-12-05 对比了 `178.156.195.201` 和 `1.1.1.1` 的 DNS 应答。表中四个域名的 UDP A 应答均指向 JDMO。复查 TCP A 时，`public-ws-ubiservices.ubi.com` 返回了 Ubisoft 地址，另外三个仍返回 JDMO 地址。JDMO PC 版 Steam 和 Uplay 的两个 `JD2017.exe` 都包含 `http://jdmo-services.c0llydoll.com/ubi/{version}`。该域名通过普通 DNS 即可解析到 `45.131.65.148`。三个 IPK 的 14,683 个条目中未发现主机版重定向清单。表中四项是已确认被 JDMO DNS 改写的域名，PS4、PS5 各游戏版本具体使用哪些域名仍待主机实测。

主机通过 Surge Mac 的网关模式接入时，确保 DNS 查询由 Surge 接管。若现有规则把这几个域名交给远端代理，请对它们使用 `DIRECT`，让 Surge 的本地映射生效。Ubisoft 的其他软件也可能使用这些相同域名，模块启用时也会命中。JDMO 若更换服务 IP，需更新模块中的固定 IP。

[JDMO 教程](https://c0llydoll.com/tutorial) · [Surge Host 映射](https://manual.nssurge.com/dns/local-dns-mapping.html) · [Surge 网关模式](https://manual.nssurge.com/features/gateway.html)
