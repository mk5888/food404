# 食安404 · 中国食品安全事件档案（food404）

> 2003 年以来中国大陆食品安全、校园食安、疫苗与药品安全事件的公开档案：**411 起去重事件**，逐条附官方通报或主流媒体报道来源。

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Static Site](https://img.shields.io/badge/site-static%20HTML%2BJSON-informational)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-mk5888.github.io%2Ffood404-2ea44f)

| 项目 | 网址 |
| --- | --- |
| 线上主站（canonical） | https://food404.eu.cc/ |
| GitHub Pages 镜像 | https://mk5888.github.io/food404/ |
| 源代码仓库 | https://github.com/mk5888/food404 |

## 项目定位

「食安404」把散落在通报、判决书和媒体报道里的食品安全事件整理成可检索的档案库，分为四个栏目：

- **食品事件**（乳制品、肉类、食用油、蛋类、添加剂、餐饮连锁、过期变质等）
- **校园食安**（幼儿园到高校的食堂中毒、卫生、营养餐、腐败、异物、投毒）
- **疫苗事件**（造假、非法经营、过期、错种、效价不合格、不良反应）
- **药品事件**（假药、集采质量、飞检/GMP、说明书警示、中药不良反应、抽检不合格、回流药）

每个事件都有独立的静态页面（`/e/<id>.html`）与锚点深链接（`/#ev-<id>`），站内还提供 RSS、Sitemap、Schema.org `Dataset` 结构化资料及 JSON／CSV 全量下载。站点为纯静态（`index.html` + JSON），无后端；GitHub Pages 版本由洛杉矶 VPS 自动同步，HTML 资源路径已改为相对路径以兼容 `/food404/` 子路径。

## 核心功能

- **总览统计**：去重事件总数 411、四栏目数量、分类分布、高频企业／品牌、年份走势。
- **分类浏览与筛选**：按栏目、年份、省份、类别、品牌关键词搜索筛选。
- **418 个独立事件页**：每起事件一页，含事件概述、危害、处理结果、来源链接、结构化资料（Article）。
- **深链接分享**：`#ev-<id>` 锚点与「复制链接」按钮。
- **自动抓取动态**：食品／校园／疫苗／药品四组 Google News RSS 定时抓取（明确标注「自动抓取・未逐条人工核实」）。
- **数据下载**：`food404-all.json`、`food404-all.csv`，以及 `sitemap.xml`、`rss.xml`、`robots.txt`。
- **分享封面**：`og-cover.png`（1200×630）与 `apple-touch-icon.png`、`icon-192/512.png`。

## 数据概况（快照：2026-12-27 UTC）

| 指标 | 数值 |
| --- | --- |
| 去重事件总数（`food404-all.json`） | **411** 起 |
| 食品事件 | 139 起（`incidents.json` 146 条，其中 7 起与校园／药品重复，总表只计一次） |
| 校园食安 | 108 起 |
| 疫苗事件 | 51 起 |
| 药品事件 | 113 起 |
| 时间跨度 | 2003-02-23 — 2026-12-26 |
| 来源链接总数（总表） | 779 条 |
| 事件独立页面 | 418 个（411 个现行事件 + 7 个去重前旧链接保活页） |
| 食品新闻（`news.json`） | 353 条，更新于 2026-12-27 08:45 UTC |
| 校园新闻（`campus-news.json`） | 15 条，更新于 2026-12-27 08:51 UTC |
| 疫苗新闻（`vaccine-news.json`） | 13 条，更新于 2026-12-27 08:47 UTC |
| 药品新闻（`drug-news.json`） | 29 条，更新于 2026-12-27 08:54 UTC |

各栏目分类（节选）：

| 栏目 | 主要分类 |
| --- | --- |
| 食品事件（`incidents.json`，146 条） | 乳制品 34、肉类 20、食用油 15、蛋类 13、其他 13、添加剂 8、餐饮连锁 8、过期变质 7、农药兽药、水产、粮油、调味品等 |
| 校园食安（`campus.json`，108 条） | 食物中毒 39、食堂卫生 24、营养餐 19、腐败 12、异物 6、投毒 5、其他 3 |
| 疫苗事件（`vaccine.json`，51 条） | 造假 20、非法经营 9、其他 6、过期 4、错种 4、不良反应 3、效价不合格 3、采购腐败 1 |
| 药品事件（`drug.json`，113 条） | 假药 24、集采/质量 18、飞检/GMP 12、说明书警示 10、中药不良反应 9、抽检不合格 8、劣药/污染 7、医保回流药 5 等 |

## 数据文件与字段

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| `index.html` | 前端模板 + 静态预渲染（总览、分类统计、精选事件 + 最新事件卡片） | ~64 KB |
| `e/<id>.html` | 单条事件静态页（418 个） | ~6–10 KB / 页 |
| `food404-all.json` | 四栏目合并去重总表（411 条） | ~661 KB |
| `food404-all.csv` | 总表 CSV 版本 | ~509 KB |
| `incidents.json` | 食品事件（146 条） | ~150 KB |
| `campus.json` | 校园食安（108 条） | ~120 KB |
| `vaccine.json` | 疫苗事件（51 条） | ~75 KB |
| `drug.json` | 药品事件（113 条） | ~219 KB |
| `news.json` / `campus-news.json` / `vaccine-news.json` / `drug-news.json` | 四组自动抓取新闻 | ~128 / 5 / 5 / 10 KB |
| `sitemap.xml`、`rss.xml`、`robots.txt` | SEO 与订阅 | — |
| `og-cover.png`、`apple-touch-icon.png`、`favicon.ico`、`icon-192.png`、`icon-512.png`、`logo.svg` | 图标与分享图 | — |

### 事件字段（`incidents.json` / `campus.json` / `vaccine.json` / `drug.json`）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 事件唯一标识（用于 `/e/<id>.html` 与 `#ev-<id>`） |
| `date` | string | 事件日期（`YYYY-MM-DD`，无法精确到日时可能为 `YYYY-MM`） |
| `title` | string | 事件标题 |
| `category` | string | 分类（各栏目分类见上表） |
| `region` | string | 地区（省／市，可能含流向地） |
| `brands` | string[] | 涉及企业、品牌或机构 |
| `summary` | string | 事件经过摘要 |
| `harm` | string | 危害／伤亡／涉案规模 |
| `outcome` | string | 处理结果（处罚、判决、问责、整改进展） |
| `sources` | `{title, url}[]` | 来源链接（官方通报、判决书、媒体报道等） |
| `school_type` | string | **仅 `campus.json`**：幼儿园／小学／中学／高校／职校等 |

### 总表字段（`food404-all.json[]`）

包含上述全部事件字段，另加：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `set` | string | 栏目代码：`food` / `campus` / `vaccine` / `drug` |
| `set_label` | string | 栏目中文名：食品事件／校园食安／疫苗事件／药品事件 |
| `source_count` | int | 来源链接数量 |
| `anchor` | string | 页面锚点（`ev-<id>`） |
| `url` | string | 线上主站深链接（`https://food404.eu.cc/#ev-<id>`） |
| `page` | string | 独立事件页地址（`https://food404.eu.cc/e/<id>.html`） |

### 新闻字段（`news.json` 等）

```json
{ "updated": "2026-12-27 08:45 UTC",
  "items": [ { "date": "2026-12-27", "title": "…", "source": "新浪新闻", "link": "https://…", "tag": "抽检" } ] }
```

`tag` 为自动分类（如 蒙牛／伊利／兽药残留／中毒／病害肉／抽检／处罚／召回／曝光／其他）。

## 收录标准与口径

- **收录标准**：中国大陆发生、有官方通报或主流媒体报道的食品安全、校园食品安全、疫苗安全及药品安全事件与处罚；每条均附来源链接。
- **去重**：同一事件跨栏目出现时，总表 `food404-all.json` 只计一次，并归入主栏目；分栏目 JSON 保留原始条目。
- **自动抓取新闻**：由 Google News RSS 按关键词与排除规则筛选，仅作线索，**未逐条人工核实**，不代表本站认定。
- **法域**：以中国大陆公开信息为限（自动抓取已排除境外、港澳台及非事件类软文）。
- **时效**：正在调查中的事件以最新公开通报为准，处理结果可能随后续通报更新。

## 自动更新机制

| 工作 | 排程（服务器时区 America/New_York） | 说明 |
| --- | --- | --- |
| 新闻抓取 | `37 3,11,19 * * *` | `/opt/food404/news.py` → 四组 `*-news.json` |
| 重建站点 | `0 4,12,20 * * *` | `/opt/food404/src/build.py` → 预渲染 `index.html`、`e/*.html`、`sitemap.xml`、`rss.xml`、总表 JSON/CSV |
| GitHub 镜像同步 | 每 2 小时 | 自动同步任务从公开主站抓取最新静态档（剥除 Cloudflare beacon、改相对路径），有变更才 commit & push 到 `main` |

- 数据唯一来源是洛杉矶 VPS 上的原始站；本仓库为其**镜像快照**，请勿直接提交自动生成的数据档，变更会在下次同步时被覆盖。
- 同步脚本只提交公开静态文件（排除 `*.bak*` 备份），并把 HTML 内以 `/` 开头的资源路径改写为相对路径（子页面为 `../`），以兼容 GitHub Pages 的子路径。
- GitHub Pages 每次 push 后自动重建（通常数十秒至一两分钟）。
- 发现错漏或想补充事件，欢迎在 [Issues](https://github.com/mk5888/food404/issues) 提供来源链接。

## 免责声明

本站内容整理自官方通报、法院文书及公开媒体报道，仅作资料索引与公共讨论之用，不构成法律意见或事实认定；涉事单位与个人以有权机关最终认定为准。自动抓取的新闻不代表本站立场。如有错漏，欢迎指正。

## 授权

- 本站的数据整理、编纂与前端代码以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权释出，欢迎注明出处后引用、转载与研究使用。
- 原始通报、判决书与新闻报道的著作权归原发布机构与媒体所有，本站仅收录链接与摘要性整理。

## 404 系列

| 站点 | 主站 | GitHub Pages |
| --- | --- | --- |
| 食安404（本专案） | https://food404.eu.cc/ | https://mk5888.github.io/food404/ |
| 大撒币 | https://live404.eu.cc/ | https://mk5888.github.io/live404/ |
| 拉清单 | https://404live.eu.cc/ | https://mk5888.github.io/404live/ |
| 记忆404 | https://memorie.eu.cc/ | https://mk5888.github.io/memorie/ |

---

## English Overview

**food404 — Food Safety 404: China's food, campus, vaccine and drug safety incident archive.** A static archive of 411 deduplicated incidents (2003–2026) across four sections — food (139), campus food safety (108), vaccines (51) and drugs (113) — each with date, region, companies/brands, summary, harm, outcome and source links, plus a standalone page per event. Automated Google News feeds are kept separate and labelled as unverified. The GitHub Pages copy is auto-synced from the origin VPS every two hours. Data compilation and site code are licensed CC BY 4.0; source documents remain © their publishers.
