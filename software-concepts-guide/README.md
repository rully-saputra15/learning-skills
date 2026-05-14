# software-concepts-guide

An [Agent Skill](https://agentskills.io/specification) that teaches software engineering concepts and technical decisions using plain language and real-world analogies.

## What This Skill Does

When you ask your AI agent "what is a database index?" or "should I use REST or GraphQL?", this skill activates and delivers:

- **Concept explanations** using the three-layer format: Hook (analogy) → How (mechanics) → Why + Limits (practical value and where the analogy breaks down)
- **Technical decision guides** with concrete trade-offs, real-world signals, and "you'll know you picked wrong when..." indicators
- **Depth calibration** — adjusts explanation depth based on your experience level

Covers 130+ concepts across 10 categories: data structures, algorithms, networking, security, cloud/DevOps, databases, frontend/UI, design patterns, architecture, and testing.

## Install

```bash
# Install this skill globally
npx skills add -g rully-saputra15/learning-skills --skill software-concepts-guide

# Install in current project only
npx skills add rully-saputra15/learning-skills --skill software-concepts-guide
```

## When It Activates

The skill triggers automatically when you:

- Ask "what is X?" / "how does X work?" / "explain X"
- Ask "should I use X or Y?" / "what are the trade-offs?"
- Say "I don't understand X" or "I'm confused about X"
- Ask about comparisons, best practices, or architectural decisions

**Trigger keywords:** explain, understand, concept, what is, how does, why do, difference between, trade-off, pros and cons, versus, vs, compare, when to use, best practice.

## What's Inside

```
software-concepts-guide/
├── SKILL.md                          # Core skill (templates, principles, guardrails)
└── references/
    ├── ANALOGIES.md                  # Master index — 130+ concepts with quick-reference analogies
    ├── data-structures.md            # Arrays, linked lists, trees, graphs, hash maps, etc.
    ├── algorithms.md                 # Sorting, searching, recursion, dynamic programming, etc.
    ├── networking.md                 # HTTP, TCP/UDP, DNS, WebSockets, REST, GraphQL, gRPC
    ├── security.md                   # Auth, encryption, hashing, CORS, XSS, SQL injection, OAuth
    ├── cloud-devops.md               # Docker, Kubernetes, CI/CD, IaC, serverless, deployments
    ├── databases.md                  # SQL vs NoSQL, indexing, ACID, sharding, replication
    ├── frontend-ui.md                # DOM, Virtual DOM, CSR/SSR/SSG, components, reactivity
    ├── design-patterns.md            # Singleton, factory, observer, strategy, adapter, pub/sub
    ├── architecture.md               # Monolith, microservices, event-driven, CQRS, hexagonal
    └── testing.md                    # Unit, integration, e2e, TDD, mocking, coverage
```

## How Explanations Work

Every concept follows the **three-layer rule**:

| Layer | Purpose | Example |
|-------|---------|---------|
| **Hook** | One-sentence analogy | "A database index is like a book's table of contents" |
| **How** | Real mechanism in plain words | "It's a separate data structure that maps column values to row locations, trading write speed and storage for dramatically faster lookups" |
| **Why + Limits** | Practical value + where the analogy fails | "Without an index, the database scans every row. Unlike a table of contents, indexes update automatically and you can have many per table" |

For **decision questions** (X vs Y), the skill uses a dedicated decision template with concrete scenarios, trade-off tables, and "you'll know you picked wrong when..." signals.

## Design Principles

- **Simplify the words, never the concept.** Plain language is the vehicle. Technical truth is the destination.
- **Every analogy breaks down somewhere — say where.** Undisclosed partial analogies are dangerous.
- **Never say "it depends" without saying what it depends on.**
- **No hallucinated specifics.** If unsure about version numbers or benchmarks, the skill says "check the docs."
- **Depth calibration.** Beginners get the full analogy treatment. Experienced engineers get the decision framework directly.

## Compatibility

Works with any AI agent that reads Markdown skill files:

- GitHub Copilot (VS Code, JetBrains, CLI)
- Claude Code
- Cursor
- Windsurf
- Cline
- Codex / OpenAI Assistants
- Gemini CLI
- Any agent supporting the [Agent Skills standard](https://agentskills.io/specification)

## License

MIT
