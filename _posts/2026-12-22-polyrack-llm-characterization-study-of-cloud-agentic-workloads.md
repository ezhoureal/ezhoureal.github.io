---
layout: post
title: "PolyRack-LLM: A Characterization Study of Cloud Agentic Workloads"
date: 2026-12-22 10:00:00 +0100
author: "Tianer Zhou, Shitong Guo, and Idhibhat Pankam"
categories: LLM-Systems
excerpt: "<p>LLM agents alternate between GPU inference and CPU tool calls: a harness builds prompts and parses replies, while tools run shell commands, test suites, training scripts, browsers, and remote services. Yet datacenter GPU servers size their CPUs for inference alone (e.g., 14 cores per GPU on a DGX H100).</p>"
---

[View the original paper (PDF)]({{ "/assets/polyrack-llm-paper.pdf" | relative_url }}){: .btn .btn-primary target="_blank" rel="noopener"}

## Abstract

LLM agents alternate between GPU inference and CPU tool calls: a harness builds prompts and parses replies, while tools run shell commands, test suites, training scripts, browsers, and remote services. Yet datacenter GPU servers size their CPUs for inference alone (e.g., 14 cores per GPU on a DGX H100). We present PolyRack-LLM, a characterization study of cloud agentic workloads across six task categories (coding, data science, tool use, deep research, browsing, and computer use) on a 4-H100, 64-core Zen 4 node, with every cross-workload comparison normalized within each workload. We ask three questions.

**Q1 (Allocation):** Eight cores for eight agents (2 per GPU) reach at least 93% of peak throughput in five of six workloads; only ML training (MLE-bench) needs more, keeping 23.7 cores busy on average.

**Q2 (Bottlenecks):** GPU decode dominates task time (59% on average on four workloads) while prefill takes only 7% thanks to an 88% prefix-cache hit rate. On the CPU, interpreted Python code stalls 44% of pipeline slots in the frontend on average (at least 48 op-cache misses per 1k instructions), whereas ML training stalls 83% in the backend. File lookups take up to 43% of agents' kernel time, and, contrary to our hypothesis, 95% of the harness's lookups are Python start-up imports rather than state management.

**Q3 (Energy):** GPU energy per task falls by 40% on average (up to 63%) from 1 to 4 agents per GPU and reaches its minimum near KV-cache capacity.

We translate these findings into system implications and research directions.

## 1. Introduction

