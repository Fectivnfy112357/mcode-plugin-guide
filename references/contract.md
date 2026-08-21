# 包结构契约与 validator 精确规则

来源：docs/plugin-compatibility.md、docs/security-model.md、scripts/validate.mjs、
scripts/lib/validation.mjs。提交前以此为准，SKILL.md 速查表与此冲突时以此为准。

## 目录与命名

- 托管插件必须位于 plugins/<github-owner>/<plugin-name>/。
- owner 目录（GitHub 用户名）正则：^[A-Za-z0-9](?:[A-Za-z0-9]|-(?=[A-Za-z0-9])){0,38}$
- 插件目录名正则：^(?!.*(?:--|\.\.))[a-z0-9](?:[a-z0-9.-]*[a-z0-9])?$ ，且 ≤64 字符
  （小写字母/数字/点/连字符开头结尾必须是字母数字；禁 -- 与 ..）。
- plugin.json 的 name 必须等于目录名。
- 一个 PR 只承载一个插件；不要改别人的插件目录。

## plugin.json

- $schema 必须等于 https://agent-plugins.org/schemas/1.0.0/plugin.schema.json
- 只允许以下顶层字段：$schema, name, version, description, author, homepage,
  repository, license, keywords, extensions（出现 hooks 等任何未知字段即失败）。
- name：字符串，≤64 字符，符合上面的插件名正则。
- author：对象，仅允许 name/email/url 三个字符串字段。
- keywords：字符串数组。extensions：对象（MiniMax Code 会忽略其内容）。
- 禁止 UTF-8 BOM。
- hosted 插件必须声明 license（非空字符串）。

## SKILL.md

- 必须从 "---\n" 开始（YAML frontmatter），并以 "\n---\n" 闭合；必须有正文指令。
- frontmatter name 必须等于所属目录名，正则 ^(?!.*--)[a-z0-9]+(?:-[a-z0-9]+)*$ ，≤64 字符。
- description 必填，≤1024 字符。
- 不允许 hooks 等未知顶层字段（validator 用白名单校验 manifest，Skill 只查 name/description，
  但契约文档明确不支持 hooks/lifecycle）。

## mcp.json

- $schema 必须等于 https://agent-plugins.org/schemas/1.0.0/mcp.schema.json
- 顶层只允许 $schema 与 mcpServers；最多 8 个 server。
- server 名符合插件名正则。
- stdio：command 必须是 bare 可执行名（不含 / 或 \）或受控相对路径（./ 开头、不含 .. 与 \）；
  args 为字符串数组；env 为字符串值对象且不得设置 PLUGIN_ROOT/PLUGIN_DATA；
  cwd 必须以 ./、PLUGIN_ROOT 前缀、PLUGIN_DATA 前缀开头；不允许其他字段。
- streamable-http / sse：url 必须 HTTPS 或 loopback HTTP（localhost / ::1 / 127.x.x.x），
  不允许用户名密码与 fragment；headers 为字符串值对象；不允许其他字段。
- 不要在 env/headers 里嵌 token；generic OAuth 不在可移植子集内。

## 托管插件额外要求

- 必须包含非空 README.md 与 LICENSE。
- 所有文本契约文件（.md、plugin.json、mcp.json）不得残留 TODO。
- 递归禁止 symlink。
- 必须至少暴露一个 Skill 或 MCP server。
- 最多 64 个 Skill 目录。

## MiniMax Code 运行时限制与不支持能力

- 运行时最多 64 个 Skill、8 个 MCP；非法条目被忽略并告警，根 manifest 非法则整个包被拒。
- MiniMax Code 保留 PLUGIN_ROOT 与 PLUGIN_DATA 两个环境变量名，插件不得自行设置。
- 以下不是当前公开的 MCode 插件能力，文档不得暗示会被加载：
  Hooks 与 lifecycle 脚本、custom Agents、Commands、LSP 配置、Apps/UI 扩展、
  generic OAuth、藏在 extensions 里的宿主专属字段。
- TUI Extensions 是独立的产品扩展体系，不属于 Agent Plugin 能力。
- 能力提案（Hooks/Agents/Commands/LSP/OAuth 等）先写 proposals/ 记录证据与设计，
  且必须识别真实用户工作流、定义宿主所有权与安全边界、说明跨客户端可移植性、
  附实现与一致性证据——提案不是受支持的能力。

## 三层证据模型（security-model.md）

1. 包校验：不执行代码的静态检查（上面全部）。
2. PR 证据：合并进 main 之前的每一次源码变更都可审阅。
3. 人工评审：有用性、依赖、数据流、可疑代码、维护责任、可复现测试证据。

安全模型明确：校验只是降低歧义，不是沙箱也不是完整审计。stdio MCP 以用户权限执行本地程序；
远程 MCP 把数据发往配置的目标；Skill 可以指示 agent 用工具、改文件。
永远不要提交凭据、私有端点或个人数据；用运行时支持的 secret 与环境变量机制。
插件可能因恶意/失维护/误导/不安全而被 quarantine 或移除。
