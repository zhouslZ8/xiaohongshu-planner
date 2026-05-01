# 小红书内容发布计划 | Xiaohongshu Content Planner

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="version">
  <img src="https://img.shields.io/badge/platform-OpenClaw-green" alt="platform">
  <img src="https://img.shields.io/badge/license-MIT-yellow" alt="license">
</p>

> 🇨🇳 [中文说明](#中文说明) | 🇺🇸 [English](#english)

---

## 中文说明

### 简介

小红书内容发布计划 Skill，帮助你系统化运营小红书账号。支持选题规划、文案撰写、发布排期、数据复盘。

### 功能特性

- 📋 **账号定位** — 分析账号类型、目标受众、内容方向
- 💡 **选题规划** — 生成常青/季节/热点选题库
- 📅 **发布排期** — 按周/月规划发布时间和内容搭配
- ✍️ **文案撰写** — 4种模板：测评/教程/生活/品牌
- 🏷️ **标签策略** — 热门+精准+长尾标签组合推荐
- 📊 **数据复盘** — 分析爆款特征、优化运营策略

### 安装

```bash
openclaw skills install xiaohongshu-planner
```

或手动安装：

```bash
cd ~/.openclaw/workspace/skills/
git clone https://github.com/your-username/xiaohongshu-planner.git
```

### 使用方法

1. **首次使用**：告诉我你的账号信息（昵称、领域、目标受众），我帮你生成账号定位档案
2. **制定计划**：告诉我你的更新频率（如每周3篇），我生成周/月发布计划
3. **撰写文案**：给我一个主题，我用对应模板生成完整文案
4. **数据复盘**：告诉我发布数据，我帮你分析并优化策略

### 示例对话

```
你：帮我制定一个小红书发布计划，我做美食内容，每周发3篇
我：好的！先了解一下你的账号信息...
    [生成账号定位档案]
    [生成第一周发布计划，含3篇完整文案]
```

### 目录结构

```
~/xiaohongshu-planner/
├── account-profile.md          # 账号定位档案
├── topics/                     # 选题库
├── schedule/                   # 发布排期
├── drafts/                     # 文案草稿
└── reports/                    # 数据复盘
```

### 文案模板

| 模板 | 适用场景 |
|------|----------|
| product-review.md | 产品测评、好物推荐 |
| tutorial.md | 教程干货、技能分享 |
| lifestyle.md | 生活方式、日常记录 |
| brand-story.md | 品牌故事、创业分享 |

---

## English

### Introduction

Xiaohongshu (RED) Content Planner Skill — a systematic approach to content planning for China's leading lifestyle platform. Supports topic planning, copywriting, scheduling, and performance analysis.

### Features

- 📋 **Account Positioning** — Analyze account type, target audience, content direction
- 💡 **Topic Planning** — Generate evergreen, seasonal, and trending topic libraries
- 📅 **Content Scheduling** — Weekly/monthly publishing calendars with content mix strategies
- ✍️ **Copywriting** — 4 templates: Product Review / Tutorial / Lifestyle / Brand Story
- 🏷️ **Hashtag Strategy** — Hot + niche + long-tail hashtag combinations
- 📊 **Performance Review** — Analyze viral content patterns and optimize strategy

### Installation

```bash
openclaw skills install xiaohongshu-planner
```

Or manually:

```bash
cd ~/.openclaw/workspace/skills/
git clone https://github.com/your-username/xiaohongshu-planner.git
```

### Usage

1. **First use**: Tell me your account info (name, niche, target audience), and I'll generate an account profile
2. **Plan creation**: Tell me your posting frequency (e.g., 3 posts/week), and I'll create a weekly/monthly schedule
3. **Copywriting**: Give me a topic, and I'll generate complete post copy using the appropriate template
4. **Performance review**: Share your post metrics, and I'll analyze and optimize your strategy

### Example Conversation

```
You: Help me plan Xiaohongshu content. I do food content, 3 posts per week.
Me:  Sure! Let me learn about your account first...
     [Generate account profile]
     [Create first week plan with 3 complete post drafts]
```

### File Structure

```
~/xiaohongshu-planner/
├── account-profile.md          # Account positioning profile
├── topics/                     # Topic library
├── schedule/                   # Publishing schedule
├── drafts/                     # Content drafts
└── reports/                    # Performance reports
```

### Templates

| Template | Use Case |
|----------|----------|
| product-review.md | Product reviews, recommendations |
| tutorial.md | Tutorials, how-to guides |
| lifestyle.md | Daily life, lifestyle content |
| brand-story.md | Brand stories, founder journeys |

---

## License

MIT License

## Contributing

Issues and Pull Requests are welcome!
