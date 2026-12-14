# 跨 Harness 调用手册（Windows）

> 目标：把一次真实的模型调用**跑起来**，并**确信它真的执行了**、拿到的结果是可信的。
> 适用范围：Windows 历史样本，未分别验证 Windows 10 和 11 的覆盖；OpenCode、Codex、Antigravity、Grok 提供示例，DeepSeek Harness 仅说明边界。
> 本手册可独立使用。**历史运行**只描述相应样本；**静态核对**和**测试夹具**不代表实跑；**推断**未经对照，缺证或当前版本未复核的行为为 **UNKNOWN**。

## 免责声明

本文含 AI 生成及辅助修订内容，依据既往运行记录、静态源码和测试样例。本轮未实跑 CLI。各 CLI 的使用受其官方条款与额度规则约束；本手册不提供绕过限制的方法，也不代表任何厂商的支持承诺。历史观察到的内部布局在升级后可能失效。

---

## 1. 三条硬规则

这三条是「进程在跑但不出结果」的主要来源，先于一切参数细节。

### 规则一：不要经 `cmd.exe` 传提示词

Windows 上的 `.cmd` shim 被 `spawn` 时会经 `cmd.exe /c` 启动，多行提示词**截到第一行**，其余静默丢弃。实测：多行提示词中，模型只看到第一行。

做法：先解析 shim，拿到真实的 `.exe`，再直接 `spawn(program, args, { shell: false })`。

### 规则二：`spawn` 的 `stdio[0]` 必须设 `"ignore"`

`opencode run` 一类命令在 stdin 未关闭时**等待 EOF**。现象：进程活着、CPU 空转、一个模型事件都没有、外层超时后才被杀。

**PID 存在不等于模型开始执行。** 本轮事件或日志增长只是活动线索。下文各工具均须区分进程状态、协议完成与任务通过：核对本轮正常退出、可信终态、有效结果及明确错误，再按目标验证答案、实际产物与副作用。状态不明先查证，不盲重试。

### 规则三：不要盲传终端遗留的 `PWD` / `OLDPWD`

从 MSYS/Git Bash 启动时，环境里可能残留 POSIX 风格的 `PWD`。部分 CLI 可能用它定位「项目目录」，而不是进程的实际工作目录（**推断**，未做隔离对照）。

稳妥做法：显式设置 `cwd`，并在子进程环境里删掉 `PWD`、`OLDPWD`。注意：在已验证成功的组合里这些是一起改的，所以它只是「成功组合的组成部分」，不是独立验证过的必要条件。

---

## 2. 入口解析：`.exe`、`.cmd`、`.ps1`

Windows 上每个 CLI 都有「一个 shim + 一个真实可执行」的问题。解析规则：

| 目标 | 处理 |
|---|---|
| `.exe` 或绝对路径 | 原样使用 |
| `.cmd` | 读 shim 文本，抓 `"%dp0%\...\.exe"`；若抓到 `"…node…" "%~dp0\…\.js"`，用相邻的 `node.exe` 或当前进程的 `process.execPath` 拼 argv |
| `.ps1` | `powershell -NoLogo -NoProfile -NonInteractive -File <script> <args>` |
| `.bat` 或无法解析的 `.cmd` | **抛错**，不要降级回 `cmd.exe` |

入口解析可用一个按 `PATHEXT` 在 `PATH` 里查找的函数实现（示意名 `findOnPath`）：不搜索当前目录；找不到返回 `null`，由调用方决定报错方式。

---

## 3. 公共代码骨架（TypeScript）

```ts
import { spawn } from "node:child_process";

const env = { ...process.env };
delete env.PWD;
delete env.OLDPWD;

const child = spawn(program, args, {
  cwd,
  env,
  stdio: ["ignore", "pipe", "pipe"],  // ← 规则二
  windowsHide: true,
});
```

逐行读 `stdout`，把每一行当作一个事件对象解析；`stderr` 保留尾部，失败时连同 `[exit=N signal=…]` 一起记录。

---

## 4. OpenCode

| 项 | 值 |
|---|---|
| shim | `%APPDATA%\npm\opencode.cmd` |
| 真实可执行 | `%APPDATA%\npm\node_modules\@opencode\cli\bin\opencode.exe` |
| 历史版本 | `v2.4.2`（2026-12 的运行记录） |
| 认证 | `opencode auth list` 辅助检查；另核目标 Provider、模型和权限是否可用 |

### 4.1 最小调用

先解析入口（见第 2 节），直接调用真实程序。可复制的 PowerShell 示例见 README 的「最小可复现场景」。下列为参数骨架，不含目录和权限预检。远端调用会联网、发送输入并可能计费；仅在已确认授权的环境使用。