LLM serving is commonly studied as a GPU problem: batching, KV-cache management, and disaggregating prefill from decode [[23](#ref-23), [25](#ref-25)]. Agentic workloads change the shape of that problem. An agent runs a loop in which the model picks an action, a tool carries it out on the host, and the output becomes part of the next prompt. Every step crosses between GPU inference and CPU execution, where the CPU side runs an agent *harness*, the agent's *tools*, and often an *environment* the tools act on (a browser, a code repository, or a desktop VM).

Datacenter GPU servers nonetheless size their CPUs for inference alone: a DGX H100 provides 112 cores for 8 GPUs, or 14 per GPU. Whether that ratio is too large or too small for agents, what limits end-to-end task speed, and how to minimize energy per task determine how an agent rack should be provisioned and designed. Recent agentic systems studies highlight bursty CPU demand, non-LLM latency dominance, and OS/memory overheads [[1](#ref-1), [2](#ref-2), [3](#ref-3), [6](#ref-6), [7](#ref-7)], while earlier characterizations focus on GPU cost and test-time scaling [[22](#ref-22)]; prior microarchitectural CPU characterizations target scale-out server workloads [[20](#ref-20)] without a GPU in the loop.

We address this gap by running six agentic benchmarks, one per category of agentic task, all driven by the same harness against the same vLLM server on one node with 4 H100 GPUs and 64 Zen 4 cores. We ask three research questions:

- **Q1 (Allocation, [§4](#sec-q1)):** What is the most efficient CPU allocation for cloud agents, and how does it vary by task type?
- **Q2 (Bottlenecks, [§5](#sec-q2)):** At the task, microarchitectural, kernel, and harness levels, what bottlenecks agent execution speed?
- **Q3 (Energy, [§6](#sec-energy)):** How should GPU energy per agentic task be optimized?

**Key findings.**

- **One core per agent (2 per GPU) suffices for 5 of 6 workloads** ([§4](#sec-q1)). Eight cores for eight agents reach at least 93% of peak throughput; only ML training uses extra cores (23.7 on average).
- **Decode dominates task time; Python stalls the frontend; Python package imports incur most of the file-metadata lookups in the kernel** ([§5](#sec-q2)). Decode takes 59% of task time on average on four workloads, while prefix caching keeps prefill at 7%. On the CPU, Python stalls 44% of slots in the frontend on average while ML training stalls 83% in the backend. File lookups take up to 43% of agents' kernel time, and 95% of the harness's lookups are Python imports at start-up.
- **Energy per task is lowest near KV-cache capacity** ([§6](#sec-energy)). Adding agents cuts GPU energy per task by 40% on average (up to 63%) at 4 agents per GPU, until KV-cache pressure forces re-prefills.

**Contributions.**

1. A controlled CPU-side characterization methodology across six agentic task categories under one harness and server, with environments isolated from the CPU cap and metrics normalized within each workload ([§3](#sec-method)).
2. A four-layer bottleneck analysis—task stages, user-mode pipeline slots, kernel syscalls, and harness lookup paths—including negative results on harness state management, L3 cache contention, and cold-CPU penalties ([§5](#sec-q2)).
3. A GPU energy-versus-load study showing how batching amortizes idle power until KV-cache eviction ([§6](#sec-energy)).
4. Concrete rack-design implications and future research directions for agentic serving ([§7](#sec-implications)).

## 2. Background: The Agent Loop on a GPU Node {#sec-background}

![The agent loop on one node. The CPU cap covers vLLM's host processes, the harness, and the tools; the environment runs outside it, as it has its own machine in practice.]({{ "/assets/post5_001_agent_loop.svg" | relative_url }}){: #fig-loop}

**Figure 1.** The agent loop on one node. The CPU cap covers vLLM's host processes, the harness, and the tools; the environment runs outside it, as it has its own machine in practice.

[Figure 1](#fig-loop) shows the software sharing a node. The *inference engine* (vLLM [[23](#ref-23)]) batches requests from all agents on the GPUs via an engine process and one worker process per GPU. The *agent harness* runs the loop for each task: it builds prompts, parses tool calls, spawns tools, and appends outputs. We use Kimi-Code [[24](#ref-24)] (its Python CLI implementation, `kimi-cli`, prior to the TypeScript rewrite) across all six workloads. The *tools* run on the host: shell commands, test suites, training scripts, a headless browser, or MCP servers wrapping remote APIs. Some tools act on an *environment* (desktop VMs, websites), which in production runs on separate machines.

Two properties of the loop shape the CPU side. First, each turn resends the entire conversation: on SWE-bench+ and MLE-bench, prompts average 38k tokens, of which only 1.5k are new, so a prefix cache [[23](#ref-23)] skips most prefill work. Second, each agent is serial: it is either waiting on tokens or running a tool, never both. Node throughput therefore depends on how many agents keep the GPU batch populated while others execute tools.

## 3. Methodology {#sec-method}

**Platform.** One node with 4 NVIDIA H100 GPUs and 2 AMD EPYC 9334 CPUs (64 Zen 4 cores) on a shared HPC cluster with a GPFS file system. vLLM serves Qwen3-Coder-30B-A3B [[26](#ref-26)], a mixture-of-experts model, with 4-way tensor parallelism (TP=4) at temperature 0 on five workloads. OSWorld requires vision and uses Qwen3.8-27B [[27](#ref-27)], a reasoning model, at temperature 1.

**Workloads.** [Table 1](#tab-workloads) lists one benchmark per category of agentic task. A *task* is one prompt with a working environment; a *turn* is one LLM request and the tool calls in its reply. OSWorld and WebArena use their Verified splits, and MLE-bench uses its Low split. Turn limits follow each benchmark's own default (15 turns for OSWorld, 30 for WebArena, and 100 for MCP-Atlas and MLE-bench), except SWE-bench+ (harness default of 60) and BrowseComp+ (60 vs. 100; 1.7% of tasks reached it). Eight agents run concurrently; when one finishes, a filler task takes its slot so all eight remain busy during measurement.

**Table 1.** Workloads. In brackets: where the environment runs, if there is one. Environments run off the CPU cap.
{: #tab-workloads}

| Workload | Category | Tasks | Turns | Tools [environment] |
|---|---|---:|---:|---|
| BrowseComp+ [[17](#ref-17)] | Deep research | 64 | 60 | BM25 search server |
| MCP-Atlas [[15](#ref-15)] | Tool use | 64 | 100 | 23 MCP servers, mostly remote APIs [VM] |
| MLE-bench [[16](#ref-16)] | Data science | 19 | 100 | Shell; CPU training on Kaggle data |
| OSWorld [[28](#ref-28)] | Computer use | 64 | 15 | Python in a desktop [1 VM per agent] |
| SWE-bench+ [[14](#ref-14)] | Coding | 64 | 60 | Shell and tests in a sympy repository |
| WebArena [[30](#ref-30)] | Browsing | 64 | 30 | Playwright and Chromium [sites VM] |

**CPU cap and metrics.** A cgroup `cpuset` confines vLLM's host processes, the harnesses, and all tools to a set of cores; environments run on separate cores. *Busy cores* are CPU-seconds per second from cgroup accounting. *Throughput* in Q1 is vLLM's steady-state output tokens per second across all agents, excluding each run's first 45 s and last 30 s; in Q3 we report tasks per hour over a fixed task set. We split each task's wall time into five stages by hooking vLLM's streamed responses and the harness's tool calls: *prefill* (request path to first streamed chunk), *decode* (remaining output), *tool sleeps* (fixed waits built into tools), *tool execution* (all other tool time, including remote/environment waits), and *harness* (start-up, prompt building, reply parsing). Pipeline slots follow top-down analysis [[29](#ref-29)] on Zen 4's 6-wide dispatch in user mode only (the cluster does not expose kernel or uncore counters). Syscall counts come from `strace -f -c`, and on-CPU kernel time per call from an `LD_PRELOAD` timer reading the thread CPU clock around libc syscall wrappers. GPU energy integrates `nvidia-smi` board power at 1 Hz over each GPU's measured tasks (agreeing with NVML's energy counter within 0.4%); CPU and node power are not exposed on the cluster.

**Table 2.** Setting of each study. Within a study, every workload runs under the same configuration, except \*OSWorld, whose kernel study ran at 16 cores.
{: #tab-studies}

| Study | Cap | vLLM | Agents | Repeats | Runs |
|---|---:|---:|---:|---:|---:|
| Q1: Cores ([§4](#sec-q1)) | 1–32 | 1 (TP=4) | 8 | 3 / cap | 108 |
| Q2: Time, pipe ([§5.1](#sec-time)–[5.2](#sec-pipeline)) | 16 | 1 (TP=4) | 8 | 1 (MLE: 3) | 8 |
| Q2: Kernel ([§5.3](#sec-kernel)) | 32\* | 1 (TP=4) | 8 | 1 | 14 |
| Q3: Energy ([§6](#sec-energy)) | 32 | 4 (1/GPU) | 4–24 | 1–2 | 32 |

### 3.1 Comparing Workloads Fairly {#sec-fair}

**Held constant.** Node hardware, vLLM version, harness, agent count, CPU cap scope, and the model on five of six workloads.

**Normalized within each workload.** Throughput is reported as a share of the workload's own peak; task time as a share of each workload's mean task duration; pipeline and kernel breakdowns as shares of slots or kernel time; and energy and throughput in [§6](#sec-energy) relative to the same workload at one agent per GPU.

**Known differences.** (1) OSWorld's reasoning model decodes 661 tokens per request against 169 on average elsewhere, so we exclude it from the cross-workload average for vLLM's workers and report it separately. (2) Environments run off the CPU cap and are excluded from the node's busy-core counts. (3) Q2 sample sizes differ (16 to 655 tasks in [§5.1](#sec-time)); we report averages and repeats where relevant. (4) In [§6](#sec-energy), three workloads used Q1's batching flags while three used vLLM defaults; flags are fixed within each workload, so relative curves remain comparable while absolute kJ are not. (5) Lookup counts scale with task length, so [§5.3](#sec-kernel) compares cost per call and share of kernel time.

## 4. Q1: How Many Cores Do Agents Need? {#sec-q1}

**Hypothesis and test.** Because agents spend most of their time waiting for GPU decode and most tools are short single-threaded commands, we hypothesized that about one core per agent would reach near-peak throughput, and only compute-heavy tools such as ML training would need more. We capped vLLM, the harnesses, and all tools together at 1–32 cores for 8 agents on 4 GPUs, with 3 repeats per cap.

![(a) Throughput as a share of each workload's own peak; bands span 3 runs.]({{ "/assets/post5_002_q1_throughput.png" | relative_url }}){: #fig-q1}

(a) Throughput as a share of each workload's own peak; bands span 3 runs.

![(b) Busy cores under a 32-core cap (vLLM, harness, and tools).]({{ "/assets/post5_003_q1_cores.png" | relative_url }})

(b) Busy cores under a 32-core cap (vLLM, harness, and tools).

**Figure 2.** Core demand of 8 agents on 4 GPUs.

> **Finding 1.** Positive (5 of 6): 8 cores for 8 agents (2 per GPU) reach at least 93% of peak throughput in five of six workloads. Only ML training needs more.

[Figure 2a](#fig-q1) shows a sharp knee: averaged over the six workloads, throughput is 25% of peak at 1 core, 74% at 4, and 94% at 8; doubling to 16 cores adds only 4 percentage points. Across 11 BrowseComp+ runs at a single cap, throughput has a 2.8% standard deviation, so differences between 8, 16, and 32 cores lie near the noise floor (90% is a safe threshold; 95% is not). [Figure 2b](#fig-q1) explains the knee: at 32 cores, the harness and tools use only 1.5 cores on average in five workloads, and vLLM uses 2.6 cores (5.0 for OSWorld's vision model). MLE-bench is the outlier: each training process spawns one thread per visible core, keeping 21.0 tool cores (23.7 in total) busy on average at a 32-core cap. It reaches 83% of peak at 8 cores and 93% at 16, and its true peak may lie above 32.

**One combined ratio.** Because every Q1 sweep fixes 8 agents and 4 GPUs while varying only the CPU cap, “one core per agent” and “two cores per GPU” express the same underlying ratio on different denominators; separating agent-count from GPU-count scaling requires varying both independently. The Q3 runs ([§6](#sec-energy)) give partial evidence: on SWE-bench+, their shared 32-core pool was at most 40% busy with up to 24 agents, and shrinking it to 8 or 16 cores at 16 agents left GPU energy per task unchanged (one run each).

**Caveat on busy cores.** vLLM's 2.6 busy cores overstate its actual CPU requirement. Its engine process burns roughly one full core whenever any request is in flight (IPC ~2.9, ~40% kernel time) due to a shared-memory broadcast spin loop calling `sched_yield` for up to 1 s. On MLE-bench at 16 cores, when training scripts preempt vLLM's workers (increasing CPU wait by over 12×), inter-token latency does not degrade, staying at or below 11 ms per token—comparable to runs with quiet tools.

## 5. Q2: What Bottlenecks Task Execution? {#sec-q2}

Building on Q1, we run all task-time and pipeline experiments at 16 cores—the smallest cap at which all six workloads, MLE-bench included, reach ≥ 90% of peak—so core contention does not distort the breakdown.

### 5.1 Where Does Task Time Go? {#sec-time}

**Hypothesis and test.** Because each turn resends the conversation (prompts average 38k tokens with only 1.5k new on SWE-bench+ and MLE-bench), vLLM's prefix cache should skip most prefill, leaving decode as the dominant stage except where tools are compute-heavy. We hook vLLM streams and harness tool calls to split task wall time into five stages.

![Share of mean task time by stage at 16 cores. Each bar is normalized to its own workload; mean seconds per task are shown on the right for context.]({{ "/assets/post5_004_q2_time.png" | relative_url }}){: #fig-time}

**Figure 3.** Share of mean task time by stage at 16 cores. Each bar is normalized to its own workload; mean seconds per task are shown on the right for context.

> **Finding 2.** Positive (4 of 6): Decode dominates task time (59% on average) when tools are cheap; prefill is nearly free (7%).

[Figure 3](#fig-time) shows decode at 59% of task time on average on BrowseComp+, OSWorld, SWE-bench+, and WebArena, with GPUs at least 89% utilized. Prefill takes only 7% on average because 88% of prompt tokens hit vLLM's prefix cache (consistent with production agentic coding traces [[2](#ref-2)]), queueing lasts microseconds, and no requests are preempted. Slow LLM requests are long generations rather than slow serving (p95+ requests produce 12× more output tokens on average at similar per-token speed, and ~84% of OSWorld's decoded tokens are hidden reasoning).

**Tool execution vs. harness.** Tools take 37% of task time on average, whereas the harness itself takes 6% (at most 12%). Tool time leads only on MCP-Atlas (80% of it waiting on remote DuckDuckGo and Wikipedia APIs) and MLE-bench (CPU ML training). Elsewhere, much of tool time is waiting: OSWorld's fixed 3 s pause and model-inserted sleeps (28% of task time), web-server latency on WebArena, and calls that hit the harness's default 60 s tool timeout (up to 42% of tool time on four workloads; on MLE-bench, timing out kills only the shell process, leaving orphaned training children running). Because each agent is serial, a tool call never overlaps its own LLM request, but with 8 concurrent agents another agent's request is in flight during at least 93% of tool time ([Table 3](#tab-occupancy)). Tool calls therefore reduce the active batch size rather than leaving the GPU completely idle.

**Table 3.** Steady-state agent occupancy and tail latencies ([§5.1](#sec-time)).
{: #tab-occupancy}

|   | BCP | MCP | MLE | OSW | SWE | WA |
|---|---:|---:|---:|---:|---:|---:|
| Agents in a request | 5.6 | 2.7 | 3.4 | 5.2 | 5.9 | 5.1 |
| Agents in a tool call | 1.7 | 3.8 | 4.2 | 2.6 | 1.6 | 2.2 |
| Agents elsewhere | 0.7 | 1.5 | 0.5 | 0.2 | 0.5 | 0.7 |
| Time with no request | 2.1% | 6.8% | 4.2% | 0.1% | 2.6% | 1.4% |
| Tool time hidden | 96% | 93% | 93% | 100% | 100% | 98% |
| Request p50 (s) | 1.0 | 0.49 | 1.1 | 4.5 | 1.4 | 0.75 |
| Request p99 (s) | 8.8 | 3.7 | 20 | 84 | 13 | 6.8 |
| Tool call p50 (s) | 0.36 | 0.31 | 0.03 | 4.5 | 0.04 | 0.06 |
| Tool call p99 (s) | 4.2 | 28 | 60 | 60 | 6.5 | 5.0 |

BCP: BrowseComp+, MCP: MCP-Atlas, MLE: MLE-bench, OSW: OSWorld, SWE: SWE-bench+, WA: WebArena.

### 5.2 What Stalls the CPU Pipeline? {#sec-pipeline}

**Hypothesis and test.** Like scale-out server code [[20](#ref-20)], the harness, vLLM's scheduler, and many tools are Python running large frameworks, whereas ML training runs tight loops over data. We hypothesized that interpreted code is frontend-bound on instruction fetch and ML training is backend-bound on memory. We collected Zen 4 user-mode top-down counters for vLLM, the harness, and each workload's tools.

![User-mode pipeline slots by top-down category, each row normalized to 100%. Rows above the dashed line run in every workload and are averaged over the number of workloads in brackets (vLLM's workers exclude OSWorld's different model); rows below appear in one workload each (MCP-Atlas is omitted because its tools wait on remote APIs and burn only 0.02 host cores).]({{ "/assets/post5_005_q2_pipeline.png" | relative_url }}){: #fig-pipeline}

**Figure 4.** User-mode pipeline slots by top-down category, each row normalized to 100%. Rows above the dashed line run in every workload and are averaged over the number of workloads in brackets (vLLM's workers exclude OSWorld's different model); rows below appear in one workload each (MCP-Atlas is omitted because its tools wait on remote APIs and burn only 0.02 host cores).

> **Finding 3.** Positive: Interpreted Python code stalls 44% of slots in the frontend on average; ML training stalls 83% in the backend.

[Figure 4](#fig-pipeline) reveals three distinct execution profiles:

- *Interpreted code* (vLLM's engine and workers, the harness, and SWE-bench+'s test runs) loses 44% of slots in the frontend on average, suffering at least 48 op-cache misses per thousand instructions (vs. at most 20 in VM guests).
- *Browsers, VM guests, and the search server* are primarily memory-bound (34% of slots on average); the native-code search server streams through documents with only 14% frontend stalls.
- *ML training* is heavily backend-bound at an IPC of 0.46: 50% of slots stall on memory and 33% on execution units (mainly OpenMP threads spinning at barriers when 16 threads share 16 cores). It is the only component with substantial DRAM traffic (≥ 9.5 GB/s vs. ≤ 1.0 GB/s elsewhere).

No component retires more than half its slots, and bad speculation averages 5%.

**Negative side studies: cache contention and cold starts.** Before settling on Q1–Q3, we tested two interference hypotheses; both effects were real but too small to matter: (1) *L3 cache eviction:* regardless of how tools are placed across cores, vLLM refills its L2 from L3 or DRAM fewer than 0.2 times per thousand instructions, indicating tools do not evict vLLM's working set. (2) *Cold CPU after waits:* inserting random 0, 1, 5, or 30 s waits before shell calls increases cycles by 11% on short calls (&lt;100 ms) after a 30 s wait (*p* ≈ 0.005), but the penalty plateaus beyond 2 s and such short calls account for only ~1% of tool cycles.

### 5.3 What Fills the Agents' Kernel Time? {#sec-kernel}

**Hypothesis and test.** Kernel time accounts for up to 28% of the agents' own CPU time (up to 44% including the workload runner and samplers). Because agents repeatedly spawn short-lived processes and Python interpreters, we hypothesized that file-metadata lookups (`newfstatat` and `openat`) dominate agents' kernel time. We counted syscalls with `strace` and timed on-CPU kernel duration with an `LD_PRELOAD` syscall timer.

**Table 4.** File lookups normalized within each workload. Cost is on-CPU kernel time per call.
{: #tab-lookups}

|   | BCP | MCP | MLE | OSW | SWE | WA |
|---|---:|---:|---:|---:|---:|---:|
| `newfstatat` (µs) | 12 | 15 | 8.8 | 15 | 9.5 | – |
| `openat` (µs) | 37 | 39 | 35 | 35 | 31 | 30 |
| Share of timed kernel | 51% | 61% | 12% | 44% | 35% | 14% |
| Share of all kernel | 27% | 43% | 6% | 30% | 19% | 9% |
| &emsp;projected, local disk | 10% | 19% | 2% | 12% | 7% | 3% |
| Share of agents' CPU | 3.5% | 12% | 0.2% | 6.3% | 3.2% | 2.3% |
| Top issuer | harness | harness | scripts | harness | harness | Chrome |

BCP: BrowseComp+, MCP: MCP-Atlas, MLE: MLE-bench, OSW: OSWorld, SWE: SWE-bench+, WA: WebArena.

> **Finding 4.** Positive: File lookups take up to 43% of agents' kernel time (up to 84k checks per task, at 12 µs per `stat` and 35 µs per `open` on average), but at most 12% of their total CPU time.

[Table 4](#tab-lookups) shows two regimes. Where the harness accounts for most kernel time (BrowseComp+, MCP-Atlas, OSWorld, SWE-bench+), file lookups represent 30% of all kernel time on average, and at least 10% of `stat` calls target non-existent paths. On WebArena, kernel time is dominated by inter-process wake-ups in Chromium (`epoll`, `futex`, `sendto`); on MLE-bench, 50% of timed kernel time is `sched_yield` from spinning thread pools. Because the harness and its packages live on GPFS (where cached `stat` and open+close calls are ~3.2× slower than on local disk), GPFS inflates these numbers; scaling lookup times down by 3.2× still leaves lookups at 12% of kernel time on average in the four harness-dominated workloads.

### 5.4 What in the Harness Triggers File Lookups? {#sec-harness}

**Hypothesis and test.** On four workloads, the harness itself issues at least 77% of all file lookups. Because Kimi-Code stores session logs, context files, skills, and configuration on disk, we hypothesized that ongoing agent state management drives these lookups on every turn. We traced every lookup with its path across BrowseComp+ and MCP-Atlas (105 harness processes).

**Table 5.** Harness file lookups per task by path category (BrowseComp+ and MCP-Atlas, 105 harness processes).
{: #tab-harness-lookups}

| Path category | Lookups / task | Share |
|---|---:|---:|
| Python imports at start-up | 15.5k | 95% |
| Session & context files | 0.5k | 3% |
| Workspace, skills, config | 0.3k | 2% |

> **Finding 5.** Negative: 95% of harness lookups are Python imports at start-up, not ongoing state management.

[Table 5](#tab-harness-lookups) refutes the state-management hypothesis: 95% of harness lookups (15.5k per task) are Python probing its search path during interpreter start-up, and import lookups cease after a process's first 30 s. Only 3% (0.5k) touch session and context files during the run, and 2% (0.3k) touch workspace, skills, or configuration. Because the cost stems from cold interpreter start-up, reusing warm tool processes would eliminate it.

## 6. Q3: How Can We Lower Energy per Task? {#sec-energy}

**Hypothesis and test.** A GPU draws substantial idle power (~66 W on an H100), and batching raises arithmetic intensity [[18](#ref-18), [19](#ref-19)]. We hypothesized that running more agents per GPU would reduce energy per task by amortizing static power until the KV cache fills, at which point context eviction and re-prefill would drive energy back up. To isolate per-GPU batching and KV-cache capacity without cross-GPU tensor-parallel overhead, we ran four independent `TP=1` vLLM servers (one per GPU) with 1, 2, 4, and 6 agents each (16 tasks per GPU) on a shared 32-core pool, measuring board power via `nvidia-smi`.

![GPU energy per task (left) and tasks per hour (right), relative to each workload at one agent per GPU. Bands span two runs for SWE-bench+ and MLE-bench; the other four workloads ran once per point.]({{ "/assets/post5_006_q3_energy.png" | relative_url }}){: #fig-energy}

**Figure 5.** GPU energy per task (left) and tasks per hour (right), relative to each workload at one agent per GPU. Bands span two runs for SWE-bench+ and MLE-bench; the other four workloads ran once per point.

![Share of GPU energy by phase (prefill, decode, and no request in flight) at 1, 4, and 6 agents per GPU (§6).]({{ "/assets/post5_007_q3_phase.png" | relative_url }}){: #fig-phase}

**Figure 6.** Share of GPU energy by phase (prefill, decode, and no request in flight) at 1, 4, and 6 agents per GPU ([§6](#sec-energy)).

> **Finding 6.** Positive (GPU power only): GPU energy per task falls by 40% on average (up to 63%) from 1 to 4 agents per GPU and is lowest near KV-cache capacity.

[Figure 5](#fig-energy) shows energy per task dropping across all six workloads up to 4 agents per GPU, by 40% on average: least on WebArena (18%) and most on OSWorld (63%). Two effects drive the drop. First, more agents keep a request in flight while others run tools: averaged over the six workloads, the share of GPU energy spent with no request in flight halves from 20% at 1 agent per GPU to 10% at 4 ([Figure 6](#fig-phase) shows three of them). Second, more tasks amortize the GPU's static power: power at 0% utilization, multiplied by run time, falls from 30% of GPU energy at 1 agent per GPU to 21% at 4.

Past 4 agents per GPU, workloads diverge. On SWE-bench+ (+32%) and WebArena (+20%), energy per task rises and throughput drops. On SWE-bench+, 33k-token contexts saturate the KV cache: prefill's share of GPU energy jumps from 17% to 40% (3.6× more prefill energy per task) while decode energy remains flat, reflecting re-prefills of evicted contexts—the same pressure motivating agent-aware KV-cache retention and restoration [[8](#ref-8), [9](#ref-9), [10](#ref-10), [11](#ref-11), [12](#ref-12)]. Energy continues falling on OSWorld (−26%) and MCP-Atlas (−8%), and changes little on BrowseComp+ (+7%) and MLE-bench (−2%). At 8 agents per GPU, three workloads failed due to full KV caches or dropped requests. Because GPU power grows much more slowly than throughput, the lowest-energy load coincides with the highest-throughput load in five workloads (4 agents/GPU for WebArena and SWE-bench+; 6 agents/GPU for MCP-Atlas, MLE-bench, and OSWorld); on BrowseComp+, 4 agents/GPU achieves the lowest energy while 6 agents/GPU has 1.4% higher throughput. Unmeasured CPU and node power add a roughly constant term per second, which further favors higher throughput.

## 7. Summary, Implications, and Future Work {#sec-implications}

[Table 6](#tab-summary) summarizes our hypotheses and verdicts across Q1–Q3. Together, they yield concrete guidelines for agent rack design and a set of open systems problems.

**Table 6.** Summary of hypotheses and verdicts across Q1–Q3.
{: #tab-summary}

| Study | Hypothesis | Verdict |
|---|---|---|
| Q1 · Cores | ~1 core/agent reaches near-peak throughput | Positive (5 of 6) |
| Q2 · GPU time | Decode, not prefill, dominates task time | Positive (4 of 6) |
| Q2 · CPU time | Tools take far more time than the harness | Positive (6 of 6) |
| Q2 · Pipeline | Python is frontend-bound; ML is backend-bound | Positive |
| Q2 · Kernel | File lookups take a major share of kernel time | Positive (up to 43%) |
| Q2 · Harness | State management drives harness lookups | Negative (95% imports) |
| Q3 · Energy | Energy/task falls until KV cache fills | Positive (GPU only) |

**Design implications for agent racks.**

1. *Provision 2 cores per GPU* for general agentic serving (1 core per agent at 2 agents/GPU), far below a DGX H100's 14 cores/GPU.
2. *Add a shared pool of spare cores* for rare compute-heavy tools (ML training or simulations) rather than over-provisioning every node.
3. *Pack agents up to KV-cache capacity* to amortize GPU static power and minimize energy per task.
4. *Prioritize CPU frontend capacity:* interpreted harness and tool code stalls on op-cache misses, favoring CPUs with larger L1i/op-caches and PGO/BOLT code layout.
5. *Reuse warm tool processes* to eliminate repeated Python start-up imports and their file lookups.
6. *Handle file lookups in user space* to cut kernel overhead on metadata checks.

**Future work.** Our characterization points to several open systems questions:

- *Elastic CPU pools:* Can a rack-shared, elastic CPU pool (e.g., Agora-style role pooling [[1](#ref-1)]) serve rare CPU-heavy agents with fewer total cores than fixed per-node allocations?
- *Faster decode:* How does the cores-per-GPU ratio shift when decode accelerates via FP4, speculative decoding, or newer GPUs?
- *Code-layout optimization:* How much IPC and core count can BOLT and PGO recover for frontend-bound Python harnesses and tools?
- *Warm process forking & user-space lookups:* Can tool calls fork from warm template processes, and can a user-space metadata index serve lookups without entering the kernel?
- *Cheaper wakeups:* Can user-level interrupts replace `epoll`, `futex`, and `sched_yield` in browser and multi-process agents?
- *Inference-aware sandbox memory:* Can idle sandboxes be paged/compressed during GPU decode and prefetched before tool execution [[1](#ref-1)], and can co-located sandboxes securely share identical memory or enforce tool-aligned OS limits [[7](#ref-7)]?
- *Node-level energy & NIC offload:* Where is full-node (CPU+GPU) energy per task minimized, can KV-aware schedulers [[8](#ref-8), [9](#ref-9), [10](#ref-10)] find it online, and can sandbox network rules be offloaded to programmable NICs?

## 8. Related Work {#sec-related}

**LLM serving, KV management, and energy.** vLLM [[23](#ref-23)] and Splitwise [[25](#ref-25)] optimize GPU serving for independent requests. For agents, prefix caching makes prefill nearly free while tool calls empty batch slots, and KV-cache saturation triggers expensive re-prefills; recent systems address this via tool-aware KV TTLs [[8](#ref-8)], online transition prefetching [[9](#ref-9)], step-graph eviction [[10](#ref-10)], declarative cache directives [[11](#ref-11)], and parallel KV restoration [[12](#ref-12)]. Others examine CPU–GPU coupling [[4](#ref-4), [13](#ref-13)] for host launch and KV-offload trade-offs. Inference power studies [[18](#ref-18), [19](#ref-19)] measure energy per token or request and Murakkab [[5](#ref-5)] optimizes workflow-level cost and energy; we measure GPU energy per agentic task across load and show its optimum lies near KV-cache capacity.

**Agentic and datacenter characterization.** SWE-bench [[21](#ref-21)], WebArena [[30](#ref-30)], and OSWorld [[28](#ref-28)] evaluate task accuracy, while Kim et al. [[22](#ref-22)] characterize agent GPU cost and test-time scaling. Concurrent characterizations examine production Copilot traces [[2](#ref-2)], multi-application latency and sandbox memory in AgentSysBench [[6](#ref-6)], OS resource spikes in AgentCgroup [[7](#ref-7)], CPU-centric concurrency/admission control [[3](#ref-3)], and role-pooled architectures in Agora [[1](#ref-1)]. We complement them with a controlled six-category comparison under one harness and unified CPU cap, paired with Zen 4 top-down microarchitectural attribution and syscall/path-level kernel profiling. Scale-out services are also frontend-bound [[20](#ref-20)]; agentic Python code exhibits similar frontend pressure, while its kernel time is dominated by start-up file lookups, motivating warm process reuse.

## 9. Limitations {#sec-threats}

**One node, one harness, two models.** Other harnesses may spawn fewer interpreters. Our main model activates only 3B parameters per token and decodes quickly, so agents return to the CPU often; larger or slower-decoding models stretch the time between tool calls, which makes our cores-per-GPU numbers conservative for them. Faster GPUs, quantization, or speculative decoding would instead increase CPU demand per GPU.

**Measurement limits.** Performance counters cover user mode only, and energy measurements cover GPU board power only (RAPL/node power is not exposed on our compute cluster). Kernel costs are partly inflated by GPFS, though local-disk scaling still leaves lookups at 12% of kernel time on average.

**Workload fidelity and sample size.** MLE-bench runs for 2 h on CPUs without a per-agent GPU; OSWorld's benchmark-default 15-turn cap ends most tasks early; tasks are not graded for accuracy. Q2 uses 16–19 tasks on SWE-bench+ and MLE-bench (MLE-bench repeated 3× with consistent findings), and Q3 uses single runs for four workloads.

## 10. Conclusion

PolyRack-LLM characterizes the CPU side of cloud agentic workloads across six task categories. Most agentic workloads need only about 1 core per agent (2 per GPU), far fewer cores than current GPU servers provision, with a shared pool needed only for compute-heavy tools like ML training. Task time is dominated by GPU decode, Python execution stalls in the CPU frontend, file lookups take up to 43% of agents' kernel time due to start-up Python imports, and GPU energy per task is minimized by packing agents up to KV-cache capacity.

## References

1. {: #ref-1}Architectural Implications of Agentic AI Workflows (Agora). [arXiv:2608.04458](https://arxiv.org/abs/2608.04458), 2026.
2. {: #ref-2}Agentic Coding in the Wild: Characterizing GitHub Copilot Traces at Production Scale. [arXiv:2608.00101](https://arxiv.org/abs/2608.00101), 2026.
3. {: #ref-3}Towards Understanding, Analyzing, and Optimizing Agentic AI Execution: A CPU-Centric Perspective. [arXiv:2511.00739](https://arxiv.org/abs/2511.00739), 2025.
4. {: #ref-4}Characterizing and Optimizing LLM Inference Workloads on CPU-GPU Coupled Architectures. [arXiv:2504.11750](https://arxiv.org/abs/2504.11750), 2025.
5. {: #ref-5}Murakkab: Resource-Efficient Agentic Workflow Orchestration in Cloud Platforms. [arXiv:2508.18298](https://arxiv.org/abs/2508.18298), 2025.
6. {: #ref-6}From LLM Inference to Agentic Workloads: Characterization and Implications for Serving Systems. [arXiv:2608.15127](https://arxiv.org/abs/2608.15127), 2026.
7. {: #ref-7}AgentCgroup: Understanding and Controlling OS Resources of AI Agents. [arXiv:2602.09345](https://arxiv.org/abs/2602.09345), 2026.
8. {: #ref-8}Continuum: Efficient and Robust Multi-Turn LLM Agent Scheduling with KV Cache Time-to-Live. In *ICLR*, 2026. [arXiv:2511.02230](https://arxiv.org/abs/2511.02230).
9. {: #ref-9}Learning Agent Execution for KV-Cache Management in Agentic Serving (CacheScout). [arXiv:2608.14624](https://arxiv.org/abs/2608.14624), 2026.
10. {: #ref-10}KVFlow: Efficient Prefix Caching for Accelerating LLM-Based Multi-Agent Workflows. In *NeurIPS*, 2025. [arXiv:2507.07400](https://arxiv.org/abs/2507.07400).
11. {: #ref-11}Leyline: KV Cache Directives for Agentic Inference. [arXiv:2606.01065](https://arxiv.org/abs/2606.01065), 2026.
12. {: #ref-12}CacheFlow: Efficient LLM Serving via Automated 3D-Parallel KV Cache Restoration. [arXiv:2604.25080](https://arxiv.org/abs/2604.25080), 2026.
13. {: #ref-13}Oneiros: KV Cache Optimization through Parameter Remapping for Multi-tenant LLM Serving. [arXiv:2507.11507](https://arxiv.org/abs/2507.11507), 2025.
14. {: #ref-14}R. Aleithan et al. SWE-Bench+: Enhanced coding benchmark for LLMs. [arXiv:2410.06992](https://arxiv.org/abs/2410.06992), 2024.
15. {: #ref-15}C. Bandi et al. MCP-Atlas: A large-scale benchmark for tool-use competency with real MCP servers. [arXiv:2602.00933](https://arxiv.org/abs/2602.00933), 2026.
16. {: #ref-16}J. S. Chan et al. MLE-bench: Evaluating machine learning agents on machine learning engineering. [arXiv:2410.07095](https://arxiv.org/abs/2410.07095), 2024.
17. {: #ref-17}Z. Chen et al. BrowseComp-Plus: A more fair and transparent evaluation benchmark of deep-research agent. [arXiv:2508.06600](https://arxiv.org/abs/2508.06600), 2025.
18. {: #ref-18}J.-W. Chung et al. The ML.ENERGY Benchmark: Toward automated inference energy measurement and optimization. In *NeurIPS Datasets and Benchmarks*, 2025.
19. {: #ref-19}J.-W. Chung et al. Where do the joules go? Diagnosing inference energy consumption. [arXiv:2601.22076](https://arxiv.org/abs/2601.22076), 2026.
20. {: #ref-20}M. Ferdman et al. Clearing the clouds: A study of emerging scale-out workloads on modern hardware. In *ASPLOS*, 2012.
21. {: #ref-21}C. E. Jimenez et al. SWE-bench: Can language models resolve real-world GitHub issues? In *ICLR*, 2024.
22. {: #ref-22}J. Kim et al. The cost of dynamic reasoning: Demystifying AI agents and test-time scaling from an AI infrastructure perspective. In *HPCA*, 2026. [arXiv:2506.04301](https://arxiv.org/abs/2506.04301).
23. {: #ref-23}W. Kwon et al. Efficient memory management for large language model serving with PagedAttention. In *SOSP*, 2023.
24. {: #ref-24}Moonshot AI. Kimi CLI (`kimi-cli`), 2025.
25. {: #ref-25}P. Patel et al. Splitwise: Efficient generative LLM inference using phase splitting. In *ISCA*, 2024.
26. {: #ref-26}Qwen Team. Qwen3 technical report. [arXiv:2505.09388](https://arxiv.org/abs/2505.09388), 2025.
27. {: #ref-27}Qwen Team. Qwen3.8-27B model card. <https://huggingface.co/Qwen/Qwen3.8-27B>, 2026.
28. {: #ref-28}T. Xie et al. OSWorld: Benchmarking multimodal agents for open-ended tasks in real computer environments. In *NeurIPS Datasets and Benchmarks*, 2024.
29. {: #ref-29}A. Yasin. A top-down method for performance analysis and counters architecture. In *ISPASS*, 2014.
30. {: #ref-30}S. Zhou et al. WebArena: A realistic web environment for building autonomous agents. In *ICLR*, 2024.

[View the original paper (PDF)]({{ "/assets/polyrack-llm-paper.pdf" | relative_url }}){: .btn .btn-primary target="_blank" rel="noopener"}
