---
title: "AI 博客每日精选 — 2026-12-26"
date: 2026-12-26T06:18:28+08:00
tags: [文章摘要, 日报, datasette, sqlite]
categories: ["技术日报"]
series: []
featured: false
summary: '今天的技术焦点集中在本地优先与去中心化工具的加速上，浏览器内 SQLite 编辑、借助 AT Protocol 共享数据库，以及模板化自动发布，正在降低数据处理与协作的门槛。与此同时，Go、Rust 等现代语言持续向系统底层渗透，AI 编程代理也被用于补齐 WiFi 等长期受 C 语言依赖的基础设施。硬件与开源驱动的组合同样活跃，ARM 架构原生 macOS、定制 Metal 驱动和低成本多合一 '
---

今天的技术焦点集中在本地优先与去中心化工具的加速上，浏览器内 SQLite 编辑、借助 AT Protocol 共享数据库，以及模板化自动发布，正在降低数据处理与协作的门槛。与此同时，Go、Rust 等现代语言持续向系统底层渗透，AI 编程代理也被用于补齐 WiFi 等长期受 C 语言依赖的基础设施。硬件与开源驱动的组合同样活跃，ARM 架构原生 macOS、定制 Metal 驱动和低成本多合一 Zigbee 传感器，展示了开放生态向更灵活、更具可复现性的终端延伸。整体来看，AI 正从内容生成深入工程自动化，而开放协议、隐私保护与轻量化硬件正在重塑个人计算和数据分享的边界。

<!--more-->


> 来自 Karpathy 推荐的 92 个顶级技术博客，AI 精选 Top 10

## 🏆 今日必读

🥇 **配备 AMD RDNA3 GPU Metal 驱动器的 ARM 黑苹果**

[An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) — jeffgeerling.com · 1 天前 · ⚙️ 工程

> System76 Thelio Astra 通过原生启动 macOS 27 的方式实现了 ARM 架构下的“黑苹果”，并运行 Ampere Altra Max 128 核处理器。该工作站提供 UEFI、8 个 DDR4 内存插槽、NVMe 扩展、双 25 Gbps SFP28 以太网和 128 条 PCIe 通道，配置接近作者理想中的 Mac Pro。作者还展示了搭载定制 Metal 驱动的 Raspberry Pi 5，可支持多款独立 AMD GPU。方案将原生 ARM macOS、灵活的工作站硬件与开源图形驱动结合起来，但技术可复现性仍取决于相关驱动项目。

💡 **为什么值得读**: 这项实践展示了在非苹果 ARM 硬件上原生运行 macOS 27 及扩展 RDNA3 GPU 支持的完整可能性，对黑苹果和 Linux 图形驱动开发者尤其有参考价值。

🏷️ Arm, macOS, Metal, AMD RDNA3

🥈 **我如何构建并发布 Datasette 插件（Datasette 圣诞 Advent 第 25 天）**

