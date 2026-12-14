# 本地多 Agent 协作：跨 Harness 的调用、判断与排障

> Release 0 · v0.1.0（2026-12-12 整理，2026-12-14 首发）。
> 本文含 AI 生成及辅助修订内容。运行结论来自历史样本；可追溯的版本或日期见 `COMPATIBILITY.md`。本轮只做静态核对和离线反例检查，未调用模型验证；未记录项为 **UNKNOWN**。

---

## 先回答一道判断题

你把同一个任务交给某个 CLI Agent，两次退出码都是 0。哪一次能交付？哪一次能直接重跑？

| 你看到的信号 | 能下的结论 | 接手的人先查什么 |
|---|---|---|
| 事件流停在「开始了一个步骤」之后：没有本轮终态，也没有结果 | 不能交付。只能确认「有活动」，无法确认工具是否已经改过外部状态 | 本轮进程、工作区差异、目标端记录；不要用上一个会话的答案补齐，也不要直接重放 |
| 返回一条明确错误（例如额度或权限错误），但退出码是 0 | 不能交付。退出码推不翻这条错误 | 先处理额度或权限；再根据已有副作用和授权决定是否重试 |

两次都不能凭退出码交付，也不能直接重跑——但排查顺序不同。可以直接带走的交接话术：

> 目标是……；本轮看到了……；已核对的产物或副作用是……；还缺……，因此先不要重试。

这两个例子来自公开提交中的两个适配器测试，**不是本轮实测**：OpenCode 侧在 `step_start → tool_use` 后断流，Grok 侧返回 `isError: true` 的额度错误。来源见 `NOTICE.md`；本目录不复制源码。

---

## 适合谁

**适合现在读**：你在 Windows 上用两个以上 CLI Agent（Claude Code、Codex、DeepSeek Harness、Antigravity、Grok、OpenCode……），并且经常需要「把活派出去、盯着它真的执行完、再拿回结果对账」。

**也可以先只拿一份手册**：即使不打算装任何东西，`HARNESS-GUIDE.md` 第 1 节的三条硬规则对任何自己写 CLI 调用脚本的人都有用。

**现在还不适合**：只用一个 Agent；需要图形化安装器、统一控制台或云端托管；需要 macOS/Linux 一键体验（当前证据只覆盖 Windows）。

---

## 从这里开始：一份能立刻用上的手册

`HARNESS-GUIDE.md` 提供四种 CLI 在 Windows 上的调用示例、结果判据，以及 DeepSeek Harness 的能力边界。

五分钟能带走的三条硬规则（与手册第 1 节一致）：

1. **进程活着，不等于模型在执行。** 常见原因之一是 stdin 没有关闭——CLI 在等 EOF，事件流里一件事都没发生。
2. **不要把多行提示词经 `cmd.exe` 传进去。** `.cmd` 包装器会把提示词截到第一行，其余静默丢掉。
3. **不要盲传终端遗留的 `PWD` / `OLDPWD`。** 从 MSYS/Git Bash 启动时，部分 CLI 可能用它们定位项目目录，而不是进程的实际工作目录。

这三条不需要安装任何东西，也不依赖本目录中的任何组件。

---

## 这是什么 / 不是什么

**是**：一份跨 Harness 的调用与判断手册，加上一套把「派活 → 盯执行 → 拿回结果 → 独立核验」跑通后沉淀下来的方法。

**不是**：不是新的 Agent 运行时，不是统一控制台，不替换你已经在用的任何工具，不承诺跨平台一致，也不承诺 API、事件字段或配置格式稳定。

---

## 组件与当前状态

