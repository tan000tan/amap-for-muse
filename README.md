# amap-for-muse

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-official%20Amap%20server-blue.svg)](https://lbs.amap.com/api/mcp-server/summary)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**让你的 Muse 个人助手会用高德地图。**

> Connect Amap (Gaode Maps) to your Muse personal agent — POI search, routes, weather and tap-to-navigate links via the official Amap MCP server.

## 一句话安装

把这个仓库链接发给你的 Muse，说：

```text
按这个仓库把高德地图接成自定义连接器：https://github.com/tan000tan/amap-for-muse
```

<!-- TODO(截图): docs/screenshots/amap-demo.png，问地点→返回路线/导航链接对话截图，拍摄清单见整改报告 -->

## 这是什么 / 能做什么

Muse 没有内置高德连接器。本仓库是一套现成的**自定义连接器**（connector 文档 + 调用脚本），把[高德官方 MCP Server](https://lbs.amap.com/api/mcp-server/summary)的 15 个工具接进 Muse：

- **找地点与查详情**：`maps_text_search`、`maps_around_search`、`maps_search_detail`，按距离列出周边场所与营业信息。
- **规划四种路线**：`maps_direction_walking` / `bicycling` / `driving` / `transit_integrated`。
- **天气、地理编码与测距**：`maps_weather`、`maps_geo`、`maps_regeocode`、`maps_distance`、`maps_ip_location`。
- **生成点开即用的链接**：`maps_schema_personal_map`（专属地图）、`maps_schema_navi`（导航）、`maps_schema_take_taxi`（打车唤起）。

### 实际效果与场景

```text
你：我现在要去国家图书馆，告诉我路径
Muse：已为你查到前往国家图书馆的路线（示例格式，具体距离、耗时与转向以高德实时返回为准）：
1. 从北京南站附近出发，沿主路步行
2. 按高德规划的路口指示转向
3. 沿道路直行前往国家图书馆入口
4. 到达国家图书馆
[步行导航去国家图书馆](amapuri://route/plan/?...&t=2)
（营业时间与地点详情以高德返回为准。）
```

其他常用说法：「北京南站附近1公里有什么打印店」「明天去天津之眼，几点出门」「帮我排一下去南昌两天的行程」「今天要带伞吗」。

## 实测状态

| 功能 | 状态 |
|---|---|
| `list-tools` 接入 15 个高德 MCP 工具 | ✅ 已实测 |
| 地点检索、地理编码、周边搜索与天气查询 | ✅ 已实测 |
| 步行 / 驾车 / 公交路线规划与步行导航唤起链接（`amapuri://`、`t=2`） | ✅ 已实测 |
| 专属地图 / 骑行路线 / 其余白名单工具 | ⏳ 未逐项单列实测记录（白名单已接入，详见 `connector/CONNECTOR.md`） |
| 实时语音播报与走错自动重算 | ❌ 不支持（在高德 App 内完成） |
| 收藏夹、历史记录与直接代下打车单 | ❌ 不支持（开发者 API 限制） |

## 快速开始

### 前置条件

- 一个 Muse 账号
- 一个高德开放平台账号（个人认证即可；路线规划类服务每月 15 万次免费配额，以高德控制台显示为准）
- 手机安装高德地图 App（点击导航链接时唤起）

### 步骤

1. 到[高德开放平台](https://lbs.amap.com/api/mcp-server/create-project-and-key)登录，创建应用并添加 Key，**服务平台必须选「Web服务」**（不要选 Android / iOS / Web端 JS API）。
2. 把本仓库链接发给你的 Muse，复制上方「一句话安装」里的整句发给它；Muse 会提供安全录入入口保存 Key，自动安装 `connector/` 并实测一次调用。
3. 直接说出目的地即可；给 Muse 开手机定位权限后，它能取当前位置当起点，没开也可直接口述起点。
4. **手动安装与验证**（可选）：将 `connector/` 放到 Muse 的 `~/workspace/custom-connectors/custom.amap/`，用 `credentials.request_api_access` 注册凭据（provider `amap`、api_key、query_param `key`、host `mcp.amap.com`），细节见 [connector/CONNECTOR.md](connector/CONNECTOR.md)，然后验证：
   ```bash
   python3 connector/bin/client.py list-tools
   ```
   能列出 15 个工具即接通。

## 实测踩过的坑

1. **定位坐标不要再转换。** Muse 手机定位给出的坐标可以直接当高德（GCJ-02）起点用。额外做一次 WGS84→GCJ-02 转换会把起点偏移几百米，路线方向直接反过来。
2. **步行区别用驾车导航链接。** `maps_schema_navi` 生成的是驾车导航，景区、公园等机动车开不进去的地点，终点会被甩到几百米外的可停车路口。步行用这个格式（`t=2` 是步行）：
   ```text
   amapuri://route/plan/?dlat=<纬度>&dlon=<经度>&dname=<地点名>&dev=0&t=2
   ```
3. **Key 类型别选错。** 必须是「Web服务」Key；遇 401/403 先查这一点，再确认 host 是 `mcp.amap.com`、参数名是 `key`。

## 安全说明

- **凭据存储**：高德 Key 只经 Muse 安全录入保存，脚本通过凭据代理注入，代码和文档里不含 Key。
- **权限范围**：脚本只允许调用白名单内的 15 个只读/生成链接工具，禁止重定向，不自动重试；所有操作只读，不改动你的高德账号数据。
- **谁能触发 / 陌生人处理**：仅在你自己的 Muse 会话内由你本人发起调用；定位按需取一次，不持续追踪。

### 常见限制与排障

- 这是开发者 API，不登录你的高德账号，看不到收藏与历史记录；打车仅生成唤起链接，下单付款在 App 内确认。
- 调用消耗你自己高德账号的配额；遇 401/403 先查 Key 平台是否选成「Web服务」。
- 参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)，接入问题看 [SUPPORT.md](SUPPORT.md)，安全问题看 [SECURITY.md](SECURITY.md)，版本变化看 [CHANGELOG.md](CHANGELOG.md)。觉得有用就点个 Star。

> 本项目是社区连接器，不是高德或 Muse 官方项目。高德地图及相关商标归其权利人所有。

## Muse 桥接系列

| 仓库 | 一句话 |
|---|---|
| [windows-for-muse](https://github.com/tan000tan/windows-for-muse) | 让 Muse 看图操控你的电脑 |
| [wechat-for-muse](https://github.com/tan000tan/wechat-for-muse) | 让 Muse 住进微信 |
| [amap-for-muse](https://github.com/tan000tan/amap-for-muse) | 让 Muse 会用高德地图 |
| [qq-for-muse](https://github.com/tan000tan/qq-for-muse) | 让 Muse 住进 QQ |
| [deepseek-for-muse](https://github.com/tan000tan/deepseek-for-muse) | 让 Muse 把长文本阅读与报告生成外包给 DeepSeek（非 agent） |
| [gemini-for-muse](https://github.com/tan000tan/gemini-for-muse) | 让 Muse 调用 Gemini 分担审查、编码与日常任务 |

## License

MIT
