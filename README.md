**English** | [简体中文](README.zh-CN.md)

# Follow Biotech

**Follow Drug Hunters & Scientists, Not Hype Influencers.**

An open-source [Agent Skill](https://github.com/agentskills/agentskills) that monitors frontier biomedicine, drug discovery, AI-for-Bio, clinical trials, and life-science investing across 38 live-verified sources (global + Chinese) - remixing expert blogs, Nature journals, podcasts, lab YouTube channels, and BioTwitter voices into sharp, hype-free digests.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js >= 18](https://img.shields.io/badge/Node.js-%3E%3D18-339933.svg)](https://nodejs.org)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-brightgreen.svg)](scripts/package.json)
[![Agent Skills Standard](https://img.shields.io/badge/Agent_Skills-Open_Standard-blueviolet.svg)](https://github.com/agentskills/agentskills)

Part of the same series as [Sheldon-Du/follow-finance](https://github.com/Sheldon-Du/follow-finance), inspired by [zarazhangrui/follow-builders](https://github.com/zarazhangrui/follow-builders).

---

## Why Follow Biotech?

Biomedical media is notoriously noisy - press releases hyping early mouse data as "cures," recycled AI-drug demos with no wet-lab validation, and opaque regulatory filings. **Follow Biotech** filters for practitioners with real translational rigor:

- **Zero npm dependencies, zero API keys required** for expert blogs, Nature journals, industry desks, podcasts, and YouTube channels (powered by Node.js 18+ built-in `fetch` and a clean RSS 2.0 / RDF 1.0 / Atom parser).
- **Dual-mode freshness:** Pulls daily pre-generated feeds from GitHub Actions, OR fetches live RSS/Atom feeds directly on your machine with `--live`.
- **Global + Chinese coverage:** Switch cleanly between `all`, `global` (Kendall Square / FDA / Nature / TechBio), and `cn` (Chinese biomedicine media & scientists).
- **Translational rigor built into prompts:** Explicitly separates preclinical / in-silico signals from human Phase I/II/III clinical endpoints and regulatory rulings, with zero fabrication.
- **Native bilingual output:** English, Simplified Chinese, or item-by-item interleaved bilingual briefings preserving standard scientific acronyms (FDA, ADC, CAR-T, CRISPR, FIH, OS/PFS).

---

## Curated Sources (38 Verified Sources)

### Expert Blogs, Newsletters & Journals (13 Live RSS/RDF/Atom Feeds)

| Publication | Author / Institution | Region | Focus |
|---|---|---|---|
| [In the Pipeline](https://www.science.org/blogs/pipeline) | Derek Lowe (Science) | Global | Medicinal chemistry, clinical trial reality checks & pharma R&D |
| [Ground Truths](https://erictopol.substack.com) | Eric Topol, MD (Scripps Research) | Global | AI in medicine, clinical evidence, genomics & diagnostics |
| [LifeSciVC](https://lifescivc.com) | Bruce Booth (Atlas Venture) | Global | Biotech venture capital, R&D productivity & drug pricing policy |
| [Decoding Bio](https://decodingbio.substack.com) | Decoding Bio Team | Global | TechBio, AI drug discovery & computational biology platforms |
| [Owl Posting](https://www.owlposting.com) | Abhishaike Mahajan | Global | Deep technical dives into cell/gene therapy, proteins & AI+Bio |
| [Asimov Press](https://www.asimov.press) | Asimov Press | Global | Long-form synthetic biology & bioengineering essays |
| [BowTiedBiotech](https://bowtiedbiotech.substack.com) | BowTiedBiotech | Global | Biotech market structure, scientific diligence & capital cycles |
| [STAT News](https://www.statnews.com) | STAT Newsroom | Global | FDA, clinical readouts & biopharma investigative reporting |
| [Endpoints News](https://endpts.com) | Endpoints Newsroom | Global | Daily biopharma R&D, licensing, M&A & patent rulings |
| [BioPharma Dive](https://www.biopharmadive.com) | BioPharma Dive | Global | Clinical milestones, FDA reviews & industry trends |
| [Nature Biotechnology](https://www.nature.com/nbt/) | Nature Portfolio | Global | Peer-reviewed frontier biotechnology research & industry news |
| [Nature Reviews Drug Discovery](https://www.nature.com/nrd/) | Nature Portfolio | Global | Authoritative drug discovery reviews, targets & modalities |
| [GeneOnline 基因线上](https://geneonline.news) | GeneOnline 编辑部 | CN | Chinese biopharma news, regulatory filings & licensing deals |

### Biotech & Biomedicine Podcasts (10 Live RSS Feeds - 7 Global + 3 Chinese)

| Show | Hosts | Region | Focus |
|---|---|---|---|
| **The Readout Loud** | Adam Feuerstein, Allison DeAngelis & Elaine Chen (STAT) | Global | Weekly biopharma clinical readouts, FDA & biotech markets |
| **BioCentury This Week** | BioCentury Analysts | Global | Global biotech strategy, FIH trials & frontier AI+Bio |
| **The Long Run** | Luke Timmerman | Global | Long-form interviews with biotech CEOs & R&D pioneers |
| **Biotech Hangout** | Daphne Zohar, Josh Schimmer, Brad Loncar & Tim Opler | Global | Weekly biotech investor & operator roundtable |
| **Business of Biotech** | Ben Comer | Global | Biotech leadership, clinical ops & scaling challenges |
| **Raising Health** | a16z Bio + Health | Global | TechBio, neurotech & AI-native healthcare founders |
| **The Peter Attia Drive** | Peter Attia, MD | Global | Clinical medicine, metabolic/cardiovascular science & longevity |
| **天方烨谈** | 尹烨（华大集团 CEO） | CN | Genomics, life-science breakthroughs & bio-industry commentary |
| **BTBA presents: 生技来一刻** | 波士顿生物技术协会 (BTBA) | CN | Interviews with Boston-hub biotech scientists & pharma researchers |
| **病了才知道** | 精拓生技 | CN | Oncology precision medicine & clinician dialogues |

### YouTube Channels (5 Live Atom Feeds)

| Channel | Host / Lab | Focus |
|---|---|---|
| [Broad Institute](https://www.youtube.com/@broadinstitute) | MIT & Harvard Broad Institute | Genomics, CRISPR, ML for biomedicine & scientific seminars |
| [Institute for Protein Design](https://www.youtube.com/@UWproteindesign) | UW / David Baker Lab | De novo protein design & computational structural biology |
| [BiotechTV](https://www.youtube.com/@BiotechTV) | Brad Loncar | Biotech CEO, VC & clinical leader video interviews |
| [STAT News](https://www.youtube.com/@STATNews) | STAT Newsroom | FDA, clinical & healthcare video briefings |
| [Peter Attia MD](https://www.youtube.com/@PeterAttiaMD) | Peter Attia, MD | Clinical evidence & translational health science |

### BioTwitter / X Experts (10 Curated Handles)

Tracked automatically when `X_BEARER_TOKEN` is configured in GitHub Actions or local environment (gracefully skipped otherwise without affecting RSS, journal, podcast, or YouTube feeds):

`dereklowe` (Derek Lowe) · `EricTopol` (Eric Topol) · `LifeSciVC` (Bruce Booth) · `ldtimmerman` (Luke Timmerman) · `adamfeuerstein` (Adam Feuerstein) · `bradloncar` (Brad Loncar) · `daphnezohar` (Daphne Zohar) · `vijaypande` (Vijay Pande) · `biogerontology` (Alex Zhavoronkov) · `PeterAttiaMD` (Peter Attia)

---

## Quick Start

### 1. Install into your AI Agent

Works with **Claude Code**, **Orca**, **OpenClaw**, **Codex**, **Cursor**, **OpenCode**, and any Agent Skills-compatible host:

```bash
# Cross-agent standard path (Codex, Copilot CLI, OpenCode, Amp)
git clone https://github.com/Sheldon-Du/follow-biotech.git ~/.agents/skills/follow-biotech

# Claude Code
git clone https://github.com/Sheldon-Du/follow-biotech.git ~/.claude/skills/follow-biotech

# Orca bot
git clone https://github.com/Sheldon-Du/follow-biotech.git ~/.orca/bots/<your-bot>/skills/follow-biotech
```

No `npm install` needed - requires **Node.js 18+** only.

### 2. Run in your agent

Invoke `/biotech` or say:

> *"Run follow-biotech and give me today's bilingual frontier biomedicine digest."*

### 3. Or test the CLI directly

```bash
# Fetch from central GitHub feeds (falls back to live RSS automatically)
node scripts/prepare-digest.js

# Force live keyless RSS/RDF/Atom fetch for the last 14 days
node scripts/prepare-digest.js --live --days=14

# Filter to global English or Chinese sources only
node scripts/prepare-digest.js --live --region=global
node scripts/prepare-digest.js --live --region=cn
```

---

## Customization

- **Add your own RSS/Journal/Podcast/YouTube/X sources:** Create `~/.follow-biotech/custom-sources.json` using the same structure as `config/default-sources.json`. It is merged automatically in `--live` mode.
- **Customize summary depth or focus:** Copy any prompt from `prompts/` into `~/.follow-biotech/prompts/` and edit it (e.g., focus specifically on oncology ADCs, GLP-1/metabolic, or AI protein design).
- **Optional X/Twitter feed in your fork:** Add `X_BEARER_TOKEN` to GitHub Actions repository secrets to populate `feed-x.json` daily.
- **Optional Telegram / Email delivery:** Configure `delivery.method` in `~/.follow-biotech/config.json` and put `TELEGRAM_BOT_TOKEN` or `RESEND_API_KEY` in `~/.follow-biotech/.env`, then pipe digest text to `node scripts/deliver.js`.

---

## Architecture

```text
follow-biotech/
├── SKILL.md                          # Agent Skills entry point & translational rigor contract
├── config/
│   ├── default-sources.json          # 38 live-verified biomedicine & biotech sources
│   └── config-schema.json            # ~/.follow-biotech/config.json schema
├── prompts/                          # Customizable remix & bilingual translation prompts
├── scripts/
│   ├── rss-parser.js                 # Zero-dependency RSS 2.0 / RDF 1.0 / Atom / YouTube parser
│   ├── generate-feed.js              # Central & local feed generator with deduplication
│   ├── prepare-digest.js             # Deterministic JSON bundler for LLM remixing
│   └── deliver.js                    # Zero-dependency Telegram & Resend delivery helper
├── .github/workflows/
│   └── generate-feed.yml             # Daily automated feed refresh (22:15 UTC)
├── feed-blogs.json                   # Pre-generated blogs/journals/news snapshot
├── feed-podcasts.json                # Pre-generated podcasts snapshot
├── feed-youtube.json                 # Pre-generated YouTube snapshot
└── feed-x.json                       # Pre-generated BioTwitter snapshot (when X token set)
```

---

## License

[MIT](LICENSE)
