# Santasfactory Public Archive - SANTASFACTORY 网页游戏抢救性归档 (Web Game Preservation Archive)

`Santasfactory-PublicArchive` 是一个**面向网页游戏《SANTASFACTORY》的抢救性归档发布面**——将线上版本按时刻打包为可独立离线运行的 release 存档，供研究与怀旧使用。

《SANTASFACTORY》由 Bitshift Entertainment 于 **2026-12-23**（Bitshift 官号 @BitshiftEnt 公告上线，Markus "Notch" Persson 随后发推引流）免费公开，官方描述为团队"游戏开发马拉松"期间的作品：一款圣诞题材的浏览器工厂建造游戏——传送带、熔炉、装配机、发电机与火车组成的生产链（可可煤 → 玩具齿轮 → 礼物），叠加精灵工人与 Krampus / Mouse King / Jack Frost 等圣诞敌人的生存防御。

> [!IMPORTANT]
> **归档机制**：本仓每个 Release 对应线上游戏的一个精确时刻（tag = UTC 抓取时间戳）。上游为持续热修的开发马拉松产物，且网页游戏存在随时下线的可能——本归档以小时级节奏探测变更，凡线上字节级变化即产生新 Release。本仓库内除本 README 外不含任何文件，全部内容以 Release 附件形式分发。

> **免责声明**：本归档是独立开发的第三方保存项目，并非 Bitshift Entertainment 官方产品，未获 Bitshift Entertainment、Markus "Notch" Persson 或 Daniel Peterson 的赞助、认可或背书。游戏全部素材的版权归其权利人所有；本仓仅作离线保存与非商用研究用途，如权利人要求，将立即下架相应内容。
> *Independently developed third-party preservation archive. Not an official Bitshift Entertainment product; not approved or endorsed by Bitshift Entertainment or the game's creators. All game assets remain the property of their respective owners. Hosted for offline preservation and non-commercial research only; takedown on request.*

---

## 📦 下载与运行

1. 到 [Releases](../../releases) 下载最新的 `santasfactory-<时间戳>.zip`（自包含，约 16 MB）
2. 解压后在游戏目录内启动任意静态 HTTP 服务：

```bash
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000/
```

> ⚠️ 游戏使用 ES module，**不能**双击 `index.html` 以 `file://` 方式打开，必须经由 HTTP 服务访问。存档保存在浏览器本地存储（localStorage/indexedDB）中，换浏览器/清缓存会丢进度。

每个 zip 内含 `manifest.json`（全部文件的 SHA-256 清单），可用以下命令校验解压完整性：

```bash
python3 -c "import json,hashlib,pathlib;[print(f['path'], hashlib.sha256(pathlib.Path(f['path']).read_bytes()).hexdigest()==f['sha256']) for f in json.load(open('manifest.json'))['files']]"
```

## 🧭 归档状态

下表由发布流水线在每次 Release 时自动生成，请勿手改（模板中仅保留锚点）：

<!-- BEGIN SNAPSHOT TABLE (auto-generated) -->
| Release (tag) | 抓取时刻 (UTC) | 距上线公告 | 内容 |
|---|---|---|---|
| `20261223T134311Z` | 2026-12-23 13:43 | +19.4 h | 基线快照：9 文件 / 15.9 MB |
<!-- END SNAPSHOT TABLE -->

上线公告：2026-12-23 02:19（北京时间 / 12-22 18:19 UTC）。首版快照严格口径为"公告后 ≤19.5h 的线上版"。

## ❓ 常见问题（FAQ）

### Q1：为什么不直接镜像整个网站？

游戏是纯前端应用（无后端 API、无外链资源），全部状态即这 9 个静态文件，因此"完整存档 = 全部文件 + 哈希清单"，zip 即无损归档。

### Q2：游戏更新后会怎样？

私有侧爬虫每小时比对入口文件哈希，检测到线上字节级变化才抓取并产生新 Release——每个 Release 的正文自动记录与上一时刻的文件级 diff（新增/变更/移除）。上游没有 changelog，diff 即事实。

### Q3：可以商用或再分发吗？

不可以。游戏素材版权归 Bitshift Entertainment / 创作者所有，本归档的存在理由是保存与研究。请链接到本仓而非转载文件。

## 📄 许可证与版权声明 (License & Copyright)

- 本 README 与归档流程说明仅供离线保存、技术研究与怀旧交流使用。
- 《SANTASFACTORY》游戏及其全部素材（代码、美术、音频）版权归 **Bitshift Entertainment 及其创作者**（Markus "Notch" Persson、TJ Turner、Daniel Peterson 等，署名以游戏内 Credits 为准）所有。
- 官方入口：<https://play.bitshiftentertainment.com/santasfactory/>
- 下架联系（takedown）：wscbak2@gmail.com
