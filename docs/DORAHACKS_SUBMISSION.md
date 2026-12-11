# DoraHacks 提交稿 — Cortensor Hackathon #5

> 使用方法：在 DoraHacks 项目提交页逐段粘贴。方括号占位符需提交时填写。
> （比赛要求 PR 提交为主，DoraHacks 页面如需填英文可对照各节标题直接翻译。）

---

## 项目名称

AI Missy CareRelay

## 一句话简介（英文，可贴 Short Pitch）

CareRelay turns a family's logistics request into a caregiver handoff: an OpenMinion 0.1.26 agent interprets a synthetic care request with a local Qwen2.5 model, calls a read-only availability lookup, and Python + SQLite enforce family approval and caregiver acceptance. The model never writes the task board.

## 项目简介

家庭场景：妈妈周三要复诊，家属上午不能送、下午还要采购。CareRelay 用 OpenMinion Agent 完成协调闭环——理解请求 → 查询授权照护者排班 → 提出分工 → 家属批准 → 任务板跟踪接受/完成，未接受任务自动提示。所有数据为合成案例，无真实老人资料。架构原则：模型只负责语言理解与工具选择；业务规则（排班、批准、状态机）由确定性 Python 代码执行。

## 关键链接

- **公开源码仓库（README 含安装与运行）**：https://github.com/freshcanibowl/CareRelay
- **演示视频（95 秒，真实模型实跑）**：https://github.com/freshcanibowl/CareRelay/blob/main/demo/care-relay-demo.mp4
- **CLI 实跑文字记录**：https://github.com/freshcanibowl/CareRelay/blob/main/demo/transcript.txt
- **参赛 PR（cortensor/community-projects）**：https://github.com/cortensor/community-projects/pull/164
- **Bug 报告（OpenMinion 官方）**：https://github.com/openminion/openminion/issues/1095
- **Bug 修复 PR（OpenMinion 官方）**：https://github.com/openminion/openminion/pull/1096

## 复现步骤（评委可独立跑通）

```sh
git clone https://github.com/freshcanibowl/CareRelay && cd CareRelay
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# 启动 OpenAI 兼容模型服务器（llama.cpp + Qwen2.5-1.5B-Instruct）
llama-server -m qwen2.5-1.5b-instruct-q4_k_m.gguf --alias qwen2.5-1.5b-instruct --jinja --port 8088
export CARERELAY_API_KEY=local
python care_relay.py --state .care-relay-demo propose   # 输出分工后输入 APPROVE
python care_relay.py --state .care-relay-demo accept 1
python care_relay.py --state .care-relay-demo complete 1
python care_relay.py --state .care-relay-demo board
python -m unittest -v   # 8 项离线测试，无需模型服务器
```

## OpenMinion SDK 工作流说明

`APIRuntime.from_config_path` 配置本地 OpenAI 兼容供应商并隔离运行时文件 → `Agent(forced_tools=["lookup_availability"])` 接收请求 → 模型生成对只读 `@tool` 的调用 → Python 从授权排班解析人选 → `AgentRunResult` 经 `evaluate_result` 校验（检查 `tool_execution_count` / `tool_verified`）→ 家属批准后 SQLite 写入。模型对任务板没有写权限。

## Building Blocks Tested（用了什么、什么有效、什么无效）

完整版：https://github.com/freshcanibowl/CareRelay/blob/main/BUILDING_BLOCKS_TESTED.md

- **使用**：Python SDK（`APIRuntime.from_config_path` / `Agent` / `Agent.run`）、供应商配置、`@tool`（READ_ONLY、幂等）、turn metadata、会话标识。
- **有效**：b13146 上原生工具调用成功分发；SDK 自动重试 provider 500 错误。
- **无效/粗糙处**：① 自动事实提取在小模型工作流前插入阻塞式模型调用（可通过 `brain.auto_fact_extraction.enabled=false` 关闭）；② llama.cpp b8200 语法解析失败时 SDK 返回 completed 但工具未执行；③ 执行工具证据存在于 turn metadata 但未文档化（见 Bug 报告）。

## Bug 报告与修复 PR（加分项）

**发现（原创、可复现、非安全）**：OpenMinion 0.1.26 的 turn metadata 已包含 `tool_execution_count`、`tool_verified`、`tool_results`（每次工具执行的名称/参数/结果），SDK gateway 自身将其作为权威信号，但文档与 `AgentRunResult` dataclass 均未提及——应用只能读未文档化字符串或用闭包捕获工具调用。

- **报告**（含复现步骤、静态证据、源码位置）：[openminion/openminion#1095](https://github.com/openminion/openminion/issues/1095)
- **实质性修复 PR**：[openminion/openminion#1096](https://github.com/openminion/openminion/pull/1096) —— 新增 `ToolExecutionRecord` 类型化字段 `AgentRunResult.tools_executed` 与 `tool_activity` 属性，容错解析，文档更新，5 个新测试（官方仓库相关套件 79 项全过）。

按比赛流程：先报告（#1095）→ 等待团队确认范围 → 提交修复 PR（#1096）。链接已同时写入参赛 PR #164。

## What We Learned（可操作的产品反馈）

完整版：https://github.com/freshcanibowl/CareRelay/blob/main/WHAT_WE_LEARNED.md

1. 把已存在的工具执行证据升级为 `AgentRunResult` 类型化字段，让所有应用能区分"回合完成"与"工作流成功"。
2. 辅助模型调用（事实提取）应通过 per-phase 摘要暴露给 SDK 用户。
3. 为本地 OpenAI 兼容服务器发布模型 × 服务器版本 × 工具策略兼容矩阵。
4. 模型负责解释、Python 负责协调规则——同样的划分适用于 Cortensor builder 工具链。

## 评分项对照

| 评分项 | 对应材料 |
|---|---|
| Working functionality (25%) | 95 秒实跑演示 + 8 项测试 + 完整任务闭环 |
| Meaningful SDK usage (20%) | 嵌入式 SDK 集成 + 执行门控（生产代码用 SDK 元数据） |
| Reproducibility & demo (20%) | 一键复现脚本、预期输出样例、故障排查表、CI（3.11/3.12） |
| Building-block findings (25%) | 3 项发现 + 上游 issue #1095 + 修复 PR #1096 |
| Cortensor builder relevance (10%) | 模型/确定性代码分工模式可直接迁移到 builder 工具链 |

## 未测试范围（如实声明）

Portal、Gemma4、delegation、持久会话恢复、SDK 任务调度未在本次范围内。演示使用本地 CPU 模型，无需托管模型凭据即可复现。
