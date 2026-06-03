---
title: Trajectory Saving and Training Data Generation
created: 2026-04-07
updated: 2026-05-18
type: concept
tags: [architecture, data-generation, training, trajectory, batch-runner]
sources: [agent/trajectory.py, batch_runner.py, toolset_distributions.py, run_agent.py]
---

# Trajectory Saving and Training Data Generation

## What Problem Does This System Solve

The Hermes repository ships with a built-in **training-data production infrastructure** (disabled by default; must be explicitly enabled). The core idea: have the Agent actually execute tasks, save the conversation process (including tool calls and reasoning) in a standard format, and feed it to Nous Research for training the next generation of tool-calling models. Day-to-day usage does not touch this functionality at all.

```
Batch task dataset (JSONL)
    ↓ batch_runner.py (multi-process parallel execution)
AIAgent actually executes each task
    ↓ save_trajectories=True
Conversation trajectory format conversion (ShareGPT format)
    ↓ trajectory.py
JSONL training data
```

> **Important change (2026-05-15)**: in commit `5af672c` ("chore: remove Atropos RL environments and tinker-atropos integration", #26106) the repository **completely removed the RL reinforcement-learning infrastructure**. What was deleted includes: the entire `environments/` directory (43 files, including `hermes_base_env.py`, `agent_loop.py`, the various `tool_call_parsers/`, and the benchmark environments), `rl_cli.py`, `tools/rl_training_tool.py` (all 10 `rl_*` tools), the `tinker-atropos` git submodule, and the `rl` / `yc-bench` extras in `pyproject.toml`. As a result, this system **currently only retains SFT data generation** (trajectory saving + batch runner) and no longer includes RL training environments.

## What Scenarios Use It

| Scenario | Description |
|------|------|
| **Nous Research internal** | Batch-generate tool-calling training data to iterate on the Hermes model series |
| **Model fine-tuning** | When you want to train your own tool-calling model, use batch_runner to generate high-quality SFT data |
| **One-off debugging** | `--save_trajectories` saves a single conversation trajectory, convenient for analyzing Agent behavior |
| **Everyday use** | Disabled by default (`save_trajectories=False`); does not affect normal conversations |

> The RL reinforcement-learning environments were once wired into the Tinker-Atropos framework via `environments/`, but that path has been removed in #26106 and is no longer available.

## Trajectory Saving (trajectory.py)

When `save_trajectories=True`, a save happens automatically at the end of each conversation.

`agent/trajectory.py` (56 lines) retains only **static helper functions and file-writing logic**:

- `convert_scratchpad_to_think()` — converts `<REASONING_SCRATCHPAD>` tags into `<think>`
- `has_incomplete_scratchpad()` — detects unclosed scratchpad tags
- `save_trajectory()` — appends a ShareGPT-format trajectory record to a JSONL file

The main format-conversion logic, `_convert_to_trajectory_format()`, is still kept as a method of `AIAgent` (because `batch_runner.py` calls `agent._convert_to_trajectory_format()` directly).

**Trigger location**: the `_save_trajectory()` method in `run_agent.py` (`run_agent.py:4954`), called when `run_conversation()` ends (`run_agent.py:15552`), which internally delegates to `trajectory.save_trajectory()`.

**Output format**: ShareGPT-format JSONL, where each record contains:

```json
{
  "conversations": [
    {"from": "system", "value": "You are a function calling AI model..."},
    {"from": "human", "value": "User question"},
    {"from": "gpt", "value": "<think>\nReasoning process\n</think>\n<tool_call>\n{...}\n</tool_call>"},
    {"from": "tool", "value": "<tool_response>\n{...}\n</tool_response>"},
    {"from": "gpt", "value": "<think>\n...\n</think>\nFinal answer"}
  ],
  "timestamp": "2026-05-15T...",
  "model": "qwen3.6-plus",
  "completed": true
}
```

**Output files**:
- Successful conversations → `trajectory_samples.jsonl`
- Failed conversations → `failed_trajectories.jsonl`

### Format Conversion Details

`_convert_to_trajectory_format()` (`run_agent.py:4785`) is responsible for converting the internal OpenAI format into the training format:

| Conversion rule | Description |
|----------|------|
| `role: assistant` → `from: gpt` | Role mapping |
| `role: user` → `from: human` | Role mapping |
| `role: tool` → `from: tool` | Tool results wrapped in `<tool_response>` XML |
| reasoning field → `<think>` tag | Native chain-of-thought preserved |
| `<REASONING_SCRATCHPAD>` → `<think>` | Non-native reasoning is also normalized to the same format |
| No reasoning content → empty `<think></think>` | Guarantees consistent format for every gpt turn, convenient for training |
| tool_calls → `<tool_call>` XML | Tool calls wrapped in XML |

## Batch Runner (batch_runner.py)

The core component for large-scale data generation, 1302 lines.

**Usage**:

```bash
# Basic usage: batch-execute from a dataset
python batch_runner.py --dataset_file=data.jsonl --batch_size=10 --run_name=my_run

# Resume an interrupted run
python batch_runner.py --dataset_file=data.jsonl --batch_size=10 --run_name=my_run --resume

# Specify a toolset distribution
python batch_runner.py --dataset_file=data.jsonl --batch_size=10 --run_name=my_run --distribution=image_gen
```

**Key features**:

| Feature | Implementation |
|------|------|
| Parallel execution | `multiprocessing.Pool` (not a thread pool); true multi-process |
| Resume from checkpoint | Checkpoint mechanism; can resume with `--resume` after an interruption |
| Toolset sampling | Randomly selects toolsets by probability distribution via `toolset_distributions.py` |
| Automatic trajectory saving | Each subtask uses `save_trajectories=True`, `skip_context_files=True` |
| Tool statistics | Aggregates tool-usage statistics across all batches |
| HuggingFace compatibility | Output JSONL schema is normalized and can be uploaded directly to HF datasets |

### Toolset Distributions (toolset_distributions.py)

Controls which tool combinations are enabled during data generation and their occurrence probabilities (364 lines):

```python
DISTRIBUTIONS = {
    "default": {...},        # all tools 100%
    "image_gen": {...},      # emphasizes image-generation tools
    "web_research": {...},   # emphasizes web-search tools
    ...
}
```

This makes it possible to generate training data targeted at specific tool combinations.

### Data-Generation Configuration Examples

The `datagen-config-examples/` directory provides ready-made configs:

```
trajectory_compression.yaml    # Trajectory-compression config
web_research.yaml              # Web-research task config
run_browser_tasks.sh           # Browser-task batch script
example_browser_tasks.jsonl    # Browser-task dataset example
```

## Do Ordinary Users Need to Care

**Generally not.** This whole system is disabled by default, and everyday chatting is entirely unaffected.

If you want to use it:

```bash
# Save a trajectory for a single conversation (for debugging)
python run_agent.py --save_trajectories --query="your question"

# Batch-generate training data (for model training)
python batch_runner.py --dataset_file=your_tasks.jsonl --batch_size=10 --run_name=run1
```

## Related Pages

- [[agent-loop-and-prompt-assembly]] — the `save_trajectories` parameter and the `_convert_to_trajectory_format()` method
- [[multi-agent-architecture]] — Batch Runner as a large-scale batch-processing engine
- [[context-compressor-architecture]] — compressed trajectory data is more compact

## Related Files

- `agent/trajectory.py` — trajectory file-writing and format-conversion helper functions
- `run_agent.py:2193-2371` — `_convert_to_trajectory_format()` + `_save_trajectory()`
- `batch_runner.py` — batch runner (1287 lines)
- `toolset_distributions.py` — toolset probability-distribution definitions
- `datagen-config-examples/` — data-generation configuration examples
