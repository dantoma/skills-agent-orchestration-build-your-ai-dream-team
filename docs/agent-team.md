# Agent team

The Mona's Project Pulse dashboard will be built by a coordinated custom agent
team orchestrated through GitHub Copilot CLI in a Codespace.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialist agents, breaks the work into phases, manages dependencies and file ownership, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies risks and edge cases, and produces an ordered implementation plan with assignments and validation expectations. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard logic and runnable application support with clear, deterministic, testable code, then validates the changes. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Shapes the dashboard's user experience, accessibility, information hierarchy, responsive behavior, and visual design, including Project Pulse-specific styling. | `.github/agents/designer.agent.md` |

The Orchestrator will use the Planner's research to sequence the Coder's
implementation and the Designer's interface work, running independent tasks in
parallel where their file scopes do not overlap.
