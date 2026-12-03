---
title: Agentic Development
category: concepts
tags:
  - concepts
  - ai
  - agentic-development
  - agents
  - llm
  - mcp
  - skills
  - plugins
created: 2026-12-03
updated: 2026-12-03
status: active
---

## Overview

**Agentic Development** is a modern way of building software where AI does more than just autocomplete lines of code or answer chat questions. Instead of telling the AI every single step, you give an **AI agent** a goal (for example, *"Fix this bug and add unit tests"*), and it plans the steps, reads files, runs commands, checks test results, fixes its own mistakes, and reports back.

Think of the shift like this:
- **Autocomplete / Copilot**: Helps you type faster, one line or function at a time.
- **Chat Assistant**: Gives you advice and code snippets that *you* copy, paste, and test.
- **Agentic Development**: An AI teammate that can read your repo, use tools, run builds, verify its work, and collaborate with you while you focus on architecture and review.

To understand how modern agentic tools (like [[Antigravity CLI]], [[Claude Code]], Cursor, or [[Codex]]) work under the hood, you only need to understand **five building blocks**: **Models**, **Agents**, **Skills**, **MCP**, and **Plugins**.

---

## Key Concepts & How They Work

### 1. Models (The Brain)
A **Model** (usually a Large Language Model, or LLM) is the raw intelligence engine—such as Gemini, Claude, GPT, or local open-weights models run via Ollama (see [[Running Local LLMs on Linux]]).

- **What it does**: Reads text/code, reasons through problems, generates code, and decides *which* tool to call next.
- **What it cannot do alone**: A model by itself is stateless and trapped in a box. It cannot open your files, run `git status`, or query your database unless a harness gives it tools.
- **Key traits to know**:
  - **Context Window**: The model's short-term working memory (how much code, conversation, and tool output it can hold at once).
  - **Tool Calling (Function Calling)**: The ability to output a structured request like *"call `read_file` on `Program.cs`"* instead of just plain text.
  - **Model Routing**: Developers often pair a fast, cheap model for quick searches with a stronger reasoning model for architecture and complex debugging.

### 2. Agents (The Worker / Loop)
An **Agent** is a **Model wrapped in an execution loop with tools and memory**. While a model only responds once, an agent keeps working until the job is done.

- **How the Agent Loop works**:
  1. **Understand the goal**: Read the user's request and project rules (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`).
  2. **Plan**: Break the task into steps.
  3. **Act**: Call a tool (read a file, edit code, run a terminal command, query an API).
  4. **Observe**: Read the tool's output (e.g., compiler errors or failing tests).
  5. **Repeat**: Adjust the plan and try again until the goal is verified.
- **Subagents & Multi-Agents**: For large tasks, a main agent can delegate focused work to **Subagents** (isolated workers with a fresh context window, such as a code researcher or test runner) or coordinate **Multi-Agent Teams** working in parallel on separate branches/worktrees. See [[Agents]], [[Subagents]], and [[Multi-Agents]].

### 3. Skills (The Playbook / SOP)
A **Skill** is a reusable, modular set of instructions that teaches an agent *how* to perform a specific workflow reliably. It is usually stored as a folder containing a `SKILL.md` file (with YAML frontmatter) plus optional helper scripts, templates, or reference docs.

- **What problem it solves**: Models know general programming, but they do not know *your* team's exact deployment steps, coding conventions, or Obsidian note format. Dumping all instructions into one giant system prompt wastes tokens and confuses the model.
- **Progressive Disclosure**: At startup, the agent only loads each skill's short `name` and `description`. Only when your request matches a skill does the agent read the full `SKILL.md` file into context.
- **Example**: A `db-migration` skill that tells the agent: *"Always inspect existing migrations first, generate the migration with snake_case naming, run it against the local test DB, and verify rollback works."* See [[Skills]].

### 4. MCP — Model Context Protocol (The Universal Plug)
**MCP (Model Context Protocol)** is an open standard (often called **"the USB-C port for AI"**) that connects AI agents to external tools, apps, and live data sources.

