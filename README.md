# Zz — AI agent tooling × security research

Taiwan-based developer working where **AI coding agents** meet **reverse engineering and security**. I build tools that make invisible costs visible, and I study how agents interact with the systems they touch — MCP servers, tool schemas, and the binaries underneath. One rule for both: measure first, believe numbers only after they survive adversarial review.

## Featured

### [tokflame](https://github.com/zz0813/tokflame)
Cold-start flamegraph for AI coding agents. Your repo charges every agent a context tax before you type a word — MCP tool schemas, rule files, skills. tokflame profiles that cost per agent (Claude Code, Codex, Cursor, Gemini CLI, OpenCode), shows what you can reclaim, and gates it in CI. 100% local, zero dependencies, zero telemetry.

```bash
uvx --from git+https://github.com/zz0813/tokflame tokflame --demo
```

### [ai-video-code-skills](https://github.com/zz0813/ai-video-code-skills)
Agent skill for making videos with code: choose from 56 verified open-source tools, reverse-engineer reference videos, and produce code-only videos.

## What I work on

- **Agent tooling** — MCP, skills, context budgets, prompt-cache economics
- **Reverse engineering & security** — Ghidra / IDA Pro / Frida workflows, agent-assisted analysis via MCP (GhidraMCP, ida-pro-mcp), Android internals
- **Quant research** — Taiwan stocks, TX futures and options; pre-registered hypotheses, cost-aware backtests, no strategy called "passing" without cross-review

## Stack

Python · TypeScript · Docker · MCP · Ghidra · Frida

---

*Measure first. Believe numbers only after they survive review.*
