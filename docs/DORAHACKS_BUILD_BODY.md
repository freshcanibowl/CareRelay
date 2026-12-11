## The problem

A family says: "Mom has a clinic follow-up on Wednesday. I cannot drive her that morning, and someone still needs to run errands for her in the afternoon." Coordinating the handoff — who drives, who accompanies, who shops, and whether each caregiver actually accepted the task — is exactly the kind of multi-party delegation that agent apps get wrong when the model is allowed to decide business outcomes.

CareRelay solves it with a strict division: **the model interprets, Python decides.** All data is synthetic; no real patient records, locations, or medical decisions.

## How it works

One OpenMinion **0.1.26** agent (embedded Python SDK, local Qwen2.5-1.5B-Instruct via llama.cpp, an OpenAI-compatible endpoint) receives the family request:

1. `APIRuntime.from_config_path` configures the provider and isolates runtime files.
2. `Agent(forced_tools=["lookup_availability"])` interprets the request and must call the read-only, idempotent `@tool` that resolves authorized caregivers from the roster.
3. Python validates the result against the SDK's own turn metadata (`tools_executed` evidence) before trusting it — a "completed" turn with no executed tool is rejected.
4. The family approves in the terminal (`APPROVE`); only then does SQLite record assignments.
5. A task board tracks `pending → accepted → done`; pending tasks show reminders on every refresh.

The model has no write path to the task board. Failed model runs, ambiguous requests, uncovered tasks, or declined proposals create zero assignments.

## Key features

- Repeatable workflow: request → proposal → approval → acceptance → completion, fully scriptable and tested.
- Trustworthy tool gating: proposals are gated on executed-tool evidence, pinned by unit tests.
- Adversarially validated: the SDK blocks the app depends on were probed deterministically before being trusted — see the [probe matrix](https://github.com/freshcanibowl/CareRelay/blob/main/PROBE_MATRIX.md).
- Offline tests: `python -m unittest -v` (8 tests) runs without a model server; CI on Python 3.11/3.12.
- Reproducible CPU demo: deterministic synthetic roster, expected output documented, troubleshooting table included.

## Tech stack

- **OpenMinion 0.1.26 Python SDK** (Agent, APIRuntime, @tool, turn metadata)
- Qwen2.5-1.5B-Instruct (Q4_K_M GGUF) served by llama.cpp `llama-server --jinja`
- Python 3.11/3.12, SQLite, argparse CLI
- GitHub Actions CI

## Hackathon requirements

- **Public repo + README (setup/run)**: https://github.com/freshcanibowl/CareRelay
- **Working example**: `python care_relay.py --state .care-relay-demo propose` (default Wednesday request)
- **Demo video (95 s, real model run)**: https://github.com/freshcanibowl/CareRelay/blob/main/demo/care-relay-demo.mp4 · [CLI transcript](https://github.com/freshcanibowl/CareRelay/blob/main/demo/transcript.txt)
- **Building Blocks Tested**: https://github.com/freshcanibowl/CareRelay/blob/main/BUILDING_BLOCKS_TESTED.md — three findings: (1) auto fact-extraction inserts a blocking model step on small models; (2) llama.cpp b8200 grammar failure ⇒ turn completes with zero tool executions; (3) executed-tool evidence exists in turn metadata but is undocumented.
- **Probe matrix (adversarial validation)**: https://github.com/freshcanibowl/CareRelay/blob/main/PROBE_MATRIX.md — 8 deterministic offline probes over the three blocks CareRelay depends on (tool permission model, `forced_tools`, result metadata); 5 pass, 3 filed upstream.
- **What We Learned**: https://github.com/freshcanibowl/CareRelay/blob/main/WHAT_WE_LEARNED.md
- **Bonus — bug reports + substantive fix PR**:
  - [#1095](https://github.com/openminion/openminion/issues/1095) (executed-tool metadata undocumented) → fix PR [#1096](https://github.com/openminion/openminion/pull/1096): `AgentRunResult.tools_executed` / `ToolExecutionRecord` / `tool_activity`, docs, tolerance tests; 79 tests passing.
  - [#1104](https://github.com/openminion/openminion/issues/1104): a one-character typo in `forced_tools` is silently dropped — construction, run result and tool-activity metadata are all indistinguishable from not setting it.
  - [#1105](https://github.com/openminion/openminion/issues/1105): `@tool(min_scope=...)` accepts any string; a casing-correct typo silently reclassifies a read-only tool as a write.
- **Submission PR**: https://github.com/cortensor/community-projects/pull/164

Untested scope, stated honestly: Portal, Gemma4, delegation, persistent conversation resumption, and SDK task scheduling. The demo runs on a local CPU model, so judges can repeat it without hosted-model credentials.