[How I build and release Datasette plugins (Datasette Advent Day 25)](https://simonwillison.net/2026/Dec/25/building-datasette-plugins/) — simonwillison.net · 10 小时前 · 🛠 工具 / 开源

> 完整演示了一个 Datasette 插件从创建到发布的标准化流程，核心工具包括 datasette-plugin Cookiecutter 模板、GitHub Actions 和 Claude Code。示例插件 datasette-sparklines 可以把包含数字的 JSON 数组转换为页面内嵌的小型图表。项目已发布到 PyPI，读者也可以直接在 Datasette Lite 中试用。整体方案把模板脚手架、自动构建发布与 AI 辅助编码组合成可重复使用的插件开发流水线。

💡 **为什么值得读**: 它提供了一条清晰、可直接复用的 Datasette 插件开发路径，适合希望利用 Cookiecutter、GitHub Actions 和 AI 编程助手提高交付效率的开发者。

🏷️ Datasette, Python, plugins, packaging

🥉 **我氛围编程的 Go WiFi 认证程序终于让我连上网了**

[My vibe-coded Go WiFi supplicant gets me online!](https://michael.stapelberg.ch/posts/2026-12-25-gokrazy-wifi-vibe-supplicant/) — michael.stapelberg.ch · 13 小时前 · ⚙️ 工程

> gokrazy 是一个以 Go 编写、面向树莓派和其他计算机的 Linux appliance 平台，但长期受限于 Linux WiFi 栈依赖 C 语言组件。社区后来通过特定方式补上了加密 WiFi 支持，而作者尝试用编码代理实现更持久、可维护的 Go WiFi supplicant。新方案旨在减少对 C 软件的依赖，并逐步提升对更多 WiFi 标准和设备的支持。它将“氛围编程”用于解决 gokrazy 的关键基础设施缺口，也为其他纯 Go Linux 项目提供了可借鉴的思路。

💡 **为什么值得读**: 这个案例展示了如何借助编码代理补齐纯 Go 操作系统生态中的关键缺口，对关注树莓派 appliance、WiFi 标准和 AI 辅助系统开发的读者很有启发。

🏷️ Go, AI-assisted coding, Linux, networking

---

## 📊 数据概览

| 扫描源 | 抓取文章 | 时间范围 | 精选 |
|:---:|:---:|:---:|:---:|
| 87/92 | 2679 篇 → 17 篇 | 48h | **10 篇** |

### 分类分布

```mermaid
pie showData
    title "文章分类分布"
    "⚙️ 工程" : 4
    "🛠 工具 / 开源" : 3
    "📝 其他" : 2
    "🤖 AI / ML" : 1
```

### 高频关键词

```mermaid
xychart-beta horizontal
    title "高频关键词"
    x-axis ["datasette", "sqlite", "arm", "macos", "metal", "amd rdna3", "python", "plugins", "packaging", "go", "ai-assisted coding", "linux"]
    y-axis "出现次数" 0 --> 5
    bar [3, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
```

<details>
<summary>📈 纯文本关键词图（终端友好）</summary>

```
datasette │ ████████████████████ 3
sqlite    │ █████████████░░░░░░░ 2
arm       │ ███████░░░░░░░░░░░░░ 1
macos     │ ███████░░░░░░░░░░░░░ 1
metal     │ ███████░░░░░░░░░░░░░ 1
amd rdna3 │ ███████░░░░░░░░░░░░░ 1
python    │ ███████░░░░░░░░░░░░░ 1
plugins   │ ███████░░░░░░░░░░░░░ 1
packaging │ ███████░░░░░░░░░░░░░ 1
go        │ ███████░░░░░░░░░░░░░ 1
```

</details>

### 🏷️ 话题标签

**datasette**(3) · **sqlite**(2) · **arm**(1) · macos(1) · metal(1) · amd rdna3(1) · python(1) · plugins(1) · packaging(1) · go(1) · ai-assisted coding(1) · linux(1) · networking(1) · database sharing(1) · publishing(1) · datasette edit(1) · data editing(1) · zigbee(1) · mmwave(1) · presence sensor(1)

---

## ⚙️ 工程

### 1. 配备 AMD RDNA3 GPU Metal 驱动器的 ARM 黑苹果

[An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) — **jeffgeerling.com** · 1 天前 · ⭐ 25/30

> System76 Thelio Astra 通过原生启动 macOS 27 的方式实现了 ARM 架构下的“黑苹果”，并运行 Ampere Altra Max 128 核处理器。该工作站提供 UEFI、8 个 DDR4 内存插槽、NVMe 扩展、双 25 Gbps SFP28 以太网和 128 条 PCIe 通道，配置接近作者理想中的 Mac Pro。作者还展示了搭载定制 Metal 驱动的 Raspberry Pi 5，可支持多款独立 AMD GPU。方案将原生 ARM macOS、灵活的工作站硬件与开源图形驱动结合起来，但技术可复现性仍取决于相关驱动项目。

🏷️ Arm, macOS, Metal, AMD RDNA3

---

### 2. 我氛围编程的 Go WiFi 认证程序终于让我连上网了

[My vibe-coded Go WiFi supplicant gets me online!](https://michael.stapelberg.ch/posts/2026-12-25-gokrazy-wifi-vibe-supplicant/) — **michael.stapelberg.ch** · 13 小时前 · ⭐ 22/30

> gokrazy 是一个以 Go 编写、面向树莓派和其他计算机的 Linux appliance 平台，但长期受限于 Linux WiFi 栈依赖 C 语言组件。社区后来通过特定方式补上了加密 WiFi 支持，而作者尝试用编码代理实现更持久、可维护的 Go WiFi supplicant。新方案旨在减少对 C 软件的依赖，并逐步提升对更多 WiFi 标准和设备的支持。它将“氛围编程”用于解决 gokrazy 的关键基础设施缺口，也为其他纯 Go Linux 项目提供了可借鉴的思路。

🏷️ Go, AI-assisted coding, Linux, networking

---

### 3. 感知运动：四合一 Zigbee 传感器（_TZE284_gnpflcoq TS0601）★★⯪☆☆

[Feeling the motion - a 4-in-1 Zigbee sensor (_TZE284_gnpflcoq TS0601) ★★⯪☆☆](https://shkspr.mobi/blog/2026/12/feeling-the-motion-a-4-in-1-zigbee-sensor-_tze284_gnpflcoq-ts0601/) — **shkspr.mobi** · 1 天前 · ⭐ 20/30

> 这是一款售价 £6.35 的 Zigbee TS0601 传感器，作者通过约 £3.50 的套装价格购得。它将 mmWave 人体存在检测、环境照度、温度和湿度传感器集成在仅需两节 AAA 电池的紧凑机身中，并附带双面背胶。该设备无法在 Home Assistant 的 ZHA 中开箱即用，需要额外的兼容配置。文章因此详细拆解了这种低成本多合一传感器的功能、功耗形态以及接入 ZHA 时面临的问题。

🏷️ Zigbee, mmWave, presence sensor, Home Assistant

---

### 4. 第一台 Web 服务器

[The first web server](https://dfarq.homeip.net/the-first-web-server/?utm_source=rss&#038;utm_medium=rss&#038;utm_campaign=the-first-web-server) — **dfarq.homeip.net** · 1 天前 · ⭐ 15/30

> 1990 年底成为万维网发展史上的关键节点，当时 Tim Berners-Lee 正在瑞士推进后来演变为 World Wide Web 的项目。早期 Web 的核心实验依赖一台服务器来处理请求，并通过 URL、HTTP 和超文本链接组织可访问的信息。这台服务器不仅是网站托管工具，也是 Web 从文档与信息检索走向全球网络平台的重要基础。回看这一起点，有助于理解开放协议和去中心化信息共享为何最终塑造了今天的互联网。

🏷️ World Wide Web, web server, Tim Berners-Lee, computing history

---

## 🛠 工具 / 开源

### 5. 我如何构建并发布 Datasette 插件（Datasette 圣诞 Advent 第 25 天）

[How I build and release Datasette plugins (Datasette Advent Day 25)](https://simonwillison.net/2026/Dec/25/building-datasette-plugins/) — **simonwillison.net** · 10 小时前 · ⭐ 22/30

> 完整演示了一个 Datasette 插件从创建到发布的标准化流程，核心工具包括 datasette-plugin Cookiecutter 模板、GitHub Actions 和 Claude Code。示例插件 datasette-sparklines 可以把包含数字的 JSON 数组转换为页面内嵌的小型图表。项目已发布到 PyPI，读者也可以直接在 Datasette Lite 中试用。整体方案把模板脚手架、自动构建发布与 AI 辅助编码组合成可重复使用的插件开发流水线。

🏷️ Datasette, Python, plugins, packaging

---

### 6. 通过 dbshare.town 与他人共享 SQLite 数据库（Datasette Advent 第 24 天）

[Sharing SQLite databases with others on dbshare.town (Datasette Advent Day 24)](https://simonwillison.net/2026/Dec/24/dbshare-town/) — **simonwillison.net** · 23 小时前 · ⭐ 20/30

> dbshare.town 是 Alex Garcia 构建的服务，允许用户发布 SQLite 数据库，并通过支撑 Bluesky 的 AT Protocol 共享文件。服务还集成了 Datasette Lite，用户可以直接浏览相关数据库内容。采用 AT Protocol 后，Alex 无需亲自托管被分享的文件，从而降低了服务方的存储与分发负担。该方案把 SQLite 的轻量数据发布能力与去中心化协议结合起来，适合低成本共享结构化数据。

🏷️ SQLite, Datasette, database sharing, publishing

---

### 7. Datasette Edit（Datasette Advent 第 23 天）

[Datasette Edit (Datasette Advent Day 23)](https://simonwillison.net/2026/Dec/23/datasette-edit/) — **simonwillison.net** · 1 天前 · ⭐ 20/30

> Datasette Edit 是 edit.datasette.io 提供的新工具，专门用于创建、修改和清理 SQLite 数据库文件。它从基于 WebAssembly 和 Pyodide 的 Datasette Lite 演化而来，但重点转向支持私密文件操作，所有编辑工具都直接在浏览器中运行。工具还可选择接入 Datasette Agent 后端，利用用户现有的 OpenRouter 账户执行 AI 驱动的数据探索与清洗。相比传统上传或服务端处理，这种浏览器内工作流能更好地保护私密数据，同时保留智能辅助能力。

🏷️ Datasette Edit, SQLite, data editing, Datasette

---

## 📝 其他

### 8. 2026 年 12 月笔记

[Dec '26 Notes](https://susam.net/26l.html) — **susam.net** · -2982 分钟前 · ⭐ 14/30

> 作者在停更六个月后恢复发布月度笔记，此前主要精力被学术研究和学业工作占据。他同时花了很多时间改进用于渲染个人网站的 Common Lisp 程序，而这项工作最终在本月完成。技术笔记部分仍围绕 LaTeX 展开，并使用 report 文档类与 a5paper 选项排版，以兼顾笔记本和手机阅读体验。此次更新既记录了作者的工作近况，也分享了其在学术写作和自建网站工具上的改进成果。

🏷️ monthly notes, personal update, blogging

---

### 9.  Clint Eastwood 去世，享年 96 岁

[Clint Eastwood Dies at 96](https://www.wsj.com/arts-culture/film/clint-eastwood-hollywood-giant-quiet-tough-guy-dies-at-96-ec51d62c?st=j6c3FT) — **daringfireball.net** · 1 天前 · ⭐ 13/30

> 文章回顾了 Clint Eastwood 从《荒野镖客》中“无名氏”的披风形象，到《 Dirty Harry》系列中持 Magnum 手枪的警探形象所留下的文化影响。诸如“Go ahead, make my day”以及“The Good, the Bad and the Ugly”等作品与台词已进入大众文化语言。他退休后仍持续创作，60 岁以后获得全部 11 次奥斯卡提名，并在七、八十岁期间保持接近每年一部电影的产量。Eastwood 将电影生涯延续到九十余岁，其对电影工业和现代类型片的长期贡献成为悼念重点。

🏷️ Clint Eastwood, film, obituary

---

## 🤖 AI / ML

### 10. 鹈鹕铜管乐队圣诞颂歌

[Pelican brass band Christmas carols](https://simonwillison.net/2026/Dec/25/pelican-brass-band/) — **simonwillison.net** · 6 小时前 · ⭐ 17/30

> Simon Willison 使用 Claude Opus 5.6 创建了一个由 AI 生成的互动动画场景，描绘九只鹈鹕组成的铜管乐队演奏经典圣诞颂歌。场景设置在黄昏时分的雪中码头，八只鹈鹕演奏小号、圆号、长号、次中音号和鼓，另一只戴着礼帽站在礼物顶部指挥。海豹在水中观看演出，周围还有圣诞树、彩灯、雪人、鱼桶、自行车和“不要打开”的提示牌。侧边栏列出九首颂歌，用户可通过播放按钮切换并欣赏整个 3D 动画音乐会。

🏷️ Claude, generative AI, animation

---

*生成于 2026-12-26 22:18 | 扫描 87 源 → 获取 2679 篇 → 精选 10 篇*
*基于 [Hacker News Popularity Contest 2025](https://refactoringenglish.com/tools/hn-popularity/) RSS 源列表，由 [Andrej Karpathy](https://x.com/karpathy) 推荐*
*由「懂点儿AI」制作，欢迎关注同名微信公众号获取更多 AI 实用技巧 💡*