- **What problem it solves**: Before MCP, every AI app had to build custom integrations for GitHub, PostgreSQL, Docker, Playwright, Jira, Slack, etc. With MCP, you write **one** MCP server for a tool, and *any* MCP-compatible agent can connect to it.
- **How it works**: Uses a Client-Server architecture (over local stdio or remote HTTP using JSON-RPC). An MCP server can expose three things:
  - **Tools**: Actions the agent can execute (e.g., `create_issue`, `query_database`, `take_screenshot`).
  - **Resources**: Read-only data or files the agent can inspect (e.g., logs, schemas, documentation).
  - **Prompts**: Reusable prompt templates supplied by the server.
- **Example**: Connecting your coding agent to [[MCP Playwright]] for browser testing, [[MCP Docker]] for container management, or a Postgres MCP server to inspect table schemas. See [[MCP]].

### 5. Plugins (The Installable Bundle)
A **Plugin** is a **packaging and distribution container** that bundles everything needed for a domain or workflow into a single installable unit.

- **What problem it solves**: Setting up a workflow manually might require configuring two MCP servers, copying three `SKILL.md` files, adding workspace rules, and setting up lifecycle hooks. Doing that by hand across a team is error-prone.
- **What a Plugin can contain**:
  - One or more **MCP server** configurations (connectivity).
  - One or more **Skills** (procedures and best practices).
  - Custom **Subagents**, slash commands, or **Hooks** (automated checks before/after tool calls).
- **Analogy**: If MCP is the cable and Skills are the instruction manual, a **Plugin** is the app installer package that sets everything up for you in one command.

---

## Quick Comparison Table

| Building Block | Simple Analogy | Primary Responsibility | Typical Artifact |
| :--- | :--- | :--- | :--- |
| **Model** | The Brain | Reasoning, writing code, choosing actions | LLM API or local weights (Gemini, Claude, GPT, Llama) |
| **Agent** | The Engineer | Running the Sense-Plan-Act-Verify loop | Runtime / CLI / IDE ([[Antigravity CLI]], [[Claude Code]]) |
| **Skill** | The Playbook / SOP | Teaching *how* to do a multi-step task | `SKILL.md` + optional `scripts/` and `references/` |
| **MCP** | The USB-C Port | Connecting securely to external tools and data | MCP Server (JSON-RPC over stdio / HTTP) |
| **Plugin** | The App Installer | Packaging and sharing MCPs, Skills, hooks, and agents | Versioned marketplace bundle / manifest |

---

## Visual Diagrams

### 1. How the 5 Layers Fit Together

```mermaid
flowchart TD
    User["Developer (Sets Goal & Reviews)"] --> Agent["Agent Runtime (Sense -> Plan -> Act Loop)"]

    subgraph Core["Intelligence & Memory"]
        Model["Model / LLM (Reasoning & Tool Selection)"]
        Context["Project Context (AGENTS.md / GEMINI.md / Vector DB)"]
    end

    Agent <--> Model
    Agent <--> Context

    subgraph PluginBundle["Plugin (Installable Distribution Bundle)"]
        Skills["Skills (SKILL.md Playbooks & Scripts)"]
        MCP["MCP Servers (Tools, Resources, Prompts)"]
        Hooks["Hooks & Subagents (Guardrails & Delegation)"]
    end

    Agent -->|"Loads on demand"| Skills
    Agent -->|"Calls via JSON-RPC"| MCP
    Agent -->|"Enforces & delegates"| Hooks

    MCP --> External["External Systems (GitHub, Postgres, Docker, Browser)"]
```

