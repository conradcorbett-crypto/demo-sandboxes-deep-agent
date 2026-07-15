# LangSmith Sandboxes + Deep Agent Demo

Notebook demo showing how to use [LangSmith Sandboxes](https://docs.langchain.com/langsmith/sandboxes) with [Deep Agents](https://docs.langchain.com/oss/python/deepagents/sandboxes) (`create_deep_agent` + `LangSmithSandbox`).

The agent loop runs on your machine; filesystem and `execute` tools run inside an isolated LangSmith sandbox (sandbox-as-tool).

## Prerequisites

- Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- A LangSmith account with Sandboxes available ([US/EU/APAC/AWS GA](https://docs.langchain.com/langsmith/sandboxes))
- `LANGSMITH_API_KEY` and `ANTHROPIC_API_KEY`

**Billing note:** sandboxes consume resources until deleted. Each notebook cleans up in a final cell — always run it.

## Setup

```bash
cd demo-sandboxes-deep-agent
uv sync
cp .env.example .env
# Edit .env with your API keys
```

Register the project kernel (once):

```bash
uv run python -m ipykernel install --user --name=langsmith-sandboxes-demo
```

Open notebooks with Jupyter Lab:

```bash
uv run jupyter lab notebooks/
```

## Notebooks

| Notebook | What it covers |
|----------|----------------|
| [`notebooks/01_sandbox_basics.ipynb`](notebooks/01_sandbox_basics.ipynb) | `SandboxClient`, run commands, write/read files, cleanup |
| [`notebooks/02_deep_agent_sandbox.ipynb`](notebooks/02_deep_agent_sandbox.ipynb) | Seed a sandbox, wrap with `LangSmithSandbox`, run `create_deep_agent` |
| [`notebooks/03_snapshot_deep_agent.ipynb`](notebooks/03_snapshot_deep_agent.ipynb) | Capture a snapshot, boot from it, run `create_deep_agent` on a warm start |

Start with **01**, then **02**, then **03**.

## Traces

With `LANGSMITH_TRACING=true`, open the project in [LangSmith](https://smith.langchain.com) after notebooks 02/03 to see planning, filesystem, and `execute` tool calls against the sandbox.

## Docs

- [LangSmith Sandboxes](https://docs.langchain.com/langsmith/sandboxes)
- [Sandbox snapshots](https://docs.langchain.com/langsmith/sandbox-snapshots)
- [Sandbox SDK](https://docs.langchain.com/langsmith/sandbox-sdk)
- [Deep Agents sandboxes](https://docs.langchain.com/oss/python/deepagents/sandboxes)
