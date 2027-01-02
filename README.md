# Liu Zewen · 刘泽文

I build tools for evaluating language models and debugging agents. When a score changes, I want to know which examples changed, whether the comparison was fair, and whether someone else can reproduce the verdict.

我做大模型评测和智能体可靠性工具。下面的例子可以离线复核一次模型回退，判断分数下降是否超过了可接受的范围。

[作品集 · Portfolio](https://aidless.github.io/portfolio-site/) · [Contact](https://github.com/aidless/aidless/blob/50ab404161009051fdd92fa62e4a6d0299c412e1/README.md#currently) · [Full project archive](https://github.com/aidless/aidless/blob/50ab404161009051fdd92fa62e4a6d0299c412e1/README.md)

## Three offline demos · 三个离线演示

| Try this | What to check |
|---|---|
| [eval-gate](https://github.com/aidless/eval-gate#reproduce-a-blocked-change) · 找出退步的题目 | Review the 35 answers that went from pass to fail. |
| [mcp-guard](https://github.com/aidless/mcp-guard#只读核对两份工具清单) · 核对工具变更 | Compare two local catalogs without updating the approved copy. |
| [agent-harness](https://github.com/aidless/agent-harness#先看一次完整的工具调用) · 复查执行过程 | Trace a one-line fix from file read to independent test run. |

## Would you ship this change?

In a bundled [eval-gate](https://github.com/aidless/eval-gate) example, a prompt change drops the pass rate from **87.92% to 80.63%** on the same 480 questions. The paired bootstrap interval for the change is **−8.75 to −5.83 percentage points**. Even a loss of 5.83 points is larger than the 3-point tolerance, so the gate returns **BLOCK**.

Try it with Python 3.10+ and Git. The clone needs network access. The demo uses local fixtures and needs no API key.

```bash
git clone --depth 1 https://github.com/aidless/eval-gate.git
cd eval-gate
python3 -m eval_gate.cli quickstart
python3 -m eval_gate.cli verify --run-dir eval-gate-runs/quickstart/p2_regression
python3 -m eval_gate.changes eval-gate-runs/quickstart/p2_regression
```

Look for `verdict=BLOCK` and `delta=-0.0729`. The four examples include a misleading pass and a change to a tool definition. These are [fixed test cases](https://github.com/aidless/eval-gate/blob/59781839456e10fba62e2b1bbb222239d5201fcf/docs/BENCHMARK.md), so they demonstrate how the gate behaves. They do not measure a live model.

## Explore by question

| Question | What to inspect |
|---|---|
| Can an answer pass a weak checker and still be wrong? | [auditable-llm-eval](https://github.com/aidless/auditable-llm-eval) separates verification from scoring. |
| How often does a model judge accept a wrong answer? | [judge-anchor](https://github.com/aidless/judge-anchor) measures errors on examples with verifiable answers. |
| What did the agent do before it failed? | [agent-harness](https://github.com/aidless/agent-harness) records the tool loop. [trace-replay](https://github.com/aidless/trace-replay) examines recorded traces offline. |
| Has an MCP tool changed since I approved it? | [mcp-guard](https://github.com/aidless/mcp-guard) compares tool definitions against a pinned snapshot. |
| Can CI independently reproduce a verdict? | [eval-verdict-rules](https://github.com/aidless/eval-verdict-rules) checks the evaluation JSON against explicit rules. |
| What can I catch before submitting a paper? | [tmaudit](https://github.com/aidless/tmaudit) runs local checks on a manuscript directory. |

## More work

[Execution isolation](https://github.com/aidless/eval-sandbox) · [Rubric quality](https://github.com/aidless/rubric-support-qa) · [Agent evaluation notes](https://github.com/aidless/aidless/blob/master/AGENT_EVAL.md) · [Judgment toolkit](https://github.com/aidless/aidless/blob/master/JUDGMENT_TOOLKIT.md)

This repository also contains a [portfolio MCP server](https://github.com/aidless/aidless/tree/master/portfolio-mcp). Its dataset is a historical snapshot. Run `make eval` from this repository to check the snapshot, or browse the [current repositories](https://github.com/aidless?tab=repositories).

[Sources and limitations of the November 2026 snapshot](PROFILE-2026-11-09.md)