### 2. Step-by-Step Execution Flow (Example: Fix a Bug & Open a PR)

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Agent as Coding Agent
    participant Model as LLM Model
    participant Skill as Skill (bugfix-workflow)
    participant MCP as MCP Server (GitHub / DB)

    Dev->>Agent: "Fix checkout timeout and open a PR"
    Agent->>Model: Prompt + Available Skills & Tool Schemas
    Model-->>Agent: "Read bugfix-workflow SKILL.md first"
    Agent->>Skill: Load full SKILL.md (Progressive Disclosure)
    Skill-->>Agent: SOP: Reproduce -> Fix -> Run Tests -> Open PR
    Agent->>Model: Context + Skill SOP
    Model-->>Agent: Call MCP tool to inspect issue & run tests
    Agent->>MCP: Fetch GitHub issue #142
    MCP-->>Agent: Issue details & stack trace
    Agent->>Agent: Edit code & run test suite locally
    Agent->>Model: Observe test output (All tests passed)
    Model-->>Agent: Call MCP tool to create Pull Request
    Agent->>MCP: Open PR with summary
    MCP-->>Agent: PR #143 created
    Agent-->>Dev: Summary of root cause, fix, tests, and PR link
```

---

## Practical Example: How Each Piece Looks in Code & Config

Below is a concrete look at all five pieces working together in a real project.

### 1. Minimal Agent Loop (TypeScript)
An agent is conceptually just a `while` loop that sends messages + tool definitions to a **Model**, executes any requested tools, and feeds the results back until the model produces a final answer:

```typescript
interface ToolResult {
  toolCallId: string;
  output: string;
}

// Simplified Agentic Execution Loop (Model + Tools in a Loop)
async function runAgent(userGoal: string) {
  const messages: Array<{ role: string; content: string }> = [
    { role: "system", content: "You are a coding agent. Verify fixes by running tests." },
    { role: "user", content: userGoal }
  ];

  const MAX_TURNS = 10;

  for (let turn = 0; turn < MAX_TURNS; turn++) {
    // 1. Ask the Model what to do next
    const response = await llm.generate({ messages, tools: availableTools });

    // 2. If the model has no more tool calls, the task is complete
    if (!response.toolCalls || response.toolCalls.length === 0) {
      return response.text;
    }

    // 3. Execute requested tools (local shell, file edits, or MCP servers)
    for (const call of response.toolCalls) {
      const result: ToolResult = await executeTool(call.name, call.arguments);
      messages.push({
        role: "tool",
        content: `Tool ${call.name} output:\n${result.output}`
      });
    }
  }

  throw new Error("Agent reached max turns without completing the task.");
}
```

### 2. A Skill Definition (`SKILL.md`)
Skills teach the agent *how* to carry out a team procedure:

```markdown
---
name: safe-db-migration
description: Use this skill when creating or applying database schema migrations.
---

# Safe Database Migration Procedure

1. Inspect the current schema using the Postgres MCP server (read-only).
2. Generate the migration script following snake_case naming conventions.
3. Run the migration against the local Docker database first.
4. Run the automated integration test suite before reporting success.
```

### 3. An MCP Server Configuration (`.mcp.json` / settings)
MCP configures the live connection to external tools:

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/app_dev"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"]
    }
  }
}
```

### 4. A Plugin Bundle Layout
A **Plugin** packages the MCP config, Skills, and hooks together so teammates can install it in one step:

```text
my-team-backend-plugin/
├── plugin.json              # Plugin metadata, version, and entrypoints
├── mcp.json                 # Bundled MCP server configs (Postgres, GitHub)
├── skills/
│   └── safe-db-migration/
│       └── SKILL.md         # Procedural playbook
└── hooks/
    └── block-prod-drop.sh   # Safety hook preventing destructive commands
```

---

## Deep Dive Into Each Layer

### Deep Dive 1: Models & Context Engineering

Understanding how a **Model** actually processes your coding session explains why some agent runs succeed effortlessly and others lose track of requirements.

