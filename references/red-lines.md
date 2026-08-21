# 审阅红线全目录（什么情况下不被允许收录）

所有条目都来自 hetaoBackend/MiniMax-Code-Plugins 的真实审阅反馈：五份 PR
（#8 github-explore 已合并 / #9 searxng-search / #10 proto-analyzer / #11 agnes-media /
#15 crossplug / #7 crossplug 初版被关闭）与仓库文档（CONTRIBUTING、docs/security-model.md、
docs/plugin-compatibility.md、docs/architecture.md、GOVERNANCE.md）。

一句话原则：**validator 通过只证明包形状合规，不能覆盖运行时安全行为。**
人工评审是收录与否的权威，评审关注：有用性、依赖、数据流、可疑代码、维护责任、可复现测试证据。

---

## 1. 凭据与秘密（最高优先级）

### 1.1 CLI flag / 命令把 secret 暴露进 shell history 或 transcript
- 情形：#8 里 Skill 的 references 给出 gh auth token、gh auth status --show-token；
  #11 接受 --api-key 参数。
- 为什么不被允许：凭据会进入 shell history、进程参数列表、Agent transcript，等于泄露。
- 正确做法：认证诊断只用不回显 token 的命令（如 gh auth status）；secret 只经环境变量或
  受控配置文件传入；绝不提供 --show-token/--with-token/--api-key 这类回显或传参入口。

### 1.2 让 agent/用户在对话里输入凭据
- 情形：#10 Skill 指令"登录页出现时 ask the user for credentials"。
- 为什么不被允许：诱导用户把秘密发进对话，凭据进入 transcript 与上下文。
- 正确做法：用用户已认证的浏览器会话，或让用户在浏览器里自行完成登录；
  Skill 不得请求、读取、记录或回显 credential 值。

### 1.3 静默扫描其他工具的配置目录找凭据
- 情形：#11 静默扫描 ~/.hermes/.env、AppData 等其他产品的配置，把找到的 key 发给远端。
- 为什么不被允许：越界读取其他产品目录，扩大凭据暴露面且用户不知情。
- 正确做法：只读取本插件自己声明的配置位置；凭据来源显式、可控、可披露。

### 1.4 把 secret 明文写进生成产物
- 情形：#15 provider conversion 自动读 SEARXNG_URL 并明文写进生成的 mcp.json。
- 为什么不被允许：生成的产物随包分发，secret 或内部 endpoint 直接泄露给所有安装者。
- 正确做法：生成的配置只写引用（如 ${ENV_VAR} 占位），真实 secret 运行时从环境读。

### 1.5 提交/打包时带凭据、私有端点或个人数据
- 情形：安全模型明令禁止；README 也要求披露 data use。
- 正确做法：仓库里永远不含 credential/private endpoint/personal data；测试用 mock/fixture。

### 1.6 错误信息脱敏
- 情形：#9 第二轮：形状脱敏不能覆盖实际短 token，服务端 body/error 可能回显配置 secret。
- 为什么不被允许：只按形状（如 Bearer xxx）脱敏会漏掉短 token；直接回显服务端 body 会把
  服务端回显的 secret 打回 transcript。
- 正确做法：对本次实际 secret 值做精确替换（按值替换），认证错误不直接回显 body。
- 另一个陷阱（#8）：声称 raw 写命令的 stderr 会经过 Python wrapper 脱敏——但 agent 直接执行
  命令时根本不经过 wrapper。披露必须与真实执行路径一致，不能给虚假保证。

---

## 2. 写操作 / 破坏性操作

### 2.1 Installer（明确禁止）
- 情形：#7 包含 core/install.js，run.js 暴露 install 命令，会 rmSync 用户的 ~/.dsh、
  ~/.minimax、~/.pi 目标并写 settings。PR 被关闭；#15 重提交时被要求先移除安装器。
- 为什么不被允许：CONTRIBUTING 明确禁止 installers；托管插件不得改用户宿主配置目录。
- 正确做法：托管插件只做转换/查询等自包含操作；任何"安装到宿主"诉求先提仓库契约变更
  issue，不能作为普通插件绕过门禁。

### 2.2 无门禁的写操作
- 情形：#8 references 给出 secret set/delete、repo/issue/PR/workflow 写命令、GraphQL
  mutation、gh config set、login/logout/switch/scope 提升等，但 Skill 没有 preview、
  目标确认和执行前 consent 规则。
