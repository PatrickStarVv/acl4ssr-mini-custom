# ACL4SSR Mini 自用规则

适用于 Clash / Mihomo 的订阅转换配置。国内常用服务直连，命中广告规则的请求直接拦截，其余未匹配的流量交给 **🚀 节点选择**。

[查看配置](./ACL4SSR_Mini_Custom.ini) · [上游规则库](https://github.com/ACL4SSR/ACL4SSR) · [订阅转换说明](https://github.com/tindy2013/subconverter/blob/master/README-cn.md)

## 快速使用

将下面的地址复制到订阅转换服务的 **远程配置**（`config`）栏。原始订阅链接填在 **订阅地址** 栏。

```text
https://raw.githubusercontent.com/PatrickStarVv/acl4ssr-mini-custom/refs/heads/main/ACL4SSR_Mini_Custom.ini
```

1. 选择 **Clash** 格式，生成包含节点和规则的订阅链接。
2. 在 Clash Verge Rev 等客户端中导入生成的链接，切换到 **规则模式**，按需开启系统代理或 TUN。
3. 打开 **🚀 节点选择**，手动指定节点，或选择 **⚡ 自动选择** 启用故障切换。

> 原始订阅链接可能包含访问凭据。请使用自建或可信的转换服务，避免公开分享原始链接和转换后的链接。

## 流量怎么走

从上到下匹配，第一条命中的规则决定流量去向。

| 匹配顺序 | 流量或规则集 | 处理方式 |
| :---: | --- | --- |
| 1 | 局域网、白名单（`LocalAreaNetwork`、`UnBan`） | 直连 `DIRECT` |
| 2 | 广告、应用内广告（`BanAD`、`BanProgramAD`） | 拦截 `REJECT` |
| 3 | `GoogleCN`、`SteamCN`、`Microsoft` | 直连 `DIRECT` |
| 4 | `Telegram`、`ProxyMedia`、`ProxyLite` | 🚀 节点选择 |
| 5 | `ChinaDomain`、`ChinaCompanyIp`、`GEOIP,CN` | 直连 `DIRECT` |
| 6 | 其余流量（`FINAL`） | 🚀 节点选择 |

**⚡ 自动选择** 使用 [`fallback`](https://wiki.metacubex.one/config/proxy-groups/fallback/)。配置的检测间隔为 200 秒。当前节点超时时，按列表顺序选用第一个可用节点，因此建议把常用节点排在前面。

**Gemini** 当前没有独立策略组，和其他服务一样按上表匹配。

## 订阅转换模板

在转换页面填写配置时，直接使用上面的原始地址即可。手动拼接链接时，需分别对订阅地址和配置地址做 URL 编码。

<details>
<summary>通用模板 · 不按节点名称筛选</summary>

以下示例假设本机已运行 subconverter。将 `YOUR_AIRPORT_URL_1` 替换为编码后的订阅地址。合并多份订阅时，用 `%7C` 连接分别编码后的地址。

```text
http://127.0.0.1:25500/sub?target=clash&url=YOUR_AIRPORT_URL_1&config=https%3A%2F%2Fraw.githubusercontent.com%2FPatrickStarVv%2Facl4ssr-mini-custom%2Frefs%2Fheads%2Fmain%2FACL4SSR_Mini_Custom.ini&list=false
```

</details>

<details>
<summary>自用模板 · 筛选台湾、美国、新加坡节点并重命名排序</summary>

此模板使用第三方转换服务 `api.wcc.best`。将 `YOUR_AIRPORT_URL_1` 和 `YOUR_AIRPORT_URL_2` 分别替换为编码后的订阅地址。只有一份订阅时，删除 `%7CYOUR_AIRPORT_URL_2`。

| 原节点名包含 | 重命名后的顺序 |
| --- | --- |
| `TW` 和编号 | A-台湾01 → B-台湾04 → C-台湾03 |
| `US` 和编号 | D-美国03 → E-美国10 |
| `新加坡` 和线路类型 | F-新加坡BGP → G-新加坡DRT |

```text
https://api.wcc.best/sub?target=clash&url=YOUR_AIRPORT_URL_1%7CYOUR_AIRPORT_URL_2&insert=false&config=https%3A%2F%2Fraw.githubusercontent.com%2FPatrickStarVv%2Facl4ssr-mini-custom%2Frefs%2Fheads%2Fmain%2FACL4SSR_Mini_Custom.ini&include=TW.*(%3F%3A01%7C03%7C04)%7CUS.*(%3F%3A03%7C10)%7C%E6%96%B0%E5%8A%A0%E5%9D%A1.*(%3F%3ADRT%7CBGP)&emoji=false&list=false&tfo=false&scv=false&fdn=false&expand=false&sort=true&udp=true&new_name=true&rename=%5E.*(%3F%3ATW%7C%E5%8F%B0%E6%B9%BE).*01.*%24%40A-%E5%8F%B0%E6%B9%BE01%60%5E.*(%3F%3ATW%7C%E5%8F%B0%E6%B9%BE).*04.*%24%40B-%E5%8F%B0%E6%B9%BE04%60%5E.*(%3F%3ATW%7C%E5%8F%B0%E6%B9%BE).*03.*%24%40C-%E5%8F%B0%E6%B9%BE03%60%5E.*(%3F%3AUS%7C%E7%BE%8E%E5%9B%BD).*03.*%24%40D-%E7%BE%8E%E5%9B%BD03%60%5E.*(%3F%3AUS%7C%E7%BE%8E%E5%9B%BD).*10.*%24%40E-%E7%BE%8E%E5%9B%BD10%60%5E.*%E6%96%B0%E5%8A%A0%E5%9D%A1.*BGP.*%24%40F-%E6%96%B0%E5%8A%A0%E5%9D%A1BGP%60%5E.*%E6%96%B0%E5%8A%A0%E5%9D%A1.*DRT.*%24%40G-%E6%96%B0%E5%8A%A0%E5%9D%A1DRT
```

节点筛选、重命名和排序由 `include`、`rename`、`sort` 控制。如果节点名称不匹配，改用通用模板。`scv=false` 保留证书校验，`udp=true` 请求启用 UDP，实际可用性取决于节点支持。

</details>

## 更新与排查

- **配置更新后**，在客户端刷新转换后的订阅。若仍显示旧规则，检查转换服务是否缓存了配置。
- **只有节点，没有规则**，检查 `config` 是否指向上面的原始文件，并确认已关闭「仅输出节点」。
- **网站没有按预期分流**，在客户端的连接详情里查看实际命中的规则和策略组。