- **Context Window & "Context Rot"**: Even if a model supports a massive context window (e.g., 200K–1M+ tokens), stuffing it with 500KB of raw logs, unused MCP tool schemas, and giant files degrades attention quality. **Context Engineering** is the practice of giving the model *only* the highest-signal information at each step.
- **Prompt Caching**: Modern LLM APIs cache the static prefix of your prompt (system instructions + tool definitions + repo rules). Because the prefix stays unchanged across turns in an agent loop, subsequent turns are dramatically faster and cheaper.
- **Structured Tool Calling**: A model does not execute code itself. Instead, the agent runtime passes JSON Schemas describing available tools (e.g., `read_file`, `run_command`, `mcp__github__create_pr`). The model emits a structured JSON tool call, the runtime executes it, and the output is appended to the conversation as a `tool` message.
- **Model Routing (Tiering)**: Instead of using the heaviest reasoning model for every turn, production agent setups route tasks by complexity:
  - **Fast / Lightweight Models**: Codebase grep/exploration, summarizing logs, boilerplate edits, commit messages.
  - **Frontier Reasoning Models**: System design, multi-file refactors, tricky concurrency bugs, root-cause analysis.
  - **Local Open-Weights Models**: Offline or privacy-sensitive tasks (see [[Running Local LLMs on Linux]]).

---

### Deep Dive 2: Agents, Subagents & Deterministic Hooks

Because LLMs are **probabilistic** (they can occasionally forget a rule in a long prompt), modern agent runtimes combine the probabilistic **ReAct loop** with **deterministic Hooks** enforced by code.

> **Core Rule**: Treat prompts (`AGENTS.md`, `GEMINI.md`, `SKILL.md`) as **guidance**, and treat **Hooks** and **Sandboxes** as **laws**.

#### The Agent Loop With Lifecycle Hooks

```mermaid
flowchart LR
    Prompt["User Goal"] --> Think["Model Thinks & Picks Tool"]
    Think --> PreHook{"PreToolUse Hook\n(Safety Gate)"}
    PreHook -->|"Block (Exit 2)"| Feedback["Return Error to Model"]
    PreHook -->|"Allow (Exit 0)"| Exec["Execute Tool / MCP"]
    Exec --> PostHook["PostToolUse Hook\n(Lint / Format / Test)"]
    PostHook --> Observe["Compact Output Back to Context"]
    Feedback --> Think
    Observe -->|"More Work"| Think
    Observe -->|"Goal Verified"| StopHook["Stop Hook\n(Final Checks)"]
    StopHook --> Done["Final Answer"]
```

#### Key Hook Lifecycle Events
1. **`SessionStart` / `UserPromptSubmit`**: Inject dynamic environment context (e.g., current git branch, active Jira ticket) before the model starts reasoning.
2. **`PreToolUse` (Safety Gate)**: Intercepts a tool call *before* it runs. Can block dangerous commands (like `rm -rf`, `DROP TABLE`, or pushing directly to `main`), normalize arguments, or require user confirmation.
3. **`PostToolUse` (Auto-Verification)**: Fires *after* a tool finishes. Commonly used to run Prettier/ESLint or targeted unit tests right after an `Edit`/`Write` call and feed any errors straight back so the agent self-corrects immediately.
4. **`Stop` / `SessionEnd`**: Runs final checks (e.g., ensure no unstaged debug files remain) before the agent finishes.

#### Subagent Isolation Patterns
When a task grows large, keeping everything in one conversation fills the context window quickly. Agents solve this by spawning **Subagents**:
- **Read-Only Research Subagent**: Explores 40 files in its own isolated context window and returns a clean 20-line summary to the parent agent.
- **Isolated Writer Subagent (Git Worktree)**: Runs in its own Git worktree/branch so multiple agents can edit, build, and run tests in parallel without overwriting each other's files.

---

### Deep Dive 3: Designing Effective Skills (`SKILL.md`) vs. Rules

Many developers confuse **Rules** (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) with **Skills** (`SKILL.md`). Here is how to split them cleanly:

| Feature | Project Rules (`AGENTS.md` / `GEMINI.md`) | Agent Skills (`skills/<name>/SKILL.md`) |
| :--- | :--- | :--- |
| **Loading Behavior** | Always loaded (or loaded per directory) | **Progressive Disclosure** (loaded only when relevant) |
| **Best Used For** | Repo map, build/test commands, global coding standards | Multi-step workflows, runbooks, release checklists, migrations |
| **Token Cost** | Paid on every turn | Tiny (~20–50 tokens for metadata) until triggered |
| **Bundled Assets** | Plain Markdown text | Markdown + `scripts/` + `references/` + `templates/` |