- 为什么不被允许：写操作会改变远端状态或用户配置，无确认等于代理擅自行动。
- 正确做法：所有 create/update/delete/dispatch/POST/PUT/DELETE/PATCH、mutation、
  认证变更、配置写入统一走四步门禁：明确目标（含 host）→ 说明影响 → 最小数据 →
  执行前用户显式确认。发现类/查询类脚本默认只读。

---

## 3. 网络与远程行为

### 3.1 凭据走明文 HTTP
- 情形：#9 base_url 接受任意 http://，同时脚本可能发送 Bearer/Basic Authorization。
- 为什么不被允许：凭据明文暴露在链路上。
- 正确做法：默认强制 HTTPS；HTTP 仅允许 loopback（127.0.0.1/::1/localhost/0.0.0.0）；
  非 loopback HTTP 需显式 allow_insecure_http opt-in + 强警告，否则报错。

### 3.2 无条件跟随 redirect
- 情形：#9 第二轮：初始 loopback URL 返回跨端口 302 时，Bearer token 被原样转发到第二个
  origin，也可绕过初始 HTTPS/loopback 校验。
- 为什么不被允许：跨源/降级跳转导致凭据外泄、校验失效。
- 正确做法：禁用 redirect，或逐跳限制同 origin、禁止 HTTPS→HTTP，并补回归测试。

### 3.3 下载/连接 API 返回的任意 URL
- 情形：#11 下载逻辑无条件跟随 API 返回的任意 URL，无协议/域名/content-type/大小限制；
  vid 参数可作路径逃逸文件名写出 --out。
- 为什么不被允许：可能连到任意域名、写任意路径、拖垮内存/磁盘。
- 正确做法：allowlist/校验下载目标（协议、域名）、限制响应与下载大小、校验 content type、
  使用安全文件名（拒绝路径分隔符与 ..）。

### 3.4 不披露 downstream 目的地
- 情形：#9 "No third-party services / only configured SearXNG instance" 不完整——客户端直连
  实例没错，但 query 会被实例转发给它配置的 Google/Bing/DuckDuckGo/Brave/Baidu 等引擎。
- 为什么不被允许：数据流披露不完整，用户不知道 query/语言/分类会被哪些搜索引擎处理。
- 正确做法：区分 direct destination 与 downstream destinations，两段都披露。

---

## 4. 付费服务

- 情形：#11 对 500/503 创建请求自动重试，但付费生成无 idempotency key，可能重复计费/生成。
- 为什么不被允许：无幂等契约的 mutating POST 自动重试 = 用户被重复扣费。
- 正确做法：除非 API 有幂等键或明确幂等契约，否则不自动重试付费 POST；
  上传本地文件/触发付费生成前，让用户确认具体文件、目标、数据用途和可能费用
  （不能只在 README 泛化披露）。

---

## 5. 文件边界与数据安全

- 情形：#15 相对依赖复制只做 lexical path 检查，无 lstat/realpath 边界校验，源树内 symlink
  指向树外文件时会把树外内容复制进产物；package main 可指向 ../secret.js。
  #11 响应/本地输入/base64/下载均无大小上限，存在内存/磁盘耗尽与半写文件风险。
  #9（searxng-search 复审）同样暴露：resp.read() 无界读取，2MB/超大响应全量读入内存。
- 为什么不被允许：越界读取本地文件 = 数据泄露；无大小上限 = 拒绝服务；半写文件 = 破坏。
- 正确做法：解析入口与复制路径必须 realpath/lstat 校验并约束在输入树内；限制各环节大小
  （响应/下载/输入都要有上限，超限报错而不是全量读入）；产物先 staging 校验再原子替换；
  失败不破坏既有目录。

### 5.1 异常卫生：所有错误路径必须走脱敏管线

- 情形：#9 复审后自测发现三处裸 traceback 绕过 die()/redact_secrets 管线：
  timeout 配置写成字符串（`timeout = "30"`）→ TypeError；服务端返回 JSON 数组（非对象）
  → AttributeError；200 响应非 UTF-8 → UnicodeDecodeError。自定义 headers 值既不解析
  $ENV_VAR 也不注册脱敏（与 auth.* 不一致）。
- 为什么不被允许：裸 traceback 一方面 UX 差，另一方面绕过了统一的凭据脱敏出口；
  配置类型错误、响应形状错误、解码错误都可能暴露额外信息。
- 正确做法：配置字段做类型校验（数字字段拒绝 str/bool，报清晰错误）；解析 JSON 后校验
  根必须是对象；解码失败显式报错；自定义 header 值与 auth.* 一视同仁（resolve_env +
  按值注册脱敏）；给每个错误路径补测试，断言"干净退出 + 无敏感信息"而不是崩溃。