Node 中的等价骨架（`findOnPath`、`commandLine` 是第 2 节解析逻辑的示意名，需按你的实现落地）：

```ts
const shim = findOnPath("opencode");   // 按 PATHEXT 查找，不搜索当前目录
const [program, args] = commandLine([
  shim, "run", "--standalone", "--format", "json",
  "-m", "<provider>/<model>#<variant>",
  "<单行提示词>",
]);
spawn(program, args, { cwd, env, stdio: ["ignore", "pipe", "pipe"], windowsHide: true });
```

### 4.2 参数

| 参数 | 语义 |
|---|---|
| `run --format json` | 逐行 JSON 事件流 |
| `-m <provider>/<model>` | 仅在支持且需要时追加 `#<variant>` |
| `--agent <name>` | 加载项目配置文件里的具名 agent（决定权限） |
| `--session <id>` | 续接已有会话 |
| `--standalone` | 使用私有服务而非共享后台服务；不提供只读、回滚或无副作用保证 |
| `--auto` | 自动批准权限 |

`--standalone` 的取舍：v2.4.2 实测，不传它时，即使外层超时、子进程被杀，后台服务仍可能继续消耗额度并改动工作目录。因此对**所有**模式都建议加上。

### 4.3 完成判据

历史样本中可见 `step_start` → `text` / `tool_use` → `step_finish`；不要额外要求单独的 `finish` 事件。

- **活动**：用 `sessionID` 及 `part.messageID` 对齐本轮步骤。拿到会话标识本身不等于获得答案。
- **协议完成**：同会话、本轮最后有效回答步骤内有完整非空正文和 `step_finish` 的 `part.reason === "stop"`，进程正常退出（退出码 0、无终止信号），且无明确失败、断流或错配。
- **反例**：工具调用前的文字不能和工具调用后的 stop 拼接；只有片段、旧轮答案或终态不明时，不交付。协议完成仍须按任务验证结果。

### 4.4 只读边界

上述示例没有只读保证。`--standalone` 选择服务模式；不传 `--auto`、写「只读」提示词或选择一个名字都不能证明权限受限。

历史适配器在调用前自行检查项目配置中的具名 Agent、首条全拒绝规则、后续仅放行读取以及根级权限是否放宽，再传 `--agent <name>`，不传 `--auto`。配置缺失或不合规时拒绝启动的是**适配器**，不是复制 argv 后自动获得的原生保证。

独立调用时由调用方确认实际加载的配置、允许读取的范围、工具权限和隔离边界。要求只读而无法验证时，停止，不执行。

### 4.5 用量口径

历史 v2.4.2 样本按单步读取 `step_finish.part.tokens`。以下是适配器的统计口径；多步累加与重放去重依据静态源码及夹具，不是实际账单或真实总量对账。

- `input = input + cache.read + cache.write`
- `output = output`
- `cached = cache.read`（单列，不要并入 input 之后再重复计）
- 每一步累加，包括 `tool-calls` 步；同一 `part.id` 重放不重复累加。

### 4.6 异常速查

| 现象 | 最可能的原因 |
|---|---|
| 进程活着、零事件 | stdin 未关闭（规则二） |
| 提示词只剩第一行 | 经 `cmd.exe`（规则一） |
| 读不到项目配置、agent 丢失 | `PWD` 被遗留（规则三，推断） |
| 退出 0 但没有 `stop` | 截断 / 后台未回 / 超出范围 |
| 用量只有最后一步 | 只覆写了最后一次 `step_finish` |
| 只读却卡住，或发生了写入 | 省略 `--auto` 不等于只读 |
| 外层停止后仍在改文件 | 没传 `--standalone` |

---

## 5. DeepSeek Harness（能力边界）

桌面版提供 `dsh` CLI 与非交互入口，但入口位置、参数与事件字段属于**未公开的内部布局**；相关使用条款未核（**UNKNOWN**）。本手册**不提供**该内部入口的调用配方。

- 需要脚本化调用时，优先使用官方文档公开的 CLI 与参数；官方是否提供非交互模式、以哪份文档为准，本轮未核。
- 不要根据桌面版内部文件路径拼调用命令：升级后路径与参数都可能变化，照抄旧配方的失败不可归因于「Harness 不支持」。
- 若你已经在用内部入口，把它当作「观察到的实现细节」，不要当作兼容性承诺；出问题时回退到官方 CLI。
- 先核对本轮可信终态和实际结果；具体字段未核实，不以退出码或单个事件代替任务验证。

