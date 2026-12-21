# amap-for-muse

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-official%20Amap%20server-blue.svg)](https://lbs.amap.com/api/mcp-server/summary)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**让你的 Muse 个人助手会用高德地图。** 说一句「我现在要去棠园吃饭，告诉我路径」，它取你手机当前位置、查地点、算步行路线，再给你一个点开就能走的高德导航链接——不用自己打开高德打字搜索。

> Connect Amap (Gaode Maps) to your Muse personal agent: POI search, nearby places, weather, walking/cycling/driving/transit routes, and tap-to-navigate links, powered by the official Amap MCP server.

## 这是什么

Muse 没有内置高德连接器。本仓库是一套现成的**自定义连接器**（connector 文档 + 调用脚本），把[高德官方 MCP Server](https://lbs.amap.com/api/mcp-server/summary)接进 Muse。接好之后，你的 Muse 就能调用高德的 15 个工具：

| 能力 | 工具 |
|---|---|
| 找地点、看详情 | `maps_text_search`、`maps_around_search`、`maps_search_detail` |
| 算路线 | `maps_direction_walking` / `bicycling` / `driving` / `transit_integrated` |
| 天气、地址解析、距离 | `maps_weather`、`maps_geo`、`maps_regeocode`、`maps_distance`、`maps_ip_location` |
| 生成链接 | `maps_schema_personal_map`（专属地图）、`maps_schema_navi`（导航）、`maps_schema_take_taxi`（打车唤起） |

## 实际效果

```
你：我现在要去棠园吃饭，告诉我路径
Muse：棠园就是第三学生食堂，在你东北方向约324米，步行约4分钟：
1. 向东北走135米，右转
2. 向东走143米，左转
3. 沿新元中路向北11米，右转
4. 沿书田北道向东35米到达
[步行导航去棠园](amapuri://route/plan/?...&t=2)
食堂营业到19:00，人均约15元。
```

### 使用场景

其他能直接说的：

- 「学校附近1公里有什么打印店」→ 周边搜索，按距离列
- 「明天去天津西站，几点出门」→ 路线 + 时间倒推 + 导航链接
- 「帮我排一下去南昌两天的行程」→ 生成可导入高德 App 的专属地图
- 「今天要带伞吗」→ 天气预报

## 快速开始（约5分钟）

**前置条件**：一个 Muse 账号；一个高德开放平台账号（个人认证即可）；手机装有高德 App（点导航链接时用）。

### 1. 申请高德 Key

到[高德开放平台](https://lbs.amap.com/api/mcp-server/create-project-and-key)登录，创建应用，添加 Key，**服务平台选「Web服务」**（不要选 Android / iOS / Web端 JS API，选错用不了）。个人认证账号的路线规划类服务每月有 15 万次免费配额，日常用不完。

### 2. 让 Muse 接入

把本仓库链接发给你的 Muse，说：

```
按这个仓库把高德地图接成自定义连接器：<仓库链接>
```

Muse 会给你一个安全录入入口，把 Key 填进去（Key 进安全存储，不经过聊天记录），然后自动装好 `connector/` 里的文档和脚本，并实测一次调用验证。

### 3. 开始用

直接说目的地就行。给 Muse 开手机定位权限后，它能拿你当前位置当起点；没开就告诉它起点。

## 手动安装

如果你想自己装：把 `connector/` 放到 Muse 的 `~/workspace/custom-connectors/custom.amap/`，然后让 Muse 用 `credentials.request_api_access` 注册凭据（provider `amap`、api_key、query_param `key`、host `mcp.amap.com`），细节见 [connector/CONNECTOR.md](connector/CONNECTOR.md)。

验证：

```bash
python3 connector/bin/client.py list-tools
```

能列出 15 个工具即接通。

## 实测踩过的坑（重要）

这三条是真实使用中翻车后总结的，写进你的 Muse 记忆能少走弯路：

1. **定位坐标不要再转换。** Muse 手机定位给出的坐标可以直接当高德（GCJ-02）起点用。额外做一次 WGS84→GCJ-02 转换会把起点偏移几百米，路线方向直接反过来。
2. **校园/步行区别用驾车导航链接。** `maps_schema_navi` 生成的是驾车导航，食堂、教学楼这类车开不进去的地点，终点会被甩到几百米外的可停车路口。步行用这个格式（`t=2` 是步行）：
   ```
   amapuri://route/plan/?dlat=<纬度>&dlon=<经度>&dname=<地点名>&dev=0&t=2
   ```
3. **Key 类型别选错。** 必须是「Web服务」Key；401/403 先查这个，再怀疑别的。

## 限制

- 这是开发者 API，不是登录你的高德账号：看不到收藏和历史记录。
- 实时语音播报、走错自动重算在高德 App 里完成；Muse 负责查路线、算时间、生成链接，你点开开始导航。
- 打车只能生成唤起链接，下单付款在 App 里确认。
- 调用消耗你自己高德账号的配额。

## 安全

- Key 只经 Muse 安全录入保存，脚本通过凭据代理注入，代码和文档里没有 Key。
- 脚本只允许调用白名单内的 15 个只读/生成链接工具，禁止重定向，不自动重试。
- 所有操作只读，不改你的高德账号数据。

## 推广与被搜到

仓库描述建议：`Connect Amap (Gaode Maps) to Muse personal agent — POI search, routes, weather and tap-to-navigate links via the official Amap MCP server. 让 Muse 会用高德地图。`

Topics 建议：`muse`、`amap`、`gaode`、`mcp`、`mcp-server`、`maps`、`navigation`、`personal-agent`、`china`、`ai-agent`

更完整的推广清单见 [PROMOTION.md](PROMOTION.md)。

## FAQ

**401 / 403 是什么问题？** 先查 Key 服务平台是不是「Web服务」，这是最常见原因；其次确认 Muse 凭据注册的 host 是 `mcp.amap.com`、参数名是 `key`。

**为什么导航终点跑到几百米外？** 用了驾车导航链接。步行场景用 README「实测踩过的坑」第 2 条的步行链接格式。

**Muse 不知道我在哪？** 给 Muse 开手机定位权限，或直接告诉它起点。定位是按需取一次，不是持续追踪。

**配额够用吗？** 个人认证账号路线规划类每月 15 万次，个人日常使用可以忽略；以高德控制台显示为准。

## 参与贡献

真实使用中踩到的坑最受欢迎，见 [CONTRIBUTING.md](CONTRIBUTING.md)。接入问题看 [SUPPORT.md](SUPPORT.md)，安全问题看 [SECURITY.md](SECURITY.md)，版本变化看 [CHANGELOG.md](CHANGELOG.md)。

觉得有用就点个 Star，让更多 Muse 用户能搜到它。

> 本项目是社区连接器，不是高德或 Muse 官方项目。高德地图及相关商标归其权利人所有。

## License

MIT
