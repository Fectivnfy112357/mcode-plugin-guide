# mcode-plugin-guide

MiniMax Code Plugins 社区插件开发规范 skill —— 指导把 Agent 插件（Agent Plugins 1.0 格式）提交进社区仓库 [hetaoBackend/MiniMax-Code-Plugins]，并避开真实 PR 评审中反复被打回的「审阅红线」。

## 这是什么

一个可直接安装到 MiniMax Code 的 Agent Skill（`SKILL.md` + `references/`）。它的核心价值不在流程说明，而在**审阅红线**——维护者在真实 PR 中反复拒绝的行为。所有「不被允许」的情形都来自五份 PR 的实证反馈（#8 github-explore 已合并、#9 searxng-search、#10 proto-analyzer、#11 agnes-media、#15 crossplug，以及因 installer 被关闭的 #7）。

覆盖内容：

- **包结构契约**：plugin.json / SKILL.md frontmatter / MCP 配置 / 数量硬限制 / TODO 替换要求
- **三层门禁**：`npm run validate`（包形状校验）→ CI（`npm run check` + CodeQL）→ 人工评审
- **审阅红线**：凭据与秘密、写操作与破坏性操作、网络与远程行为、付费服务、文件边界与数据安全、宿主能力假设、披露完整性、测试与可复现性
- **提交前自查清单** 与 **被拒后的修复路径**

## 安装

把本仓库克隆到 MiniMax Code 的 skills 目录：

```bash
git clone https://github.com/Fectivnfy112357/mcode-plugin-guide.git ~/.agents/skills/mcode-plugin-guide
```

Windows 下对应 `%USERPROFILE%\.agents\skills\mcode-plugin-guide`。

## 使用

安装后，以下场景会自动触发本 skill：

- 开发、改造、打包一个要提交到 MiniMax 社区仓库的插件；
- 自查插件为什么被拒、怎么改才能过审；
- review 别人的社区插件是否符合收录门禁；
- 讨论插件中的凭据、写操作、网络披露、付费重试、测试可复现性等审阅点。

也可以在对话中直接点名：「用 mcode-plugin-guide 帮我检查这个插件」。

## 目录结构

```
mcode-plugin-guide/
├── SKILL.md                # 主文档：核心工作流、三层门禁、红线速查
├── references/
│   ├── contract.md         # 包结构契约与 validator 精确规则
│   ├── red-lines.md        # 审阅红线完整目录 + 正确做法 + PR 实证
│   └── checklist.md        # 提交前自查清单
├── LICENSE
└── README.md
```

## 相关链接

- 社区仓库：<https://github.com/hetaoBackend/MiniMax-Code-Plugins>
- Agent Plugins 1.0 schema：<https://agent-plugins.org/schemas/1.0.0/plugin.schema.json>

## License

[MIT](./LICENSE)