`--profile` 一类路由选择只决定调用走哪个 Provider，不改变上面的边界；Provider 的可用性与计费以官方条款为准。

---

## 6. Codex

| 项 | 值 |
|---|---|
| 可执行 | `codex`（桌面 App 可能在 `%LOCALAPPDATA%\Programs\OpenAI\Codex\bin\codex.exe`） |
| 历史样本 | `codex-cli 0.17x`（版本概记，非逐版验证）；当前兼容性 **UNKNOWN** |

### 6.1 最小调用

```bat
codex exec --json --skip-git-repo-check -m <model> ^
  -c model_reasoning_effort="medium" -c approval_policy="never" ^
  "<单行提示词>"
```

历史参数组合示意（意图减少配置、会话和工具影响；不保证当前版本接受这些选项，也不保证完全隔离或无落盘）：

```bat
codex exec --ignore-user-config --ephemeral --json --skip-git-repo-check ^
  -C <cwd> -m <model> -c model_reasoning_effort="medium" ^
  -c project_doc_max_bytes=0 -c mcp_servers={} "<单行提示词>"
```

### 6.2 沙箱

- `-c windows.sandbox="mxc"`；
- `-c permissions.<name>.filesystem={"<path>"="read"|"write"|"deny"}`；
- `-c permissions.<name>.network.enabled=false`；
- 或简写 `-s <mode>`。注意 `codex exec resume` **不接受** `-s`，续接时用 `-c sandbox_mode=...`。

### 6.3 完成判据

- `thread.started` 建立会话标识；`turn.started` 才是本轮启动信号。
- 先暂存本轮 `item.completed` 中 `item.type === "agent_message"` 的正文。正常顺序可以是**先正文、后终态**，不要等到终态之后才开始取正文。
- `turn.completed` 表示本轮协议结束，可带 usage。结合正常退出及本轮有效正文再核对任务；若 `turn.failed`、未收到可信终态或正文缺失，不交付。
- 续接：`codex exec resume <thread-id> "<prompt>"`，链接形式 `codex://threads/<id>`。
- 用量：`turn.completed.usage` 的 `input_tokens` / `output_tokens` / `cached_input_tokens`。

### 6.4 Windows 权限边界

某些适配器会为特定上下文文件准备沙箱访问权限，这不是原生 CLI 的通用前置。遇到读取失败先确认文件来源、授权范围与实际沙箱，不要照例扩大访问权限。

---

## 7. Antigravity（`agy`）

| 项 | 值 |
|---|---|
| 可执行 | `agy`（常见于 `%LOCALAPPDATA%\agy\bin\agy.exe`） |
| 历史样本 | `1.5.18` – `1.5.22`（非逐版验证）；当前行为 **UNKNOWN** |

### 7.1 最小调用

```bat
agy --output-format json --settings "<json>" --model <model> ^
  --mode plan --sandbox --log-file <path> -p "<单行提示词>"
```

- `-p` 必须**紧贴**提示词。历史失败原文：`Error: --print took "--output-format" as its prompt, so the intended prompt was left as an argument and ignored.`
- `--settings` 是扁平键：`{"permissions":{"allow":["read_file(<绝对路径，正斜杠>)", "..."]}}`。`userSettings` 包装会被拒（`unknown setting`）。
- 路径里的盘符要保留：`read_file(/Data/…)` 匹配不到 `D:` 上的文件。

### 7.2 完成判据

以 JSON 输出为例，历史版本（1.5.16）曾返回以下形态（字段示意）：

```json
{"status":"SUCCESS","response":"…","conversation_id":"…","usage":{…}}
```

另有 `result` / `is_error` 形态。识别本轮结果信封后，先排除明确错误（如 `is_error: true`、`isError: true` 或明确失败终态）。仅当提供字符串 `status` 时才按大小写不敏感的 SUCCESS 判断；字段异常或信封无法识别时不交付。

测试夹具中的 `{"type":"result","subtype":"success","is_error":false,"result":"已连通"}` 省略了其他字段，没有 `status`，仍可在正常退出、正文有效且无错误时判为协议成功。另一形态从 `response` 取正文。缺少 status 本身既非成功也非失败，仍须核对业务结果。

- 续接：`--resume <id>`（早期版本用 `--conversation <id>`，未逐版本核对）。
- 只有最终信封时，可结合本轮日志判断活动；进程存活不能证明执行成功。

---

## 8. Grok

