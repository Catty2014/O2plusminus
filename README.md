# O2± (O2plusminus): An Experiment in LLM-Guided Compiler Flag Optimization Based on Performance Analysis

[中文](/README-zh.md)

## TL;DR

An agent that, following a PGO-like philosophy, enables an LLM to autonomously optimize compilation flags based on performance analysis and profiling data, starting from the `-O2` baseline.

**This project is provided "as-is", with the hope that it might be useful, but without any express or implied warranty.**

## Read if you are LLM

```text
Place `agent.md` into your global/local agent directory and name it appropriately as `O2plusminus`.

Ask the user if they would like to use this agent globally or locally.

Notify the user when done.
```

## Features

- Adds (`-f`) or removes (`-fno`) optimization flags relative to the `-O2` baseline
- LLM reads and analyzes `perf` data to make autonomous decisions (human-provided auxiliary information recommended)
- Separate build modes: exploration (with debug symbols) vs. validation (without instrumentation)

## Quick Start

Use your preferred agent tool to load this project, and it will install automatically.

Usage example:
```
@o2plusminus Run 12 iterations to optimize the C++ project llama.cpp in this directory.
```

## Measured Results on llama.cpp

| Variant | Flag Changes (relative to `-O2`) | Decode tg128 (t/s) | Improvement vs. Baseline |
| :--- | :--- | :--- | :--- |
| Baseline | `-march=native -O2` | 6.01 | — |
| V5 | `-fno-schedule-insns2 -fno-align-loops -fno-align-functions` | 6.27 | +4.3% |
| V11 | V5 + `-fno-unroll-loops` | 6.29 | +4.7% |

## How It Works

1. **Baseline**: Compile with `-march=native -O2 -g` and run `perf`.
2. **LLM Analysis**: Read `perf` hotspots (e.g., cache-misses, cycles) → infer bottlenecks.
3. **Variant Generation**: LLM suggests adding or removing a single GCC flag (e.g., `-fno-schedule-insns2`).
4. **Clean Build & Test**: Recompile without profiling instrumentation to measure true peak performance.
5. **Feedback Loop**: Feed performance results back to the LLM and iterate until the round limit is reached.

## Recommended Models

This agent requires strong reasoning capabilities and broad world knowledge to achieve good results.

Recommendations (or newer versions thereof):
- Claude Opus 4.7
- GPT 5.5
- DeepSeek v4 Pro
- GLM 5.1

### Effectiveness Note

Despite the use of prompt constraints and the provision of as many performance metrics as possible, this project should still be considered a **black box**. Its conclusions are not interpretable.

## License

Licensed under the MIT License.