#### 3-Tier Progressive Disclosure in Skills
1. **Tier 1 — Frontmatter Metadata (Always Loaded)**: Only `name` and a crisp third-person `description` telling the agent *when* to activate the skill.
2. **Tier 2 — `SKILL.md` Body (Loaded on Trigger)**: Clear, numbered steps, decision branches, and explicit verification commands (e.g., *"Run `dotnet test` and confirm 0 failures"*).
3. **Tier 3 — Linked Helpers (Loaded Only If Needed)**: Put heavy API docs in `references/` and brittle multi-line bash commands in executable `scripts/` so the agent executes deterministic code instead of rewriting complex shell syntax from memory.

---

### Deep Dive 4: Building a Custom MCP Server

Under the hood, **MCP (Model Context Protocol)** speaks **JSON-RPC 2.0** between an **MCP Client** (built into your agent runtime) and an **MCP Server** (your integration).

#### Choosing the Right MCP Transport

| Feature | `stdio` Transport | Streamable HTTP Transport |
| :--- | :--- | :--- |
| **How It Runs** | Agent spawns the server as a local child process (`stdin`/`stdout`) | Remote web service over HTTP (`POST`, optional `GET` SSE, `DELETE`) |
| **Best For** | Local dev tools (filesystem, local DB, Docker, browser automation) | Shared team services, SaaS APIs, multi-tenant cloud deployments |
| **Sessions & Scaling** | 1:1 local pipe; single machine only | Multi-session via `mcp-session-id` header; scales behind load balancers |
| **Auth** | Local OS permissions / env vars | OAuth 2.0 / Bearer tokens |

> **Note**: **Streamable HTTP** replaced the older legacy HTTP+SSE transport as the standard remote MCP transport because it works cleanly with stateless endpoints, load balancers, and resumable sessions.

#### Building a Minimal MCP Server (TypeScript)
Using the official `@modelcontextprotocol/server` SDK and `zod` for strict input validation:

```typescript
import { McpServer } from "@modelcontextprotocol/server";
import { StdioServerTransport } from "@modelcontextprotocol/server/stdio";
import { z } from "zod";

// 1. Create the MCP server instance
const server = new McpServer({
  name: "release-notes-mcp",
  version: "1.0.0"
});

// 2. Register a Tool (action the agent can invoke)
server.registerTool(
  "get_recent_deployments",
  {
    title: "Get Recent Deployments",
    description: "Fetch the latest deployments for a service environment (read-only).",
    inputSchema: {
      environment: z.enum(["dev", "staging", "prod"]),
      limit: z.number().int().min(1).max(20).default(5)
    }
  },
  async ({ environment, limit }) => {
    // Call your internal API or database here
    const deployments = [
      { id: "dep-104", env: environment, version: "v2.4.1", status: "healthy" }
    ].slice(0, limit);

    return {
      content: [
        {
          type: "text",
          text: JSON.stringify(deployments, null, 2)
        }
      ]
    };
  }
);

// 3. Register a Resource (read-only context the agent can inspect)
server.registerResource(
  "service-catalog",
  "catalog://services/list",
  { description: "List of internal microservices and owners", mimeType: "application/json" },
  async (uri) => ({
    contents: [
      {
        uri: uri.href,
        text: JSON.stringify([{ name: "checkout-api", owner: "payments-team" }])
      }
    ]
  })
);

// 4. Connect via stdio (for local CLI agents)
const transport = new StdioServerTransport();
await server.connect(transport);
```

