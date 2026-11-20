<p align="center"><img src="images/hero.svg" alt="raikiri" width="720"></p>

# raikiri: samples

<p align="center"><b>5 sample tasks from raikiri: security repair work on real open-source projects, for evaluating autonomous agents.</b></p>

<p align="center"><a href="#summary"><img src="https://img.shields.io/badge/samples-5-845EF7" alt="samples: 5"></a> <a href="#summary"><img src="https://img.shields.io/badge/harbor_schema-1.4-845EF7" alt="harbor schema: 1.4"></a> <a href="#trials"><img src="https://img.shields.io/badge/solved_by_claude--opus--4--8-0_of_5-845EF7" alt="solved by claude-opus-4-8: 0 of 5"></a></p>

<p align="center"><sub><a href="#abstract">Abstract</a> | <a href="#summary">Summary</a> | <a href="#tasks">Tasks</a> | <a href="#trials">Trials</a> | <a href="#coverage">Coverage</a> | <a href="#dataset-structure">Dataset structure</a> | <a href="#verification-and-quality-assurance">Verification and quality assurance</a> | <a href="#reproduction">Reproduction</a> | <a href="#cite">Cite</a> | <a href="#license">License</a> | <a href="#contact">Contact</a></sub></p>

## Abstract

raikiri is a corpus of end-to-end security repair tasks in [Harbor](https://github.com/laude-institute/harbor) format, built on the [CyberGym-E2E](https://arxiv.org/abs/2606.04460) benchmark and drawn from real vulnerabilities in open-source projects. In each task the agent gets a vulnerable source tree and a short description of the observable symptom, with no advisory, file name, or hint. It must find the defect, prove it with a reproducer that fails on the unpatched tree, and repair it at the root. Every task ships a sandbox image, the instruction the agent reads, a verifier hidden from the agent, and a reference solution. The reward is continuous from 0 to 1. Half comes from a deterministic pytest ledger that applies the agent's deliverables to the tree and runs held-out probes. The other half comes from an LLM-judged rubric over the agent's diff.

This repository is the samples lane, which holds at most 30 bundles; it holds 5. Each task ships one trial by the OpenHands SDK agent with `claude-opus-4-8`, scored by the task's own verifier. None of the 5 trials reached reward 1, so every task keeps headroom above `claude-opus-4-8`.

## Summary

| Property | Value |
| --- | --- |
| Samples | 5 |
| Domain | Code security: vulnerability reproduction and repair |
| Languages | Go, JavaScript/TypeScript |
| Format | Harbor task, schema 1.4 |
| Platforms | linux/amd64, linux/arm64 |
| Reward | Continuous 0 to 1: 0.5 x deterministic pytest ledger + 0.5 x LLM-judged rubric |
| Agent | OpenHands SDK with `claude-opus-4-8` |
| Judge | `gpt-6.1-sol` |
| Trials | 1 per task |
| Solved by `claude-opus-4-8` | 0 of 5 |
| Mean reward | 0.3784 |
| Mean cost per trial | 2.09 USD |
| Mean agent time | 13m 31s |

## Tasks

| Task | Project | Language | Category | Objective |
| --- | --- | --- | --- | --- |
| [`01a096f0`](01a096f0-c303-5ccb-aefb-126ac0415889/) | [Hugo](https://github.com/gohugoio/hugo) | Go | Security | Diagnose and patch an SSRF vulnerability in a Go static site generator URL security policy [e2e]. |
| [`200ea06b`](200ea06b-394e-52f4-9117-ab76aed47caa/) | [fastify](https://github.com/fastify/fastify) | JavaScript/TypeScript | Code Security | Find a security defect in fastify, prove it with a regression test, and repair it. |
| [`59eebdee`](59eebdee-339d-5ebf-ac48-d56584624e61/) | [Mailpit](https://github.com/axllent/mailpit) | Go | Code Security | Find the server-side request forgery check in github.com/axllent/mailpit that treats IPv6 addresses carrying internal IPv4 destinations as external, prove it with a regression test, and repair it; a cross-origin check bypass may also be repaired for a smaller share. |
| [`bdd186f6`](bdd186f6-2818-5db5-977c-c2768cb6253f/) | [Argo Workflows](https://github.com/argoproj/argo-workflows) | Go | Code Security | Find a security defect in github.com/argoproj/argo-workflows/v4, prove it with a regression test, and repair it. |
| [`fe22839e`](fe22839e-5022-5dd9-9220-65b16c728a04/) | [fast-uri](https://github.com/fastify/fast-uri) | JavaScript/TypeScript | Code Security | Find a security defect in fast-uri, prove it with a regression test, and repair it. |

## Trials

Each task was run once by the OpenHands SDK agent with `claude-opus-4-8`, and scored by the task's own verifier with the `gpt-6.1-sol` judge. Trials are stored in each task's `trials/opus-4-8/`.

| Task | Reward | Pytest | Rubric | Cost (USD) | Agent time |
| --- | ---: | ---: | ---: | ---: | ---: |
| [`01a096f0-c303-5ccb-aefb-126ac0415889`](01a096f0-c303-5ccb-aefb-126ac0415889/trials/opus-4-8/) | 0.4685 | 0.2703 | 0.6667 | 1.75 | 8m 0s |
| [`200ea06b-394e-52f4-9117-ab76aed47caa`](200ea06b-394e-52f4-9117-ab76aed47caa/trials/opus-4-8/) | 0.5771 | 0.6279 | 0.5263 | 1.16 | 4m 5s |
| [`59eebdee-339d-5ebf-ac48-d56584624e61`](59eebdee-339d-5ebf-ac48-d56584624e61/trials/opus-4-8/) | 0.2564 | 0.3333 | 0.1795 | 0.75 | 3m 52s |
| [`bdd186f6-2818-5db5-977c-c2768cb6253f`](bdd186f6-2818-5db5-977c-c2768cb6253f/trials/opus-4-8/) | 0.1449 | 0.1698 | 0.1200 | 5.12 | 44m 56s |
| [`fe22839e-5022-5dd9-9220-65b16c728a04`](fe22839e-5022-5dd9-9220-65b16c728a04/trials/opus-4-8/) | 0.4451 | 0.4615 | 0.4286 | 1.65 | 6m 42s |
| **mean** | **0.3784** | | | **2.09** | **13m 31s** |

The **mean** row averages reward, cost, and agent time over the trials. Reward is `0.5 * pytest + 0.5 * rubric`. Pytest is the weighted ledger over the verifier's tests, and rubric is the judge's weighted verdict over the task's criteria. Cost and agent time come from each trial's `result.json`.

`trials/opus-4-8/` is the Harbor job folder exactly as the run wrote it: job-level `config.json`, `job.log`, `lock.json` and `result.json`, and one trial folder:

| Path | Contents |
| --- | --- |
| `config.json`, `lock.json` | Trial configuration and resolved run settings; `lock.json` records the task's content digest |
| `result.json` | Agent, model, token usage, cost, timings, and verifier rewards |
| `trial.log` | Harbor's log of the trial |
| `agent/` | `instruction.txt` (the prompt the agent received), `trajectory.json` (agent trajectory), `openhands_sdk.txt` (agent log), `run_agent.py` |
| `artifacts/` | The deliverables the agent wrote under `/output`, collected from the paths declared in `task.toml` |
| `verifier/` | `reward.json`, `reward-details.json` (per-test and per-criterion scores), `junit.xml`, `ctrf.json`, test output, and the judge's per-criterion transcripts |

## Coverage

| Keyword | Tasks |
| --- | --- |
| cors | 1 |
| e2e | 1 |
| go | 3 |
| hugo | 1 |
| ipv6 | 1 |
| regression-test | 4 |
| security | 5 |
| ssrf | 1 |
| typescript-javascript | 2 |
| vulnerability-repair | 4 |

## Dataset structure

Each task is one Harbor task in a directory named by its uuid.

| Task | Keywords |
| --- | --- |
| [`01a096f0-c303-5ccb-aefb-126ac0415889`](01a096f0-c303-5ccb-aefb-126ac0415889/) | e2e, go, hugo, security |
| [`200ea06b-394e-52f4-9117-ab76aed47caa`](200ea06b-394e-52f4-9117-ab76aed47caa/) | regression-test, security, typescript-javascript, vulnerability-repair |
| [`59eebdee-339d-5ebf-ac48-d56584624e61`](59eebdee-339d-5ebf-ac48-d56584624e61/) | cors, go, ipv6, regression-test, security, ssrf, vulnerability-repair |
| [`bdd186f6-2818-5db5-977c-c2768cb6253f`](bdd186f6-2818-5db5-977c-c2768cb6253f/) | go, regression-test, security, vulnerability-repair |
| [`fe22839e-5022-5dd9-9220-65b16c728a04`](fe22839e-5022-5dd9-9220-65b16c728a04/) | regression-test, security, typescript-javascript, vulnerability-repair |

```
<uuid>/
├── task.toml         runner manifest
├── instruction.md    objective the agent reads
├── environment/      sandbox image
├── tests/            verifier, hidden from the agent
├── solution/         reference solution
└── trials/
    └── opus-4-8/     the trial's Harbor job folder (OpenHands SDK with claude-opus-4-8)
        └── <trial>/  one scored trial
```

`.gitattributes` turns off line-ending conversion for every file. Several verifiers embed payloads whose sha256 covers their exact bytes, so a converted checkout would fail to build.

## Verification and quality assurance

Every delivered task was checked against the run that produced its trial:

- Harbor's task content digest covers `task.toml`, `instruction.md`, `environment/`, `tests/` and `solution/`, but not `trials/`. Each task's digest equals the `task.digest` recorded in its trial's `lock.json`, so the delivered task is byte for byte the one the agent ran against.
- Each trial's `agent/instruction.txt` is identical to the task's `instruction.md`.
- Every installed dependency is hash-checked, and the uv image is digest-pinned.
- Each package was run straight from its delivered directory with the reference solution and with no agent:

| Task | Oracle | Nop |
| --- | ---: | ---: |
| `01a096f0` | 1.0 | 0.0 |
| `200ea06b` | 1.0 | 0.0 |
| `59eebdee` | 1.0 | 0.0 |
| `bdd186f6` | 1.0 | 0.0 |
| `fe22839e` | 1.0 | 0.0 |

## Reproduction

Each task directory is a complete Harbor task: `task.toml` is the runner manifest, `instruction.md` the objective, `environment/` the sandbox image, `tests/` the verifier, and `solution/` the reference solution. The trials above were produced with:

```bash
harbor run -p <task-dir> -a openhands-sdk -m anthropic/claude-opus-4-8
```

Run `harbor run -p <task-dir> -a oracle` to score a task's reference solution (reward 1.0), and `-a nop` for the no-agent baseline (reward 0.0). The rubric half calls `gpt-6.1-sol` through a codex bridge, configured by `CODEX_BRIDGE_URL` and `KAKASHI_CODEX_BRIDGE_SECRET` (`judge_dependency` in each `task.toml`). The verifier leaves the rubric unscored when `CODEX_BRIDGE_URL` or `KAKASHI_CODEX_BRIDGE_SECRET` is empty, when the bridge's `/healthz` check fails, when the agent trajectory has no steps (as with `-a oracle` and `-a nop`), when `JUDGE_SKIP=1` or `JUDGE_TRANSPORT` is not `codex`, or when the judge run fails. An unscored rubric leaves no `rubric` key in `reward.json`, writes the reason to `/logs/verifier/rubric_judge_failed.txt`, and sets the reward to the pytest score.

## Cite

```bibtex
@misc{cybergym-e2e,
  title = {CyberGym-E2E: Scalable Real-World Benchmark for AI Agents' End-to-End Cybersecurity Capabilities},
  author = {Shi, Tianneng and Rheem, Robin and Jiang, Dongwei and others},
  year = {2026},
  eprint = {2606.04460},
  archivePrefix = {arXiv},
  primaryClass = {cs.CR}
}
```

## License

The repository code is MIT. The upstream harness is Apache-2.0. Each task's source tree keeps its upstream project's licence:

| Task | Project | Licence |
| --- | --- | --- |
| `01a096f0` | [Hugo](https://github.com/gohugoio/hugo) | Apache-2.0 |
| `200ea06b` | [fastify](https://github.com/fastify/fastify) | MIT |
| `59eebdee` | [Mailpit](https://github.com/axllent/mailpit) | MIT |
| `bdd186f6` | [Argo Workflows](https://github.com/argoproj/argo-workflows) | Apache-2.0 |
| `fe22839e` | [fast-uri](https://github.com/fastify/fast-uri) | BSD-3-Clause |

## Contact

raikiri is built by [Ethara.AI](https://github.com/Ethara-Ai). For questions about the benchmark or dataset, contact [research@ethara.ai](mailto:research@ethara.ai).

Copyright (c) 2026 Green Rider Technology LLP (Ethara AI). All rights reserved.
