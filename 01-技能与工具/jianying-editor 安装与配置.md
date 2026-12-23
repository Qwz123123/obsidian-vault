---
title: jianying-editor 安装与配置
date: 2026-12-24
tags:
  - 剪映
  - 视频剪辑
  - AgentSkill
  - 环境配置
source: WorkBuddy
---

# jianying-editor 安装与配置

> 摘要：记录剪映自动化剪辑技能的镜像来源、Python 依赖、草稿目录识别结果与 12.0 版本自动导出限制，便于后续直接复用。

面向剪映专业版的 AI 自动化剪辑技能（JyWrapper），用 Python 生成可编辑草稿：素材导入、Edge TTS 配音、字幕对齐、配乐特效、录屏变焦、Web 动效合成。

## 安装信息
- **目标路径**：`C:\Users\Administrator\.workbuddy\skills\jianying-editor\`
- **实际来源**：`github.com/liuyanhua1222/jianying-editor-skill`（上游 v1.7.0 原样镜像，MIT + 底层 Apache 2.0）
- **来源变更原因**：原仓库 `luoluoluo22/jianying-editor-skill` 在 GitHub API 返回 404，经确认改用原样镜像
- **规模**：184 文件 / 8.0 MB；核心文件 `SKILL.md`、`scripts/jy_wrapper.py`、`rules/`、`docs/agent-playbook.md`
- **安全提示**：README 与 index.html 文档中出现 `irm is.gd/rpb65M | iex` 一键安装命令（短链接管道到 shell），未执行；其余脚本未发现凭证读取、危险删除或提示词注入

## 环境与依赖
- Python：`3.13.14`（`python -m pip`，pip 26.1.2）
- `requirements.txt` 11 项均已满足；本次补装 `edge-tts==7.2.3` 与 `opencv-python==4.11.0.86` 及其传递依赖
- 已装版本略高于部分锁定版本（如 numpy 2.5.5、imageio 2.39.0），为避免破坏现有环境未降级；`python -m pip check` 无冲突，全部模块导入通过

## 草稿目录识别
- **自动探测路径**：`C:\Users\Administrator\AppData\Local\JianyingPro\User Data\Projects\com.lveditor.draft`
- **验证命令**：
  ```bash
  python "C:/Users/Administrator/.workbuddy/skills/jianying-editor/scripts/draft_inspector.py" list --limit 20
  ```
- **验证结果**：识别到 1 个草稿 `Diagnostic_Test`
- **路径探测适配**：在 `SKILL.md` 与 `rules/setup.md` 的候选目录中补入 `~/.workbuddy/skills/jianying-editor`，无需设置 `JY_SKILL_ROOT` 即可导入 `JyProject`

## 能力边界（重要）
- 本机剪映专业版版本：`12.0.0.15020`
- **自动导出 MP4 仅支持 Windows + 剪映 5.9 及以下版本**（UI 自动化）；当前版本下生成草稿后需在剪映内手动导出
- 草稿生成、素材导入、配音字幕、特效与关键帧等核心编排可用
- 仅适配国内版桌面剪映专业版，不支持国际版 CapCut 与手机端
- 剪映实时 GPU 功能（智能抠图、美颜、语音识别字幕）无法通过草稿文件调用

## 使用要点
- 业务剪辑脚本必须放在项目工作区根目录（或 `scripts/`），**禁止写进技能安装目录**，以便后续升级
- 脚本开头使用 `rules/setup.md` 的 bootstrap 探测 `scripts/jy_wrapper.py`，并以 `project.save()` 结束
- 生成草稿后剪映不会实时刷新，重启剪映或进出一次旧草稿即可看到

## 关联
- [[00-总索引]] — 知识库入口与协作约定
- [[find-skills 安装记录]] — 技能发现与安装能力

#剪映 #视频剪辑 #AgentSkill #环境配置