#### Production MCP Best Practices
- **Least Privilege First**: Separate read-only tools from write/destructive tools, and scope API tokens strictly to the minimum required permissions.
- **Avoid Tool Schema Bloat**: Exposing 80 granular MCP tools wastes thousands of context tokens per turn and makes tool selection less accurate. Group related actions into a small set of high-level, well-named tools (or use lazy tool loading where supported).
- **Return Compact, Actionable Errors**: If a tool call fails, return a short, clear error message telling the agent *why* (e.g., `"Invalid environment 'production'; expected one of: dev, staging, prod"`) so it can self-correct without crashing the loop.

---

### Deep Dive 5: Packaging Everything as a Plugin

Once your team has built a couple of MCP servers, written 3–4 Skills, and added safety Hooks, you do not want every developer manually copying JSON snippets and bash scripts. A **Plugin** bundles all of them into a versioned package.

#### Example Plugin Directory & Manifest

```text
platform-eng-plugin/
├── plugin.json                    # Manifest tying all components together
├── mcp.json                       # Bundled MCP servers (Deployments, Jira)
├── hooks.json                     # Deterministic lifecycle guardrails
├── scripts/
│   └── block-dangerous-sql.sh     # PreToolUse guardrail script
├── rules/
│   └── api-standards.md           # Project coding conventions
└── skills/
    └── release-checklist/
        └── SKILL.md               # Step-by-step release runbook
```

#### Example `hooks.json` Inside a Plugin
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/block-dangerous-sql.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

#### Example `PreToolUse` Guardrail Script (`block-dangerous-sql.sh`)
The agent runtime pipes tool call JSON into `stdin`. Exiting `0` allows execution; exiting `2` hard-blocks the tool call and sends `stderr` back to the agent as feedback:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Read tool call JSON payload from stdin
payload="$(cat)"

if echo "$payload" | grep -Eiq "(DROP[[:space:]]+TABLE|TRUNCATE[[:space:]]+TABLE|--force)"; then
  echo "Blocked by PreToolUse hook: destructive command detected. Ask a human engineer to review." >&2
  exit 2
fi

exit 0
```

#### Precedence & Team Rollout
Most agent runtimes resolve customizations in a clear hierarchy (highest to lowest priority):
1. **Workspace / Repo-level** (`.agents/`, `.claude/`, `AGENTS.md` — committed to Git so the whole team shares identical behavior).
2. **Global User-level** (`~/.gemini/config/`, `~/.claude/` — personal preferences across all projects).
3. **Built-in / Installed Plugins** (shared toolkits installed from an internal registry or marketplace).

---

## Latest Trends & Best Practices

- **Separate Connectivity from Instructions**: Use **MCP** for raw data/tool access and **Skills** for business rules and workflows. Do not hardcode company rules inside an MCP server, and do not paste raw API boilerplate into prompts.
- **Keep Context Lean with Progressive Disclosure**: Every extra MCP tool schema and long instruction eats into the model's context window (which degrades accuracy and raises cost). Keep `SKILL.md` files concise, load details on demand, and only enable MCP servers you actually need.
- **Defense-in-Depth Security**: Never rely solely on a text prompt or Skill saying *"Do not delete production data"*—prompt injection can bypass text rules. Enforce real boundaries at the **MCP server** (read-only tokens, scoped OAuth), use **sandboxes**, and require human approval for destructive actions.
- **Project Memory Files**: Maintain repo-level instruction files (`AGENTS.md`, `GEMINI.md`, or `CLAUDE.md`) documenting build commands, test scripts, and architecture boundaries so every agent starts with accurate context.
- **Use Subagents for Context Isolation**: Offload heavy codebase exploration or parallel subtasks to subagents (often in isolated Git worktrees) so the main conversation stays clean and focused.
- **Human-in-the-Loop Governance**: Agents excel at multi-file edits, refactoring, and test-driven bug fixing, while human engineers remain responsible for system architecture, security boundaries, and final code review.

---

## Related Notes

- [[AI Tools]]
- [[Antigravity CLI]]
- [[Claude Code]]
- [[Agents]]
- [[Subagents]]
- [[Multi-Agents]]
- [[MCP]]
- [[Skills]]
- [[Running Local LLMs on Linux]]
- [[Vector Database]]
- [[Clean Architecture]]
