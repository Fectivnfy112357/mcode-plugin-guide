---
name: mcode-plugin-guide
description: "指导开发与提交 MiniMax Code Plugins 社区插件（Agent Plugins 1.0 格式）的开发规范。覆盖包结构契约、npm run check 门禁、审阅红线（什么情况下不被收录）、凭据/写操作/网络/付费/披露/测试要求。当用户提到 MiniMax 社区插件、mcode 插件、向 hetaoBackend/MiniMax-Code-Plugins 提交 PR、插件开发规范、插件被拒原因、review 插件安全边界时使用本 skill，即使他们没有明确说规范或审阅。"
license: MIT
version: 1.0.0
metadata:
  tags: [minimax, mcode, plugin, agent-plugins, community, contribution, security]
  related_skills: [github-explore, skill-creator, dsh-dual-plugin-guide]
---

# MiniMax Code Plugins 开发规范

指导把 Agent 插件提交进社区仓库 [hetaoBackend/MiniMax-Code-Plugins]：一个文件夹、一个 PR、
一次收录。本 skill 的核心价值在于审阅红线——维护者（hetaoBackend）在真实 PR 中反复
拒绝的、以及仓库文档明确禁止的行为。任何"不被允许"的情形都来自五份 PR 的实证反馈
（#8 github-explore 已合并、#9 searxng-search、#10 proto-analyzer、#11 agnes-media、
#15 crossplug，以及因 installer 被关闭的 #7）。

## 何时使用

- 用户要开发、改造、打包一个要提交到 MiniMax 社区仓库的插件；
- 用户要自查自己的插件为什么被拒、怎么改才能过审；
- 用户要 review 别人的 MiniMax 社区插件是否符合收录门禁；
- 用户提到插件里的凭据、写操作、网络披露、付费重试、测试可复现性等审阅点。

## 核心工作流

fork  →  npm run create -- <github-owner>/<plugin-name>  →  替换 TODO  →  npm run check  →  开 PR  →  人工评审

- 一个 PR 只承载一个插件，目录必须是 plugins/<github-owner>/<plugin-name>。
- 不要在同一 PR 里改别人的插件；不要动仓库契约（先开 issue 讨论再提契约变更 PR）。
- PR 描述必须包含：解决的问题、可复制的示例 prompt、预期结果、依赖与支持平台、
  网络与数据行为、自动化与手动测试证据。见 .github/PULL_REQUEST_TEMPLATE.md。

## 门禁分三层

1. 包校验 npm run validate：只检查包形状（manifest/Skill/MCP/文档/TODO/symlink），
   不执行插件代码——validator 通过 ≠ 安全，它证明不了任何运行时行为。
2. CI：npm run check（validate + node --test）+ CodeQL（javascript-typescript）。
3. 人工评审：维护者评估 usefulness、依赖、数据流、可疑代码、维护责任、可复现测试证据。
   评审结论是收录与否的唯一权威。

## 包结构契约（速查）

plugin-root/
├── plugin.json            # 必填，Agent Plugins 1.0 schema
├── README.md              # 必填，含真实示例 prompt 与预期结果
├── LICENSE                # 必填，plugin.json 里 license 字段同时声明
├── mcp.json               # 可选
└── skills/<skill-name>/SKILL.md   # 可选

- plugin.json 必须 $schema = https://agent-plugins.org/schemas/1.0.0/plugin.schema.json；
  必填字段 $schema + name（小写字母/数字/连字符，≤64 字符，禁 .. 与 --）。
- SKILL.md frontmatter：name 必须等于目录名且符合命名规则，description 必填 ≤1024 字符，
  正文必须有指令内容；不允许 hooks 等未知字段。
- MCP：stdio（bare 可执行名或受控 ./ 相对路径）/ streamable-http / sse（legacy）；
  URL 必须 HTTPS 或 loopback HTTP（禁凭据、禁 fragment）；env 不得设置 PLUGIN_ROOT/PLUGIN_DATA。
- 硬限制：≤64 个 Skill、≤8 个 MCP、hosted 插件禁 symlink、提交前替换全部 TODO。
- 不被支持的公开能力（文档不得暗示 MCode 会加载）：Hooks/lifecycle 脚本、custom Agents、
  Commands、LSP、Apps/UI 扩展、generic OAuth、extensions 里藏的宿主专属字段、
  TUI Extensions（独立体系）。

细节与 validator 精确规则见 references/contract.md。

## 审阅红线（核心）

以下任何一条都足以让 PR 被打回。完整目录、正确做法与 PR 实证见
references/red-lines.md；动手前必读。

### 凭据与秘密
- 禁止：CLI flag 传 key（--api-key 会进 shell history/进程参数；gh auth token/--show-token
  会把凭据打回 transcript）。
