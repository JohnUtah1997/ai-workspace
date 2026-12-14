# 来源与第三方声明

## 1. 本目录内容的来源

以下四份内容文档均含由 AI 生成的文字或示例，并经整理、修订。AI 输出可能与其他材料相似；署名与许可不代表对第三方内容享有独占权。

- `README.md`、`COMPATIBILITY.md`：根据 Windows 历史实践、公开资料和测试样例整理；[Codex 事件示例](https://developers.openai.com/codex/noninteractive/)与 [OpenCode CLI](https://opencode.ai/docs/cli/commands/) 供核对。
- `HARNESS-GUIDE.md`：改写自署名人在个人 fork 中新增的[独立手册](https://github.com/JohnUtah1997/agent-autoloop/blob/0c158f2b9d94bff71527e9268a1ad06c587ca28e/docs/harness-invoke.md)，并按公开协议及反例修订，并非将整个上游仓库改授 CC BY。
- `AGENT-MANAGEMENT.md`：对跨 Agent 协作实践的方法论整理，不包含任何私有项目内容。

## 2. 引用的公开仓库

| 项目 | 地址 | 许可 | 本目录的用法 |
|---|---|---|---|
| Agent-Autoloop（上游） | <https://github.com/KKKKhazix/agent-autoloop> | MIT | 仅链接与文字引用，不重新分发 |
| Agent-Autoloop（个人 fork） | <https://github.com/JohnUtah1997/agent-autoloop> | MIT（随上游） | 引用固定提交 `0c158f2` 中的公开测试作为案例来源，不复制源码 |
| Token Monitor（上游） | <https://github.com/Javis603/token-monitor> | MIT | 仅链接与文字引用，不重新分发 |

个人 fork 的分支与提交：`feat/multi-harness-v1.12.4` @ `0c158f2b9d94bff71527e9268a1ad06c587ca28e`（2026-12-11 公开）。该次仅发布个人分支；后续上游合入情况 **UNKNOWN**。

- 首屏反例：[OpenCode 断流](https://github.com/JohnUtah1997/agent-autoloop/blob/0c158f2b9d94bff71527e9268a1ad06c587ca28e/tests/opencode.test.ts#L176-L187)、[Grok 额度错误](https://github.com/JohnUtah1997/agent-autoloop/blob/0c158f2b9d94bff71527e9268a1ad06c587ca28e/tests/grok.test.ts#L82-L87)。另见 [Antigravity 结果信封](https://github.com/JohnUtah1997/agent-autoloop/blob/0c158f2b9d94bff71527e9268a1ad06c587ca28e/tests/antigravity.test.ts#L24-L65)。
- Agent-Autoloop 上游原版权：Copyright (c) 2026 数字生命卡兹克，MIT（[原始声明与全文](https://github.com/JohnUtah1997/agent-autoloop/blob/0c158f2b9d94bff71527e9268a1ad06c587ca28e/LICENSE)）。该署名属于上游，不是对本目录原创内容的署名；如涉及上游 MIT 部分，保留此版权行及 `LICENSE-MIT.txt` 中自 “Permission is hereby granted” 起的完整授权与免责条款。

## 3. 第三方名称

ANTIGRAVITY、Codex、DeepSeek Harness、Grok、OpenCode、Token Monitor 等名称与标识归各自所有者所有。本目录仅在说明兼容对象时指示性使用这些名称，不主张任何官方关系，也未复制其商标图形。

## 4. 未纳入的内容

本目录不包含：组件源码、测试数据、内部记录、完整会话内容、账户与凭据、私有基础设施配置。相关事项留在内部记录与后续发布流程中处理。
