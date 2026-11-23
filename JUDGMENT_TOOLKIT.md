# Judgment toolkit — 四仓一套，判据是退出码不是注释

四个仓各自独立可装、离线可跑、CI 全绿、都发 `v0.1.0`。它们从同一段真实工作里长出来：把 5,334 条抖音收藏的 63 批逐条判读里反复用到的判据，固化成**会变红、可自测、有退出码**的可复用资产。四仓互相引用，本文件是顶层索引。

## 四仓各回答一个问题

| 仓 | 回答的问题 | 可核对的数字 | 最短验证命令 |
|---|---|---|---|
| [`agent-judgment-skills`](https://github.com/aidless/agent-judgment-skills) | 判据 skill 从哪来？ | 44 个逐字保留的 `SKILL.md`，6 类（闸门 9/审计 21/测量 7/溯源 3/判决 3/可复现 1） | `bash tests/selftest.sh` |
| [`token-ruler`](https://github.com/aidless/token-ruler) | 省了多少 token、什么口径？ | char4/word/tiktoken 三方法；样例 156→87 saved 44.23%；8 unittest | `python3 -m token_ruler measure --before examples/before_sample.txt --after examples/after_sample.txt` |
| [`gate-runner`](https://github.com/aidless/gate-runner) | 任意产物过不过一组规则？ | 四类规则（must_contain/must_not_contain/min_lines/json_valid）+ 正控/三注入违规 selftest | `python3 -m gate_runner.cli check --spec examples/spec.json --target examples/good_target` |
| [`judge-pipeline`](https://github.com/aidless/judge-pipeline) | 一份判读稿结构合格吗？ | 五组断言 + 正控绿/三注入红/漏根负控；tier63 真样例 rows=10 tiers=A2B6C2 | `python3 -m judge_pipeline.cli check --file <判读md>` |

四个仓的退出码语义一致：`0` 全过 / 非 `0` 有 FAIL（gate-runner 另用 `2` 表示 spec 非法）。每仓自检都注入过违规样本，证明闸真的会红，而不是恒绿装饰。

## 一条链怎么串

```
判据从哪来 (agent-judgment-skills: 44 SKILL.md)
   ↓ 挑一条判据
判据怎么落地 (gate-runner: 候选 + 规则 → PASS/FAIL + rc)
   ↓ 落到具体判读稿
判读稿结构对不对 (judge-pipeline: 表行/小节/档段/分布/id 五组断言)
   ↓ 顺手量一下省了多少
省 token 的口径一致吗 (token-ruler: 三种方法 + 落盘口径)
```

四仓无运行时依赖——不必全装，按你手上要判的东西挑一个即可。串成一套是为了让方法论可发现、可互相引用，不是造一个必须整体安装的平台。

## 为什么是这四个

建造前都跑过 `census-before-recommending-a-build` 普查：声明扫描域（home 一级目录 + `~/.dsh/skills`），按"说明 + 带退出码的断言 CLI + 测试"三组件谓词逐项比对，剔自指与综述噪音，三态判决均为 `MUST_BUILD_NEW`——盘上没有能直接复用的整套，缺的是**打包与分发形态**，不是判据本身（判据散落在 306 个 skill 与十几个实验仓里）。判决详情见各仓 `CENSUS.md`。

## 版本与边界

- 四仓均 `v0.1.0`、PUBLIC、GitHub Actions CI `success`，README 徽章可点。
- 未发布到 PyPI（`judge-pipeline`/`gate-runner`/`token-ruler` 都是 `pip install -e .` 或纯标准库直跑）；`agent-judgment-skills` 是 `install.sh` 幂等拷贝。
- 大胆引用的数字只有上表那些——每条都能用"最短验证命令"当场复算。没有外部用户、没有 benchmark 宣称。
