[English](README.md) | **简体中文**

# Follow Biotech

**只跟一线药物研发者与科学家，不跟“小鼠神药”标题党。**

这是一个遵循 [Agent Skills](https://github.com/agentskills/agentskills) 开放标准的开源前沿生物医药情报 Skill：自动追踪全球与华语领域最具专业权威与信噪比的药物化学家、医生科学家、生科顶级 VC、Nature 顶刊、专业播客、顶尖实验室 YouTube 频道及 BioTwitter 专家（共 **38 个实测连通源**），将其最新观点与临床/技术动态提炼为清晰可读的中文、英文或中英双语简报。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js >= 18](https://img.shields.io/badge/Node.js-%3E%3D18-339933.svg)](https://nodejs.org)
[![零依赖](https://img.shields.io/badge/Dependencies-0-brightgreen.svg)](scripts/package.json)
[![Agent Skills 标准](https://img.shields.io/badge/Agent_Skills-Open_Standard-blueviolet.svg)](https://github.com/agentskills/agentskills)

与 [Sheldon-Du/follow-finance](https://github.com/Sheldon-Du/follow-finance) 同系列，设计思路借鉴并致敬 [zarazhangrui/follow-builders](https://github.com/zarazhangrui/follow-builders)。

---

## 为什么做 Follow Biotech？

生物医药信息流里充斥着把早期小鼠实验吹成“攻克癌症”的公关通稿，以及缺乏湿实验室验证的 AI 制药噱头。**Follow Biotech** 将临床转化严谨度写进底层协议：

- **零外部依赖、免 API Key 开箱即用**：纯 Node.js 18+ 原生 `fetch` + 自研 RSS 2.0 / RDF 1.0（兼容 Nature 期刊）/ Atom / YouTube 解析器，无需 `npm install`，免密钥直抓全部专栏、顶刊、播客与实验室频道。
- **双模式更新**：默认拉取 GitHub Actions 每日定时更新的中心化 Feed，也支持 `--live` 参数在本地直连官方源实时抓取。
- **全球 + 华语双视野**：支持在 `all`（全部）、`global`（波士顿/FDA/Nature/TechBio）和 `cn`（华语生物医药媒体与科学家播客）之间自由切换。
- **内置科学严谨度护栏**：Prompt 明确要求区分临床前/动物/计算模拟与人体 Phase I/II/III 临床终点，严格基于真实抓取摘要与原链提炼，杜绝编造疗效数据与 p 值。
- **原生中英双语对照**：支持纯中文、纯英文或逐条中英对照，保留行业通用专业缩写（FDA、ADC、CAR-T、CRISPR、FIH、OS/PFS、BD/License-out）。

---

## 内置精选信源（共 38 个，全部经实测连通）

### 专家专栏、行业媒体与顶刊（13 个实测 RSS / RDF / Atom 源）

| 专栏 / 媒体 / 期刊 | 作者 / 机构 | 区域 | 核心关注方向 |
|---|---|---|---|
| [In the Pipeline](https://www.science.org/blogs/pipeline) | Derek Lowe（Science 资深药物化学家） | Global | 药物化学实战、临床试验真伪拆解与新药研发一线反思 |
| [Ground Truths](https://erictopol.substack.com) | Eric Topol 医学博士（Scripps Research） | Global | AI 医疗、临床循证、基因组学与早筛诊断 |
| [LifeSciVC](https://lifescivc.com) | Bruce Booth（Atlas Venture 合伙人） | Global | 生科 VC 资本周期、研发投入产出比与医保定价政策 |
| [Decoding Bio](https://decodingbio.substack.com) | Decoding Bio 团队 | Global | TechBio、AI 制药与计算生物学底层平台生态 |
| [Owl Posting](https://www.owlposting.com) | Abhishaike Mahajan | Global | 细胞/基因治疗、蛋白质设计与 AI+Bio 硬核深度技术长文 |
| [Asimov Press](https://www.asimov.press) | Asimov Press | Global | 合成生物学与前沿生物工程长篇深度特稿 |
| [BowTiedBiotech](https://bowtiedbiotech.substack.com) | BowTiedBiotech | Global | Biotech 二级市场结构、管线尽调与产业资本分析 |
| [STAT News](https://www.statnews.com) | STAT 编辑部 | Global | FDA 审评动态、临床数据读出与医药深度调查 |
| [Endpoints News](https://endpts.com) | Endpoints 编辑部 | Global | 全球新药研发、并购授权（BD）与专利诉讼日更 |
| [BioPharma Dive](https://www.biopharmadive.com) | BioPharma Dive | Global | 临床里程碑、FDA 审批与药企战略动向 |
| [Nature Biotechnology](https://www.nature.com/nbt/) | Nature Portfolio | Global | 生物技术顶刊同行评审论文与产业要闻 |
| [Nature Reviews Drug Discovery](https://www.nature.com/nrd/) | Nature Portfolio | Global | 新药发现权威综述、新靶点与新分子形态（Modality） |
| [GeneOnline 基因线上](https://geneonline.news) | GeneOnline 编辑部 | CN | 华语生物医药、新药申报审批、授权交易与生技产业日更 |

### 生物医药硬核播客（10 个实测 RSS 源：7 档全球 + 3 档中文）

| 节目名称 | 主持人 / 出品方 | 区域 | 核心特色 |
|---|---|---|---|
| **The Readout Loud** | Adam Feuerstein 等（STAT） | Global | 全球医药圈必听周播，犀利点评临床数据、FDA 与药企股价 |
| **BioCentury This Week** | BioCentury 分析师团队 | Global | 全球 Biotech 战略、加速 FIH 临床与前沿 AI+Bio 趋势 |
| **The Long Run** | Luke Timmerman | Global | 深度长访谈 Biotech CEO、顶尖科学家与创新药领军者 |
| **Biotech Hangout** | Daphne Zohar、Josh Schimmer、Brad Loncar 等 | Global | 华尔街生科投资人与 Biotech 创始人周度圆桌 |
| **Business of Biotech** | Ben Comer | Global | 聚焦创新药企临床推进、运营与商业化实战 |
| **Raising Health** | a16z Bio + Health | Global | 专访 TechBio、脑机接口与 AI 医疗原生创业者 |
| **The Peter Attia Drive** | Peter Attia 医学博士 | Global | 临床转化医学、代谢/心血管与长寿科学循证拆解 |
| **天方烨谈** | 尹烨（华大集团 CEO） | CN | 基因组学、国际顶刊生命科学突破与大健康产业解读 |
| **BTBA presents: 生技来一刻** | 波士顿生物技术协会 (BTBA) | CN | 专访波士顿生科中心一线科学家、临床研发与药企从业者 |
| **病了才知道** | 精拓生技 | CN | 肿瘤精准医疗与临床一线医师深度对谈 |

### YouTube 顶尖实验室与行业频道（5 个实测 Atom 源）

| 频道 | 主理人 / 实验室 | 内容方向 |
|---|---|---|
| [Broad Institute](https://www.youtube.com/@broadinstitute) | MIT & Harvard Broad 研究所 | 基因组学、CRISPR、生物医学机器学习与公开学术讲座 |
| [Institute for Protein Design](https://www.youtube.com/@UWproteindesign) | 华盛顿大学 David Baker 实验室 | 从头蛋白质设计（De Novo Protein Design）与计算结构生物学 |
| [BiotechTV](https://www.youtube.com/@BiotechTV) | Brad Loncar | Biotech CEO、临床负责人与生科投资人一手访谈 |
| [STAT News](https://www.youtube.com/@STATNews) | STAT 编辑部 | FDA 监管、创新药与医疗健康视频速报 |
| [Peter Attia MD](https://www.youtube.com/@PeterAttiaMD) | Peter Attia 医学博士 | 临床循证研究与长寿医学解析 |

### BioTwitter / X 精选专家名单（10 个账号）

在 GitHub Actions 或本地环境变量配置 `X_BEARER_TOKEN` 后自动启用；未配置时自动跳过，不影响上述 28 个免 Key 信源：

`dereklowe`（Derek Lowe）· `EricTopol`（Eric Topol）· `LifeSciVC`（Bruce Booth）· `ldtimmerman`（Luke Timmerman）· `adamfeuerstein`（Adam Feuerstein）· `bradloncar`（Brad Loncar）· `daphnezohar`（Daphne Zohar）· `vijaypande`（Vijay Pande）· `biogerontology`（Alex Zhavoronkov）· `PeterAttiaMD`（Peter Attia）

---

## 快速上手

### 1. 安装到你的 AI Agent

兼容 **Claude Code**、**Orca**、**OpenClaw**、**Codex**、**Cursor**、**OpenCode** 等所有支持 Agent Skills 标准的客户端：

```bash
# 通用跨 Agent 目录（Codex / Copilot CLI / OpenCode / Amp）
git clone https://github.com/Sheldon-Du/follow-biotech.git ~/.agents/skills/follow-biotech

# Claude Code
git clone https://github.com/Sheldon-Du/follow-biotech.git ~/.claude/skills/follow-biotech

# Orca Bot
git clone https://github.com/Sheldon-Du/follow-biotech.git ~/.orca/bots/<你的bot>/skills/follow-biotech
```

无需 `npm install`，本机只需 **Node.js 18+**。

### 2. 在对话中使用

输入 `/biotech`，或直接说：

> “运行 follow-biotech，给我一份今天的中英双语前沿生物医药专家简报。”

### 3. 命令行直接调试

```bash
# 优先拉取中心化 Feed（若无则自动回退到本地直连 RSS）
node scripts/prepare-digest.js

# 强制本地实时免 Key 抓取近 14 天更新
node scripts/prepare-digest.js --live --days=14

# 仅看海外前沿生物医药或仅看华语生技源
node scripts/prepare-digest.js --live --region=global
node scripts/prepare-digest.js --live --region=cn
```

---

## 个性化定制

- **追加你关注的期刊/专家源**：新建 `~/.follow-biotech/custom-sources.json`（格式同 `config/default-sources.json`），使用 `--live` 时自动合并。
- **聚焦特定细分赛道**：将 `prompts/` 下文件复制到 `~/.follow-biotech/prompts/` 修改即可（例如专门加重肿瘤 ADC、GLP-1 代谢、基因编辑或 AI 蛋白质设计权重）。
- **Fork 后开启 X (Twitter) 抓取**：在仓库 Settings -> Secrets 中配置 `X_BEARER_TOKEN`，每日定时工作流将自动更新 `feed-x.json`。
- **可选 Telegram / 邮件推送**：在 `~/.follow-biotech/config.json` 配置 `delivery.method`，并将 `TELEGRAM_BOT_TOKEN` 或 `RESEND_API_KEY` 写入 `~/.follow-biotech/.env`，配合 `node scripts/deliver.js` 自动推送。

---

## 项目结构

```text
follow-biotech/
├── SKILL.md                          # Agent Skills 入口规范与科学严谨度协议
├── config/
│   ├── default-sources.json          # 38 个实测可用的生物医药信源清单
│   └── config-schema.json            # ~/.follow-biotech/config.json 配置规范
├── prompts/                          # 可自定义的提炼与双语翻译 Prompt
├── scripts/
│   ├── rss-parser.js                 # 零依赖 RSS 2.0 / RDF 1.0 / Atom / YouTube 解析器
│   ├── generate-feed.js              # 中心化与本地 Feed 生成器（含去重）
│   ├── prepare-digest.js             # 确定性 JSON 打包器
│   └── deliver.js                    # 零依赖 Telegram / Resend 推送脚本
├── .github/workflows/
│   └── generate-feed.yml             # 每日定时更新工作流（UTC 22:15）
├── feed-blogs.json                   # 预生成的专栏/顶刊/新闻快照
├── feed-podcasts.json                # 预生成的播客快照
├── feed-youtube.json                 # 预生成的 YouTube 快照
└── feed-x.json                       # 预生成的 BioTwitter 快照（配置 X token 后填充）
```

---

## 开源协议

[MIT](LICENSE)
