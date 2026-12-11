# Super Clone Watch Guide (jsonwei520.github.io/superclonehub)

这是 `jsonwei520.github.io/superclonehub` 静态外链网站的源代码。该站点专门作为 `https://www.superclonehub.com/` 的高质量 dofollow 外部链接（Backlink）和引荐流量站点。

## 网站信息

- **外链站域名**: `https://jsonwei520.github.io/superclonehub/`
- **主站（Money Site）**: `https://www.superclonehub.com/` (SuperCloneHub)
- **站点定位**: 针对复刻表/克隆表（特别是 Rolex 1:1 Super Clone）的独立评测与机芯科普指南。提供深度技术分析，提升主站的 SEO 权重和行业权威度（E-E-A-T）。

## 目录结构说明

| 文件/目录 | 作用 |
|---|---|
| `index.html` | 首页。包含站点介绍以及指向 `superclonehub.com` 的主页、系列页、5 大品牌页的高质量 dofollow 锚文本链接。 |
| `vsf-vs-clean-rolex-submariner.html` | 深度评测文章 1。VSF vs Clean 厂水鬼对比。包含 2 条自然锚文本外链。 |
| `clone-watch-movements-guide.html` | 技术科普文章 2。VSF 丹东 VS3135/VS3235 与 Clean 上海 VR3135/VR3235 以及 4130 机芯对比。包含 2 条自然锚文本外链。 |
| `about.html` | 关于我们页。提升站点的合规性与 Google E-E-A-T 评分。 |
| `style.css` | 全站现代简洁样式。已深度定制为 Rolex 经典深绿色主调。 |
| `sitemap.xml` | 自动生成的站点地图，已更新为 `https://jsonwei520.github.io/superclonehub/` 对应的所有页面，可直接提交给 Google Search Console。 |
| `robots.txt` | 爬虫协议规则。 |
| `.nojekyll` | 防止 GitHub 用 Jekyll 处理该站点。 |
| `.github/workflows/pages.yml` | GitHub Actions 自动化部署配置。 |

## 部署上线步骤

1. 在 GitHub 上创建一个 **Public** 公开仓库，名称必须为 **`superclonehub`**。
2. 将该目录下的所有文件推送（Push）到该仓库的 `main` 分支。
3. 仓库 **Settings → Pages → Build and deployment**：
   - Source 选 **GitHub Actions**（推荐，因为仓库中已有配置好的 `.github/workflows/pages.yml`）。
   - 或者 Source 选 **Deploy from a branch**，Branch 选 `main` + `/ (root)`，点击 Save。
4. 等待 1–2 分钟，访问 `https://jsonwei520.github.io/superclonehub/` 即可看到网站已完美上线！
5. 在 **Google Search Console** 中添加属性 `https://jsonwei520.github.io/superclonehub/`，并提交 `sitemap.xml`，对所有页面申请“请求编入索引”以加速收录。

## 维护建议

- **更新节奏**: 建议每 2-3 周新增一篇 800-1200 词的高质量英文对比或科普文章（例如 Clean Daytona 评测、如何保养复刻表机芯等）。
- **自然锚文本**: 每次新加文章，可埋入 1-2 条自然的外链，指向主站的不同内页，避免过度优化。