- 禁止：让 agent/用户在对话里输入凭据；静默扫描其他工具配置目录找凭据
  （~/.hermes、AppData、~/.pi、~/.dsh…）；把 secret 明文写进生成产物
  （如从环境变量读 SEARXNG_URL 直接写进生成的 mcp.json）；提交凭据/私有端点/个人数据。
- 正确：认证诊断只用不回显的命令（gh auth status）；secret 优先环境变量，明文文件需权限警告；
  错误信息只脱敏实际 secret 值（按值精确替换，不能只按形状），认证错误不回显服务端 body。

### 写操作 / 破坏性操作
- 禁止：installer（曾因 rmSync 用户 ~/.dsh、~/.minimax、~/.pi 并写 settings 被关 PR）。
- 禁止：任何 create/update/delete/dispatch、POST/PUT/DELETE/PATCH、GraphQL mutation、
  login/logout/switch/scope 提升、配置写入——没有「目标（含 host）/影响/最小数据/执行前用户显式确认」
  四步门禁。
- 正确：发现类脚本默认只读；raw 命令的 stderr 不自动脱敏，文档必须如实说明。

### 网络与远程行为
- 禁止：凭据走明文 HTTP（除非 loopback）；无条件跟随 redirect（曾复现跨源 302 把 Bearer
  原样转发到第二个 origin，还能绕过 HTTPS/loopback 校验）；下载 API 返回的任意 URL
  而不做协议/域名/content-type/大小校验；不披露 downstream 目的地。
- 正确：HTTPS 默认，HTTP 仅限 loopback 或显式 unsafe opt-in + 强警告；下载限制大小、校验
  content type、用安全文件名；披露两层网络（direct 目标 + 下游引擎/子资源）。

### 付费服务
- 禁止：无幂等键时对 500/503 自动重试付费生成 POST（重复计费）；上传本地文件/触发付费生成前
  没有针对具体文件、目标、数据用途与可能费用的确认。

### 文件边界与数据安全
- 禁止：path traversal（package main 指向树外、源树 symlink 指向树外、vid 等参数当文件名
  逃逸 --out）；响应/输入/base64/下载无大小上限（内存/磁盘耗尽、半写文件）。
- 正确：用 realpath/lstat 做边界校验，产物 staging 校验后再原子替换。

### 宿主能力假设
- 禁止：假设所有宿主都有 sub-agents / 浏览器等能力（Agent Plugins 1.0 不保证）；
- 正确：提供顺序执行 fallback，把浏览器/sub-agent 当作可选 host capability 而非必然工具。

### 披露完整性
- 禁止：只披露主路径不披露副作用（"only navigates the provided URL" 但页面会加载 CDN/fonts/
  analytics/SSO/iframe/API 子资源；"conversion fully local" 但实际还执行 npm root -g、
  写/删用户配置；"no user directory modification" 但默认测试写 ~/.minimax/plugins）。
- 正确：README/PR/plugin.json 三处披露要覆盖所有子命令与副作用、能力与权限范围、
  数据流与网络目的地，且与真实行为一致。

### 测试与可复现性
- 禁止：大体积运行时代码（如 3674 行）无可复现自动化测试；"live plugin verified" 维护者无法复现。
- 禁止：默认测试路径写真实用户目录/跑真实命令（mcode exec、写 ~/.minimax）且不清理；
- 正确：真实 E2E 必须显式 opt-in + 隔离 profile/dataDir。
- 禁止：硬编码 python（只有 python3 时 CI 26/27）；正确：跨平台解释器探测。
- 正确：离线 mock/本地 fixture 测试覆盖 credential 来源、redirect、重试、任意下载 URL、
  超大响应、错误脱敏、argv 构造、分页/限流、输出 schema；用 node --test 桥接插件测试套件。

## 提交前自查

1. 通读 references/red-lines.md，逐条对照自己的插件；
2. 跑 npm run check 并贴出输出（含全部 OK/FAIL，不要只说"通过了"）；
3. 按 references/checklist.md 逐项打勾，补 PR 描述与证据；
4. 自查披露三处一致：README / plugin.json description / PR 描述。

## 被拒后的修复路径

- 先对照红线定位被拒类别（凭据/写操作/网络/披露/测试…），一次只修一类；
- 回复评审时逐条引用原话 + commit 定位（如 268e020），说明怎么改的、怎么测的；
- 触发 CI 与 CodeQL 并确认全绿后再请复审；修复到位维护者会按新 head 复核。

[hetaoBackend/MiniMax-Code-Plugins]: https://github.com/hetaoBackend/MiniMax-Code-Plugins
