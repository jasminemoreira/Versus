# Versus builds

All Versus builds run the same methodology: the same phases, exit criteria, safeguards, and 19 lenses. They also share one `.versus/state.json` format, so a project can move between agents mid-methodology, for example design with one agent and implementation with another. Each build keeps its own runtime in its own subfolder under `.versus/`, so several builds can be installed side by side.

The builds differ in the **adapter layer**: how each host lets the methodology observe and refuse what the agent does. This page compares only that layer. For installation, configuration, and version history, follow the links to each build's repository: its README and `CHANGELOG.md` are the canonical sources.

## Two enforcement layers

| Layer | What it does | Needs agent cooperation? |
|---|---|---|
| **MCP server** | Holds the state machine. It refuses phase transitions while criteria are unmet, records decisions and criteria, and serves phase guidance. | Yes. A tool only runs when the agent calls it. |
| **Hooks** | Watch the agent's actions in the host. They inject state into prompts, block code edits in Phases 0–4, witness test runs, stop blind debugging loops, and verify type-check, lint, and tests before a turn ends. | No. A hook fires whether or not the agent cooperates. |

The phase gate lives in the MCP server, so it holds on every build. Hooks add the observational layer. Where a host has no hook API, the safeguards move into MCP tool responses, and some of that observation is lost.

## Comparison

| | Claude | Qwen | Kimi | Cursor | Local Qwen |
|---|---|---|---|---|---|
| **Agent** | Claude Code | Qwen Code | Kimi Code | Cursor's agent (IDE and `agent` CLI) | Local models via Ollama, VS Code Agent Mode |
| **Hooks** | ✅ Claude Code hooks | ✅ Qwen Code hooks | ✅ shipped as a Kimi plugin | ✅ `.cursor/hooks.json` | ❌ VS Code chat has no hook system |
| **Code blocked in Phases 0–4** | hook | hook | hook | hook | MCP |
| **Witnessed tests / blind-loop stop** | hook | hook | hook | hook | MCP |
| **Stop verification** | hook | hook | hook | hook | — |
| **How guidance reaches the model** | fetched per phase (`get_phase_guidance`) | fetched per phase | fetched per phase | fetched per phase, plus an always-applied state rule | fetched per phase |
| **User decisions** | chat | chat | chat | `ask_user` form (MCP elicitation) | the host's question tool, when one is registered |
| **Build-specific** | pre-compaction state hand-off | pre-compaction state hand-off | — | detects and removes duplicate Versus Claude hooks | context-budget guard for hybrid-attention local models |
| **Marketplace** | [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=JasmineMoreira.versus-claude) | [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=JasmineMoreira.versus-qwen) | [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=JasmineMoreira.versus-kimi) | [Open VSX](https://open-vsx.org/extension/jmoreira/versus-cursor) | [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=JasmineMoreira.versus-localqwen) |
| **Source + changelog** | [Versus-Claude](https://github.com/jasminemoreira/Versus-Claude) | [Versus-Qwen](https://github.com/jasminemoreira/Versus-Qwen) | [Versus-Kimi](https://github.com/jasminemoreira/Versus-Kimi) | [Versus_Cursor](https://github.com/jasminemoreira/Versus_Cursor) | [Versus-LocalQwen](https://github.com/jasminemoreira/Versus-LocalQwen) |

All builds require **Node.js ≥ 18** on PATH, which runs the MCP server and the hooks.

## Local Qwen: partial enforcement that still holds

The local-model build has no hook API, the same gap the Copilot build had, but it was **not** discontinued. The phase transition is still a hard refusal there, because the state machine lives in the MCP server and not in the model. What it loses is the observational layer. What counts is not whether hooks exist but whether some mechanism outside the model can refuse.

The cost regime also inverts. With local inference, tokens cost electricity, not per-token fees. So the advice at the Phase 4 switch point is to spend the **more** capable model on Phases 0–4, where a local model is weakest.

## Copilot: discontinued (May 2026)

At the time, GitHub Copilot offered no hook API. The mechanisms the other builds run as hooks had nowhere to run, and by the author's assessment most of the enforcement layer was inert. The methodology then depended on the model choosing to comply. The observed result was that the model **self-reported compliance**: it announced that criteria were met and phases complete, and the process had no independent way to contradict it. This is antipattern AP1, *validation theater*, occurring one level up, in the enforcement of the methodology itself.

The build was withdrawn rather than shipped as a weaker variant. VS Code has since shipped agent hooks in preview, so resuming the build is now a porting decision. That decision is deferred while the hook interface remains in preview. The [Versus-Copilot](https://github.com/jasminemoreira/Versus-Copilot) repository is kept as an archive. For VS Code Agent Mode today, use Versus for Local Qwen.