| 组件 | 现在在哪 | 状态 |
|---|---|---|
| 调用手册与方法（本目录） | 本仓库 | 首发内容 |
| [Agent-Autoloop](https://github.com/KKKKhazix/agent-autoloop) | 独立上游（MIT），非必装 | 个人 fork 的 [feat/multi-harness-v1.12.4 固定提交](https://github.com/JohnUtah1997/agent-autoloop/tree/0c158f2b9d94bff71527e9268a1ad06c587ca28e) 于 2026-12-11 经专项审核和公开历史隐私扫描后公开。该次操作仅发布个人分支，不是上游合入或正式发行；后续合入状态和当前兼容性 **UNKNOWN** |
| [Token Monitor](https://github.com/Javis603/token-monitor) | 独立上游（MIT），非必装 | 提供用量和额度信息 |
| AI-Resources-OBS | 内部使用，未对外发布 | 已消费 Token Monitor 数据，整理用量并在内部发布汇总；部分接口的使用及分发条款待核。共享池读数不能重复相加，窗口差值不能单独证明任务归因 |
| Session Backup | 未发布 | 计划：会话按日备份与可核验恢复。尚未达到公开条件 |
| Agent Control | 未发布 | 实验性：生成各工具的原生规则文件，**尚未用于真实部署** |

> 后三个组件目前**没有公开仓库**，不要尝试安装。上表是状态说明，不是发布承诺。

组件之间是松耦合：Autoloop 负责派活与回执，Token Monitor 提供本机用量事实，其余三个各自解决用量归集、会话备份与规则生成的问题，不要求同时使用。没有任何一个组件是入口的前提——只用手册也能开始。

---

## 最小可复现场景：判断一次调用到底有没有真的执行

前提：Windows PowerShell 环境，已安装并核实 OpenCode CLI、已登录目标 Provider，有权使用所选模型和当前工具权限。以下按 Windows 上 OpenCode v2.4.2 的历史入口与参数组合编写，不是这段命令的本轮实跑记录。当前版本行为 **UNKNOWN**，先核对本地帮助。

远端调用会联网发送输入，可能多步消耗额度或产生费用。示例**不是只读**：临时目录不是沙箱，CLI 还可能在目录外写入会话、缓存等。若要求只读，先核实有效权限与隔离，见手册 §4.4；无法确认就不要运行。`--standalone` 选择私有服务，不保证强杀后回滚或没有副作用。

以下按常见 npm 安装布局直接调用真实 `.exe`。若位置不同，先用 `Get-Command opencode.cmd` 定位并检查包装器指向，替换路径。保留 `-m`，只把其后的占位值换成可用的 `provider/model`；支持且需要时再附加 `#variant`。请整块运行：

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $exe = "$env:APPDATA\npm\node_modules\@opencode\cli\bin\opencode.exe"
    $model = '<provider>/<model>'
    if ($model -match '[<>]') { throw '请先填写模型名' }
    if (-not (Test-Path -LiteralPath $exe -PathType Leaf)) { throw '请先核对可执行文件路径' }
    $path = Join-Path ([IO.Path]::GetTempPath()) ("oc-probe-" + [guid]::NewGuid().ToString('N'))
    $probe = New-Item -ItemType Directory -Path $path -ErrorAction Stop
    Write-Host "检查目录：$($probe.FullName)"
    Push-Location -LiteralPath $probe.FullName -ErrorAction Stop
    try {
        if ((Get-Location).ProviderPath -ne $probe.FullName -or
            (Get-ChildItem -LiteralPath $probe.FullName -Force)) { throw '未进入新建的空目录' }
        & $exe run --standalone --format json -m $model "用一句话回答：1+1 等于几？"
        $exitCode = $LASTEXITCODE
        Write-Host "退出码：$exitCode"
        Get-ChildItem -LiteralPath $probe.FullName -Force
    } finally {
        Pop-Location
    }
}
```

1. **活动**：`step_start` 说明本轮有活动，不代表得到了答案。
2. **协议完成**：在同一会话、本轮最后有效回答步骤中，完整非空正文与 `step_finish.part.reason = stop` 对应，进程正常退出（退出码 0），且没有明确失败、断流或事件错配。工具调用前的片段不能代替最终回答。
3. **任务通过**：还要核实答案确实是 **2**，并检查工作目录和相关外部状态。答成 3 即使协议完成也不通过。若失败或状态不明，先核对进程、产物及副作用，不自动重跑。

---

## 文档导航

| 文档 | 回答什么问题 |
|---|---|
| `HARNESS-GUIDE.md` | 操作层：四种 CLI 调用、DSH 能力边界、完成判据与常见坑 |
| `AGENT-MANAGEMENT.md` | 方法层：先验证执行、选执行者、独立核验、收敛判断，以及失联时怎样交接 |
| `COMPATIBILITY.md` | 证据层：版本、平台、依赖与证据时点，以及明确写 UNKNOWN 的边界 |

入口不重复手册的参数表；几份文档对同一事实说法不一致时，以手册与 `COMPATIBILITY.md` 的证据时点为准。

---

## 兼容性摘要

- **操作系统**：有 Windows 历史样本，未分别证明 Windows 10、11 均覆盖；macOS 与 Linux 未实测。
- **运行时**：组件依赖及其来源见 `COMPATIBILITY.md` 第 3 节，不是阅读本目录的前提。
- **Harness**：历史样本与当前行为分开，版本范围不代表逐版验证，详见手册第 10 节。
- **网络**：代理或 TUN 可能影响外部 API，具体环境适用性 **UNKNOWN**。

---

## 安全与使用边界

- 所有 CLI 与服务的调用都受各自官方使用条款与额度规则约束。本文档**不提供**绕过限额、多设备滥用或共享订阅的方式，也不主张任何官方支持或合作关系。
- 历史样本不构成对任何服务可用性、价格或稳定性的承诺。
- 本文档不包含任何账户、凭据或会话内容；示例路径与模型串一律是占位符。
- 涉及个人隐私的数据（用量、会话备份、规则文件）请自行评估存储位置与访问权限，不要提交到公开仓库。

---

## 许可证

- 自有原创教程与方法论：**CC BY 4.0**；自有示例代码、命令和配置：**MIT**。适用范围见 `LICENSE.md`。
- 上游及第三方内容保留原有许可，不因收录而重新授权。来源见 `NOTICE.md`。
- 版权人：**JohnUtah1997，2026**。

---

## 当前明确不承诺

- 不提供安装器、一键部署脚本、统一控制台或数据库。
- 不承诺跨平台一致：当前只有 Windows 证据。
- 不承诺 API、配置格式或事件字段的稳定性。
- 不承诺「已实现」等于「已验收」：未真实部署的功能在上表标明。
- 不承诺任何组件之间的强依赖关系；任何一个都可以单独移除。
