# Simplified Agent System — How It Works

## The Big Picture

This is a team of 7 AI agents that work together to build features and fix bugs in your project. You talk to the **Orchestrator**, and it delegates work to the specialists.

```
You
 └── Orchestrator  (you talk to this one)
      ├── Researcher    → reads the codebase
      ├── Planner       → makes a task plan
      ├── Implementer   → writes the code
      ├── Reviewer      → checks the code
      ├── Critic        → challenges the plan
      ├── Doc Writer    → writes documentation
      └── Skill Creator → saves reusable patterns
```

---

## The Flow (What Happens Step by Step)

```
1. You describe what you want
        │
2. Orchestrator checks if anything is unclear → asks you ONE question if so
        │
3. Researcher explores the relevant codebase (if needed)
   → Shows you a summary → Asks: "Does this look right?"
        │
4. Planner creates a numbered task list (plan.yaml)
   → Shows you the plan → Asks: "Good to go?"
        │
        ▼  [You say yes]
        │
5. Implementer runs Task 1
   → Shows you what was done → Asks: "Continue to Task 2?"
        │
        ▼  [You say yes, repeat for each task]
        │
6. Reviewer checks all completed work for security and correctness
   → Shows you findings → Asks: "Finalize?"
        │
7. Doc Writer updates README / AGENTS.md / PRD
        │
8. Done! Final summary shown.
```

**You approve every step. Nothing runs automatically in a loop.**

---

## Files in This Folder

| File | What It Does |
|------|-------------|
| `gem-orchestrator_agent.md` | The entry point. You only talk to this one. |
| `gem-planner_agent.md` | Creates `plan.yaml` with ordered tasks |
| `gem-researcher_agent.md` | Reads codebase, finds patterns and dependencies |
| `gem-implementer_agent.md` | Writes code using TDD |
| `gem-reviewer_agent.md` | Security + correctness check |
| `gem-critic_agent.md` | Finds problems in plans (used for complex tasks) |
| `gem-documentation-writer_agent.md` | Writes README, PRD, AGENTS.md |
| `gem-skill-creator_agent.md` | Saves reusable patterns for future use |

---


## How to Start

Invoke `gem-orchestrator` and describe your task:

> "I want to add an SMS sending feature to the LLM Agent app using the existing AgentOrchestrator pattern."

The orchestrator will take it from there and check in with you at each step.

---

## What `plan.yaml` Looks Like

After the planner runs, you'll get a file at `docs/plan/{plan_id}/plan.yaml` that looks like this:

```yaml
plan_id: 20240601-add-sms
objective: Add SMS sending feature routed through AgentOrchestrator
status: pending
tasks:
  - id: T-01
    title: Create SmsAgent class
    agent: gem-implementer
    target_files: [app/src/main/java/com/llmagent/agents/SmsAgent.kt]
    acceptance_criteria:
      - SmsAgent can send an SMS via SmsManager
      - Returns success/failure result
    status: pending

  - id: T-02
    title: Register SmsAgent in AgentOrchestrator
    agent: gem-implementer
    depends_on: [T-01]
    target_files: [app/src/main/java/com/llmagent/AgentOrchestrator.kt]
    acceptance_criteria:
      - Orchestrator routes "send sms" intent to SmsAgent
    status: pending

  - id: T-03
    title: Update README with SMS feature docs
    agent: gem-documentation-writer
    depends_on: [T-02]
    acceptance_criteria:
      - README documents SMS capability
    status: pending
```
