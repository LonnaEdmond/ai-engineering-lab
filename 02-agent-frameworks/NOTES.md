# 02 — Agent frameworks: choosing LangGraph over CrewAI

**The decision:** my Project Prep agent needs ordered, conditional, auditable steps — check permits, then weather, then fleet, then budget; stop and report on any hard failure. That's a *graph of states*, which is exactly what LangGraph models. CrewAI models *role-played teams of agents* that delegate to each other — great for open-ended collaborative tasks, unnecessary coordination overhead for a deterministic checklist with one decision at the end.

**One-sentence versions:**
- LangGraph: build agent workflows as explicit graphs — nodes are steps, edges are conditions, state is typed and inspectable.
- CrewAI: define agents with roles/goals and let them collaborate on a task — higher abstraction, less control over exact flow.

**Why this matters in interviews:** "I evaluated both and chose LangGraph because my workflow is a stage-gated decision process — I need to control and audit every transition, not delegate to autonomous roles" is a senior answer. Framework collection is not.

## To validate hands-on (exercise)

- [ ] LangGraph quickstart: 3-node graph (plan → call tool → decide) against one ai-tooling MCP tool
- [ ] CrewAI quickstart: same task, note where the abstraction helps/hurts
- [ ] Fill in: what surprised me about each
