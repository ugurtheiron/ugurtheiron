# Hi, I'm Uğur Özdemir

I build LLM-powered tools, agent tooling and a low-level network experiment.
My public repositories are written in Python, JavaScript and C.

## What I work with

- **Python:** LangChain agents, Pydantic-validated LLM output, local models with Ollama, an offline pytest suite run in CI
- **Agent tooling:** multi-agent teams packaged as installable Claude Code plugins, with a validated catalogue of skills, subagents, hooks and MCP server entries
- **C and DPDK:** user-space packet polling and CPU-cycle timestamping
- **Habits:** on the featured repositories below: CI, MIT license, security policy, Dependabot, and READMEs that say what is not finished

## Featured projects

### [SMT agent library](https://github.com/ugurtheiron/SMT-Claude-Agents-public)

A curated, English/Turkish catalogue of 600+ Claude Code skills, subagents, commands, hooks and MCP server entries, seeded from [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) (MIT). My additions: 10 multi-agent teams published as installable plugins, the Turkish metadata, and the validation and plugin build scripts.
A validation workflow checks frontmatter, ids, English/Turkish parity and that the generated plugins match their team definitions.

### [icebreaker-agent](https://github.com/ugurtheiron/icebreaker-agent)

A small LangChain project that started from Eden Marco's LangChain course: a ReAct agent that finds a LinkedIn profile URL, a chain that writes a summary and two facts from a synthetic sample profile, a local-LLM product classifier with Pydantic validation, and a Firecrawl page extractor.
Tests run offline with fakes; CI runs on every push to main and every pull request. The external services were not run live; the README documents this and the other limitations.

### [network-latency-analyzer](https://github.com/ugurtheiron/network-latency-analyzer)

An experimental C application built on DPDK: it polls a network card from user space and timestamps TCP packets with `rte_rdtsc`.
Early-stage: `main.c` does not measure a round trip yet, and the README lists what is missing.
