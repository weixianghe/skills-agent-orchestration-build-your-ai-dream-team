# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; turns the implementation plan into delegated phases, manages file boundaries and dependencies, and verifies the integrated result. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the codebase and requirements, identifies risks and edge cases, and produces a practical, file-scoped implementation plan. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and required runnable-app configuration with clear, deterministic, testable behavior. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard UI/UX, visual polish, responsive layout, accessibility, interaction flow, and deterministic styling hooks. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