---

## 6. 宿主能力假设

- 情形：#10 Step 5/6 强制 spawn 多个 sub-agents；#10 假设已认证浏览器可点击交互。
- 为什么不被允许：Agent Plugins 1.0 Skill 不能假设所有宿主都有 sub-agents/浏览器能力，
  也不能把能力当必然存在的工具名。
- 正确做法：提供顺序执行 fallback；把 browser/sub-agent 列为可选 host capability；
  依赖宿主能力时显式探测并在缺失时降级。

---

## 7. 披露完整性（README / plugin.json / PR 三处一致）

- 情形：#10 "only navigates the provided URL; nothing else" 但页面可能加载 CDN、字体、
  analytics、SSO、iframe 和 API 子资源；#7/#15 "conversion fully local (reads local files
  only)" 但实际还执行 npm root -g、写/删除用户配置与安装目录；#15 README 声称不改用户目录，
  默认测试却写 ~/.minimax/plugins。
- 为什么不被允许：选择性披露让用户对插件行为产生错误预期，评审按披露不完整处理。
- 正确做法：披露覆盖所有子命令与副作用、能力与权限范围、数据流与网络目的地；
  生成物清单（如 page-analysis.json 的路径、覆盖规则、数据内容）也要披露；
  README 声明必须与真实行为一致（包括测试行为）。

---

## 8. 测试与可复现性

- 情形：#7/#15 3674 行运行时代码无可运行自动化测试，"live plugin verified" 维护者无法复现；
  #8 10 个脚本只有 py_compile 与个人使用声明；#9/#10 根测试硬编码 python（只有 python3 时
  npm run check 26/27 或 12/13）；#15 默认 root test 检测到本机 MCode 后写 ~/.minimax/plugins、
  跑真实 mcode exec 且不清理；#11 无 plugin-specific 离线安全测试。
- 为什么不被允许：不可复现 = 评审无法验证；默认测试有真实副作用 = 污染用户环境；
  解释器硬编码 = CI 在部分平台假失败。
- 正确做法：
  - 插件自带可复现测试套件，用 node --test 桥接（repo 根 test/<plugin>.test.mjs 调插件测试）。
  - 安全相关必须覆盖：credential 来源、redirect、重试、任意下载 URL、超大响应、错误脱敏、
    argv 构造、分页/限流失败、输出 schema、路径边界（symlink/traversal）。
  - 真实 E2E（跑 mcode exec、写宿主目录）显式 opt-in + 隔离 profile/dataDir；默认路径无副作用。
  - 跨平台解释器探测（Windows 用 py -3 优先，POSIX 用 python3 优先，逐个 version --version
    验证，找不到就显式报错而不是假通过）。

---

## 9. 包形状与契约违规（validator 会直接打回）

- 目录不在 plugins/<owner>/<plugin>/；名字/字段不合规；$schema 不对；
- 缺 README.md / LICENSE / license 字段；残留 TODO；含 symlink；UTF-8 BOM；
- 无任何 Skill 或 MCP；超 64 Skill / 8 MCP；MCP env 设置保留变量；
- URL 非 HTTPS 且非 loopback；manifest 带 hooks 等未知能力字段；
- 文档暗示 MCode 会加载不支持的组件（Hooks/custom Agents/Commands/LSP/Apps/OAuth/TUI）。

---

## 10. 流程红线

- 一个 PR 只承载一个插件；不要改别人的插件目录。
- 契约/validator/文档变更先开 issue 讨论，不能作为普通插件绕过门禁。
- PR 描述按 .github/PULL_REQUEST_TEMPLATE.md 填全：问题、示例 prompt、预期结果、
  依赖与平台、网络与数据行为、自动化与手动测试证据。
- 修复后触发 CI 与 CodeQL，全绿再请复审；评审会按新 head 复核。
- 收录 = "可作为社区软件使用"，不是 MiniMax 背书，也不是完整安全审计。

## 修复节奏建议（来自成功过审的 #8 经验）

1. 一次只修一类红线，逐条对照原话 + commit 定位回复评审；
2. 安全边界抽成独立文件（如 references/SECURITY-NOTES.md）作为唯一定义，多文件引用，
   避免逐字复制后失同步；
3. 每类安全行为配离线可复现测试；测试结果连同 validate 输出一起贴进 PR；
4. 披露三处（README / plugin.json description / PR 描述）同步更新，避免只说一处。
