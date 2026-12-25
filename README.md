# 技术文档协作 Skill

一个遵循 [Agent Skills 规范](https://agentskills.io/specification) 的 Skill，指导 Agent 与用户共同撰写、评审和迭代技术方案、实验论证、过程复盘等技术文档。重点是先把问题与证据弄清楚，再写出适合汇报和分享的文档。

## 解决什么问题

- 避免需求、调研或实验依据尚不清楚时直接起草方案，导致后续章节前后矛盾。
- 避免文档只有大段文字、缺少清晰的结论和易读的图表。
- 避免反复修改后正文、数据、图示和结论出现不同口径。

## 主要能力

- **先准备再写作**：判断文档类型，集中收集并确认对应的上下文；必要时先补需求、调研或实验。
- **结论先行**：面向汇报的文档开头用不超过三条定性观点概括结论，正文展示论证过程和证据。
- **图文协同**：按文档平台选择 SVG、交互式 HTML/ECharts 或静态图片；每轮绘图都检查实际渲染效果。
- **全篇复核**：每轮修改后检查标题、章节编号、正文、数据、引用和图表是否一致；原始记录可收在文末附录。

## 安装

以 Claude Code 的**用户级**安装为例，将整个仓库克隆到 skills 目录：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/parksben/technical-doc-collaboration-skill.git ~/.claude/skills/technical-doc-collaboration-skill
```

如需只在某个项目使用，在该项目根目录运行：

```bash
mkdir -p .claude/skills
git clone https://github.com/parksben/technical-doc-collaboration-skill.git .claude/skills/technical-doc-collaboration-skill
```

其他支持 Agent Skills 的工具，请将**整个仓库目录**放到其识别的 skills 位置；需要同时保留 `SKILL.md`、`references/` 和 `assets/`。更新已安装版本可在该目录执行 `git pull`。

## 使用

在支持 Skill 的 Agent 中直接提出任务，例如：“帮我写一份技术选型论证，先确认需要哪些背景和实验数据”或“按汇报口径检查这份技术方案的结论与图表是否一致”。Agent 会依据 `SKILL.md` 的流程，按需读取 `references/` 中的细则；技术方案也可参考 `assets/technical-proposal-template.md`。具体的手动触发方式取决于所用工具。

## 卸载

删除安装时克隆的 Skill 目录即可。例如按上方用户级方式安装时：

```bash
rm -rf ~/.claude/skills/technical-doc-collaboration-skill
```

如果安装在项目级或其他工具的 skills 目录，只删除对应的 `technical-doc-collaboration-skill` 目录。
