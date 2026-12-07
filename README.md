# JichangTop.wiki — 纯静态 HTML + 原生 CSS 极速博客（100 篇文章 + 30 篇教程）

面向域名 `https://jichangtop.wiki` 构建的纯 HTML + 原生 CSS 博客站点，围绕「**首选机场推荐**」独立建设七大必需入口，收录 **14 款指定品牌**（严格按 1–14 顺序排列并绑定专属 aff 链接）、**100 篇专题文章**与 **30 篇全平台使用教程**。全站严格使用标准相对路径，本地直接双击 `index.html`（`file://` 协议）与线上部署均能秒开加载与正常跳转。

## 一、内容统计与栏目地址对照表

| 必需栏目 / 页面 | 当前纯静态页面路径 | 对应 Typecho 分类 / 页面建议地址 | 已收录数量 | 内容定位 |
| --- | --- | --- | --- | --- |
| **首页** | `index.html` | `/` | — | 站点核心定位、6 大栏目入口、Top 6 品牌速查与精选内容 |
| **机场推荐** | `categories/recommend.html` | `/category/recommend/` | **18 篇** | 14 款品牌推荐全览 + 分场景选购推荐文章 |
| **机场排行** | `categories/ranking.html` | `/category/ranking/` | **14 篇** | 14 款完整综合排行总表 + 分预算/单价/专线排行专题 |
| **机场测评** | `categories/reviews.html` | `/category/reviews/` | **28 篇** | 14 篇单家深度测评 + 14 篇横向对决与专项维度测评 |
| **知识库** | `categories/wiki.html` | `/category/wiki/` | **20 篇** | 机场节点、协议、IPLC/IEPL 专线、倍率与网络原理百科 |
| **使用教程** | `categories/tutorials.html` | `/category/tutorials/` | **30 篇** | Windows/macOS/iOS/Android/软路由/电视端配置与排错教程 |
| **博客文章** | `categories/blog.html` | `/category/blog/` | **20 篇** | 月度追踪日志、流量测算、安全隐私与长期使用心得 |

- **内容总计**：**100 篇文章**（推荐 18 + 排行 14 + 测评 28 + 知识库 20 + 博客 20）+ **30 篇使用教程** = **130 篇独立 HTML 页面**。

## 二、辅助页面与 SEO 文件

- 独立信息页：`about.html`、`contact.html`、`privacy.html`、`404.html`
- 全文检索：`search.html`（内置全部 130 篇内容索引，本地 `file://` 可直接按关键词筛选）
- 标签归档：`tags/index.html` 与 6 个核心标签归档页
- 搜索与订阅：`robots.txt`、`sitemap.xml`（147 条 URL）、`feed.xml`（最新 30 条 RSS 2.0）
- 样式与素材：`css/style.css`（唯一原生样式表）、`images/*.svg`（8 张语义化 SVG 配图与 Favicon）

## 三、本地预览与上线部署

1. **本地预览**：直接双击根目录 `index.html` 即可通过 `file://` 协议浏览全部 130 篇文章与教程。
2. **线上部署**：将整个目录直接上传至 Nginx、Caddy、Cloudflare Pages、GitHub Pages 或对象存储 CDN，并将 404 错误页指向 `404.html`。
3. **搜索引擎提交**：上线后在 Google Search Console 与 Bing Webmaster Tools 提交 `https://jichangtop.wiki/sitemap.xml`。