| 项 | 值 |
|---|---|
| 可执行 | `grok` |
| 历史依据 | `1.0.92`（原插件契约）与 `1.0.106`（原生 JSON 单轮运行记录） |
| 消耗 | 探测也可能消耗额度；以实际服务为准 |

### 8.1 最小调用

```bat
grok --no-auto-update --disable-web-search --no-subagents --no-memory --verbatim ^
  --permission-mode dontAsk --tools "" --deny "**" ^
  --output-format plain -p "<单行提示词>"
```

- `--output-format plain` 要放在 `-p` **之前**：1.0.92 把 `-p` 定义为「取下一个值作为 prompt」，放在 prompt 之后的选项会被当成新参数。
- `-p` 必须紧贴提示词。
- `--max-turns 30` 数的是**模型调用次数**。一次 MCP 读取要花「选工具、调用、读结果、作答」多次调用，实测 4 次就会在页面返回前被 `Max turns reached` 截断。真正的上限是外层超时。
- 续接：`--session-id <id>`。

### 8.2 MCP 工具的坑

`--tools ""` 会清空内置工具集，`--deny "**"` 再拒绝其余。这对「只读 patch 再回答」是对的，对「必须读 MCP」是错的：第一次真实运行里 `search_tool` 被放行、`use_tool` 被拒——因为 `use_tool` 本身是一个工具，而工具集被清空了；无人值守时没人能批准，这次调用就静默丢失。

**解法**：要读 MCP 的轮次去掉 `--tools ""` 与 `--deny "**"`，改为每个工具一条 `--allow "MCPTool(server__tool)"`。`--permission-mode dontAsk` 已经表示「只做预先批准的工具与只读处理」，点名两个工具就只开这两个。

### 8.3 完成判据与版本注意

- `--output-format plain` 的文本可能只是片段；给了 schema 时还需核对 JSON 信封及 `structuredOutput`。
- 在 `1.0.106` 实测：`--output-format plain` 下若发生 `max turns reached` 或工具权限被拒，CLI 仍可能 **exit 0** 并只输出中断前的片段，外层会误判为「已完成」。
- 无人值守的长文本评审建议用 `--output-format json --prompt-file <path>`（零工具只读场景再加 `--tools "" --deny "**"`），以便显式检查信封里的 `is_error`、`subtype`、`session_id` 和 `usage`。
- 信封在最后写出：进程中途死掉就没有 id。只有进程真的跑了并打印了内容，才算「已开始」。
- `isError` / `is_error` 为真，或 `subtype === "error"`，即失败。
- 用量：`usage` / `tokenUsage` 的 `input`（已含缓存）、`output`、`cached`。

---

独立调用时使用各 CLI 公开支持的接口，按实际版本确认入口、参数及判据，不依赖编排器内部实现。

---

## 10. 版本与证据状态

正常 CLI 升级导致二进制变化，**只证明二进制不同，不证明接口或业务行为失效**。版本号用于追踪、实验复现与完整性取证；**不得单独作为真实业务兼容性阻断的依据**。实际出现接口、事件、权限、计费域或可信终态问题时，再定向诊断和适配。

| Harness | 历史版本样本（非逐版覆盖） | 证据与限制 |
|---|---|---|
| OpenCode | v2.4.2 | 历史运行与源码支持调用和事件示例；多步累加与去重为夹具核对，未与真实总量对账 |
| DeepSeek Harness | 0.2.2 系列历史记录 | 仅说明能力边界；内部入口条款 **UNKNOWN**，不提供配方 |
| Codex | 0.17x | 历史运行；事件顺序另据官方示例与源码，升级后 **UNKNOWN** |
| Antigravity | 1.5.16、1.5.18–1.5.22 样本 | 历史响应和测试夹具见 §7.2；升级后 **UNKNOWN** |
| Grok | 1.0.92 / 1.0.106 | 契约与历史运行见 §8；1.0.106 的 plain 模式曾吞错 |

详细的跨平台与环境限制见 `COMPATIBILITY.md`。

---

## 11. 复用检查清单

1. 目标程序是 `.exe` 还是 `.cmd`？`.cmd` 一律先过入口解析。
2. `stdio[0]` 设了 `"ignore"` 吗？
3. 环境里是否残留了 `PWD` / `OLDPWD`？
4. 判据用的是事件流终态，还是进程存活 / PID？
5. Provider 路由核对过吗（`--profile`、`<provider>/<model>`）？
6. 只读轮次的权限是「先拒绝全部、再只放行读」吗？有没有把自动批准当成只读沙箱？
7. 用量是每一步累加、缓存与推理分开记吗？
8. 失败时保留了 stderr 尾部与 `[exit=N signal=…]` 吗？
