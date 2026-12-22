The idea is to maintain the entire project backlog in a single file and implement it incrementally with AI, allowing developers to quickly review, validate, and correct changes when necessary.

This approach combine several established software development practices:

- **Backlog-driven development** - a single source of truth for project tasks.
- **Incremental development** - implementing functionality in small, manageable increments.
- **Trunk-based development** - integrating small, validated changes frequently.
- **Human-in-the-loop development** - requiring human review before proceeding to the next increment.
- **Specification-driven development** - defining expected behavior and acceptance criteria before implementation.

I call this approach **Backlog-Driven AI Development (BDAD)**. The name is a proposal and does not represent an established industry methodology.

The primary objective is to control the volume and complexity of AI-generated changes while treating code generation speed as a secondary consideration.

BDAD is particularly well suited to a single, highly skilled developer working in a single repository and exercising careful oversight of AI-generated changes. The intended outcome is consistently high-quality code delivered at a sustainable, moderate pace.

The approach requires only two core Markdown files:

```text
/
├── AGENTS.md
├── BACKLOG.md
├── src/
├── tests/
└── README.md
```

| File | Responsibility |
| --- | --- |
| `AGENTS.md` | Permanent development rules, architectural constraints and AI instructions |
| `BACKLOG.md` | Project objectives, implementation tasks, acceptance criteria and progress |
| `README.md` | Project documentation |

There is no need to introduce additional tooling or a complex project management system initially.

## Development Workflow

```mermaid
flowchart TD
    A[Project Backlog] --> B[Select Next Task]
    B --> C[Refine Task]
    C --> D[AI Implementation]
    D --> E[Validate Changes]
    E --> F{Validation Passed?}
    F -->|No| G[AI Correction]
    G --> E
    F -->|Yes| H[Human Review]
    H --> I{Approved?}
    I -->|No| G
    I -->|Yes| J[Mark Task as Completed]
    J --> K{Commit Authorized?}
    K -->|Yes| L[Commit Changes]
    K -->|No| M[Await User Instructions]
    L --> M
    M --> N{Next Task Authorized?}
    N -->|Yes| B
    N -->|No| M
```

The important principle is that **the AI must not automatically proceed to the next task**.

Each task becomes a controlled unit of implementation, review, validation and integration.

## Backlog-Driven Development

`BACKLOG.md` is the single source of truth for planned work.

When implementing a task:

1. Implement only the requested backlog task.
2. Keep changes minimal and focused.
3. Preserve existing architectural decisions.
4. Do not introduce unnecessary abstractions.
5. Do not implement future backlog tasks.
6. Do not perform unrelated refactoring.
7. Report any discovered issues separately.
8. Summarize the implementation and affected files.
9. Report validation performed or not performed.
10. Do not mark the task as completed without user approval.
11. Do not proceed to the next task automatically.
12. Do not commit changes unless explicitly requested.

If a task is too large to review effectively, propose splitting it into smaller tasks before implementation.

With these rules, you can switch between Codex, Claude Code, Google Antigravity, GitHub Copilot and other coding agents while maintaining a consistent development process, provided each agent is configured to read these instructions.

## Task Granularity

This is probably the most important aspect of the entire strategy.

| Task | Reviewability |
| --- | --- |
| Implement the entire orchestration system | Poor |
| Implement the main orchestrator | Moderate |
| Implement orchestration state transitions | Good |
| Implement failure handling for a worker | Very good |
| Define worker input and output contracts | Very good |

The following initial guidelines are recommended:

| Metric | Suggested Target |
| --- | --- |
| Human review time | 5-15 minutes |
| Logical changes per task | 1 |
| Active implementation tasks | 1 |
| Changed lines per task | Preferably under 200-300 |
| Acceptance criteria | 2-5 |
| Unrelated changes | 0 |
| Commit | One logical change |

These are suggested guidelines, not strict industry standards. Some tasks will naturally require larger changes.

## Daily Interaction with AI

Once the backlog and instructions are established, your prompts can become extremely simple.

### Planning

> Review BACKLOG.md and identify the next logical task. Refine its acceptance criteria if necessary. Do not implement anything yet.

### Implementation

> Implement T-20261207-Implement-Graceful-Shutdown according to BACKLOG.md and AGENTS.md.

### Review

> Review the current uncommitted changes against the task's acceptance criteria. Identify unnecessary complexity, architectural violations and potential defects.

### Approval

> The implementation is approved. Mark T-20261207-Implement-Graceful-Shutdown as completed.

### Continuation

> Proceed with the next backlog task.

## Key Principles

| Principle | Purpose |
| --- | --- |
| Single source of truth | Prevent context fragmentation |
| Incremental implementation | Control AI-generated code volume |
| Explicit scope | Prevent unintended changes |
| Human approval gates | Maintain architectural control |
| Small commits | Simplify review and rollback |
| Persistent instructions | Maintain consistency across AI agents |
| Progressive refinement | Avoid overengineering the planning process |
| Task-level acceptance criteria | Make completion objectively verifiable |

**The fundamental principle:** AI generates code faster than humans can review it. Therefore, optimize the development process for human review throughput, not AI code generation throughput.