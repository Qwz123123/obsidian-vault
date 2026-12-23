---
title: find-skills 安装记录
date: 2026-12-24
tags:
  - AgentSkill
  - 技能发现
  - 环境配置
source: WorkBuddy
---

# find-skills 安装记录

> 摘要：记录官方原版 find-skills 的安装路径、来源核验与并存关系，作为后续发现新技能时的复用参考。

用于在开放 Agent Skills 生态中检索并发现可安装技能；触发于「帮我找/装某个技能」「有没有能做 X 的技能」。

## 安装信息
- **来源**：`vercel-labs/skills`（main 分支 `skills/find-skills/SKILL.md`，官方原版）
- **路径**：`C:\Users\Administrator\.workbuddy\skills\find-skills\SKILL.md`（143 行 / 6184 字节）
- **并存关系**：本机原有的改编版 `find-skills-wb` 保留未覆盖，二者目录不同、互不冲突
- **安全核验**：仅包含 `npx skills` 命令说明，无危险命令或提示词注入

## 配套生态
- 技能排行榜：https://skills.sh/
- 常用命令：`npx skills find [query]`、`npx skills add <owner/repo@skill>`、`npx skills check`
- 安装第三方技能前应先核验安装量、来源声誉、Stars 与 `SKILL.md` 内容，并确认来源与安装位置

## 关联
- [[00-总索引]] — 知识库入口与协作约定
- [[jianying-editor 安装与配置]] — 通过技能发现流程安装的剪映自动化技能

#AgentSkill #技能发现 #环境配置
