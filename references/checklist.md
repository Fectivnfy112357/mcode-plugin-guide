# 提交前检查清单

开发/改造 MiniMax 社区插件时逐项过一遍。任何一项不过都不建议开 PR。
红线细节见 red-lines.md，契约精确规则见 contract.md。

## A. 包形状

- [ ] 目录是 plugins/<github-owner>/<plugin-name>/，一个 PR 只承载这一个插件
- [ ] plugin.json 的 $schema 是 https://agent-plugins.org/schemas/1.0.0/plugin.schema.json
- [ ] plugin.json name 与目录名一致，小写字母/数字/连字符，≤64 字符，无 -- 与 ..
- [ ] 只有白名单字段（$schema/name/version/description/author/homepage/repository/
      license/keywords/extensions），无 hooks 等未知字段
- [ ] README.md 与 LICENSE 非空；plugin.json 声明了 license
- [ ] 至少一个 Skill 或 MCP server；≤64 Skill、≤8 MCP
- [ ] 无 symlink、无 UTF-8 BOM、无残留 TODO（含所有 .md / plugin.json / mcp.json）
- [ ] SKILL.md frontmatter name == 目录名，description 有且 ≤1024 字符，正文有指令
- [ ] MCP：stdio 命令是 bare 可执行名或受控 ./ 路径；env 不含 PLUGIN_ROOT/PLUGIN_DATA；
      url 是 HTTPS 或 loopback HTTP，无凭据无 fragment
- [ ] 文档没有暗示 MCode 会加载 Hooks/custom Agents/Commands/LSP/Apps/OAuth/TUI 等
      不受支持能力

## B. 凭据与秘密（任一命中即打回）

- [ ] 没有任何 CLI flag 会把 secret 放进 shell history / 进程参数（--api-key 等）
- [ ] Skill 不要求 agent/用户在对话里输入凭据
- [ ] 不静默扫描其他工具配置目录（~/.hermes、AppData、~/.pi、~/.dsh…）
- [ ] secret 只经环境变量或本插件自己声明的受控配置传入；明文文件有权限警告
- [ ] 生成的任何产物不含真实 secret（只写环境变量引用）
- [ ] 错误信息按实际 secret 值精确脱敏；认证错误不回显服务端 body
- [ ] 仓库里没有凭据/私有端点/个人数据（含测试 fixture）

## C. 写操作

- [ ] 没有 installer，不 rmSync/写用户宿主配置目录（~/.dsh、~/.minimax、~/.pi）
- [ ] 所有写操作（create/update/delete/dispatch/POST/PUT/DELETE/PATCH/mutation/
      login/logout/switch/scope 提升/配置写入）都有四步门禁：目标（含 host）→ 影响 →
      最小数据 → 执行前用户显式确认
- [ ] 发现类/查询类脚本默认只读
- [ ] 文档对 stderr 是否脱敏的说法与真实执行路径一致（raw 命令不自动脱敏就如实说）

## D. 网络

- [ ] 默认 HTTPS；HTTP 仅 loopback 或显式 unsafe opt-in + 强警告
- [ ] 禁用 redirect 或逐跳同 origin 限制，禁止 HTTPS→HTTP 降级（附回归测试）
- [ ] 不下载/连接 API 返回的任意 URL；目标有 allowlist/校验；限制大小；校验 content type；
      文件名安全（无路径分隔符、无 ..）
- [ ] 披露 direct 目标 + downstream 目的地（如 SearXNG 转发 query 给哪些引擎、
      页面加载哪些 CDN/analytics/SSO/iframe/API 子资源）

## E. 付费与数据

- [ ] 无幂等键时不自动重试付费 POST（500/503 也一样）
- [ ] 上传本地文件/触发付费生成前，用户确认具体文件、目标、数据用途、可能费用
- [ ] 所有路径解析做 realpath/lstat 边界校验，禁止逃出输入树
- [ ] 响应/输入/base64/下载都有大小上限；产物 staging 校验后原子替换，失败不破坏既有目录
- [ ] 配置字段做类型校验（数字字段拒绝 str/bool）；解析 JSON 校验根是对象；解码失败显式报错
- [ ] 所有错误路径都走统一的脱敏出口（die/warn），无裸 traceback 绕过
- [ ] 自定义 headers/额外输入值与 auth.* 一视同仁：$ENV_VAR 解析 + 按值注册脱敏

## F. 宿主能力

- [ ] 不假设所有宿主有 sub-agents/浏览器；有顺序执行 fallback；能力按可选 host
      capability 探测
- [ ] 生成物清单（路径、覆盖规则、数据内容）已披露

## G. 测试

- [ ] 插件自带可复现测试套件，repo 根 test/<plugin>.test.mjs 用 node --test 桥接
- [ ] 覆盖安全行为：credential 来源、redirect、重试、任意下载 URL、超大响应、错误脱敏、
      argv 构造、分页/限流、输出 schema、路径边界（symlink/traversal）
- [ ] 默认测试路径无真实副作用（不写 ~/.minimax、不跑真实 mcode exec）；真实 E2E 显式
      opt-in + 隔离 profile/dataDir
- [ ] 跨平台解释器探测（py -3 / python3 / python 逐个验证，找不到显式报错）
- [ ] 本机 npm run check 全绿，并贴出完整输出（含每个 OK/FAIL）

## H. PR 描述（按 .github/PULL_REQUEST_TEMPLATE.md）

- [ ] 解决的问题
- [ ] 可复制的示例 prompt + 预期结果
- [ ] 依赖与支持平台（可执行文件、账号、付费服务）
- [ ] 网络目的地与数据处理
- [ ] 无凭据/私有端点/隐藏遥测/installer/symlink/原生二进制 声明
- [ ] 自动化 + 手动测试证据（贴 validate 输出、测试计数）

## 被拒后回复模板

@hetaoBackend 谢谢反馈，N 条都收到，在 commit <sha> 逐条修了：

1. **<红线 1>**：<怎么改的>。新增 <测试> 覆盖。
2. **<红线 2>**：<怎么改的>。披露同步到 README / plugin.json / PR。
3. …

测试结果：python run_tests.py → Ran N tests OK；node --test pass N fail 0；
validate.mjs → OK plugin <owner>/<plugin>。CI 与 CodeQL 均已触发。
