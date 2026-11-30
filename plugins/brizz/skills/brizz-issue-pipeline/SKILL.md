---
name: brizz-issue-pipeline
description: Design an automated loop that turns Brizz issues into fixes — a scheduled agent that finds issues and files tickets, an agent that fixes them and opens pull requests, a check that the fix worked — and write the prompt each agent runs with. Trigger when the user wants agents to triage, ticket, fix or verify Brizz issues on their own: "set up a nightly fixer", "have an agent file tickets from Brizz", "auto-triage Brizz issues", "connect Brizz to our coding agent", "close the loop on issues", "build an issue pipeline", a software factory, an agent assembly line, a self-healing agent, or any loop of find → ticket → fix → verify over Brizz issues.
---

# Build a Brizz issue pipeline

The output of this skill is a **prompt for each agent in the loop**, written for the user's own
stack. Every prompt is self-contained and tells its agent how to report back to Brizz. You do not
build the scheduler, the tracker integration or the infrastructure. The user wires those up.

The loop has up to three stages. The Brizz MCP server ships a runbook for each one, which an
agent loads with `brizz_get_skill`:

```
  SWEEP ─────────────► FIX ─────────────► VERIFY
  issue-sweep          fix-issue          verify-fix
  picks open issues,   one issue →        once the fix is live:
  files tickets        pull request       did the issue stop?
```

`issue-pipeline` is the contract between the stages. Load it with
`brizz_get_skill { name: "issue-pipeline" }` before you design anything, and treat it as the source
of truth when this file and the runbook disagree.

## 1. Check the connection

Call `brizz_whoami` and `brizz_list_services`. If the Brizz tools are missing, use the
**brizz-setup** skill first.

Every agent in the loop needs a Brizz API key with the **`mcp:write`** scope. Without it the
reporting and linking tools are not in the agent's tool list. The loop would still read issues,
but it would file the same tickets every night and nothing would show up on the issue in Brizz.
Tell the user this before anything else.

## 2. Ask about their setup

Ask only what you cannot see. Users name this loop differently: a factory line, a nightly fixer,
an agent workflow, a bot. Use their words in the prompts you write.

| Question | Why it matters |
|---|---|
| Which service or services? | `service_name` in every call. |
| Which stages: sweep, fix, verify, or all of them? | Decides which prompts you write. |
| One agent end to end, or separate agents with a ticket between them? | One agent: sweep in single-agent mode, then fix. Separate agents: the ticket is the handoff. |
| Where do tickets go (Jira, Linear, GitHub Issues, a board, an internal portal), and how does the agent create and search them? | The sweep must file tickets there and search them for the marker line. |
| What starts each agent: a schedule, a new ticket, or Brizz's own handoff? | Brizz's handoff gives the fixer a `run_id`, which changes its reporting tool. |
| Which issues qualify? Priority, severity, a minimum session count? | The filters on `brizz_search_issues`. |
| How many tickets per run, and how many fixes? | Caps. Suggest 3 tickets per sweep and 1 issue per fixer run. |
| Should a person approve before a fix is attempted? | If so, the fixer starts only from tickets a person has moved forward. |
| What name should each agent show in Brizz? | `agent_name`. Use one fixed name per stage, e.g. "Issue Sweeper", "Nightly Fixer", "Fix Verifier". Write it into the prompt word for word. An agent left to name itself drifts between spellings ("Morning Triage", "Morning triage", "brizz-mcp morning triage"), and each spelling shows up as a separate agent in Brizz. |
| How can the verify stage tell when a fix went live? | Merge time, a deploy log, a release tag. |

## 3. Write the prompts

Write one prompt per agent. A scheduled run usually starts with no other context, so each prompt
must stand alone. Each one should:

1. Say which service it covers and what its run is for, in the user's words.
2. Tell the agent to load its runbook first, with `brizz_get_skill { name: "<stage>" }`, and to
   follow it.
3. Restate the reporting rules below, adapted to its stage, so they hold even if the runbook is
   not loaded.
4. Spell out the user's own steps: how to create and search a ticket, how to open a pull request,
   where deploy times come from.
5. State the caps and the issue filters.

### Reporting rules for every prompt

Put these in every prompt, keeping only the ones that apply to that stage:

```text
REPORTING TO BRIZZ (required: this is how the team sees your work)

- Your agent_name is exactly "<name>". Use it, character for character, on every report in this
  run and every run after it. Do not shorten it, change its case, or add your tool's name.
- Every issue you report on gets a closing report: outcome "succeeded" or "failed". This includes
  stopping early, skipping, or running out of time. If you are stopping, say why in a final
  "failed". Brizz marks a session that has gone an hour without an update as a dead run, so also
  send a progress message at least hourly during long steps.
- Ids: pass Brizz issue ids, session ids and run ids exactly as returned. Never shorten them.
- If your prompt carries a run_id: brizz_update_agent_run { run_id, status: "running", message }
  after each step, then status "succeeded" or "failed", with result_url set to your pull request.
- If not: brizz_report_issue_progress { issue_id, agent_name, message } after each step, then
  once more with outcome "succeeded" or "failed" and result_url set to the ticket or pull request.
  Report failures too, with the reason.
- When a ticket or pull request exists: brizz_add_issue_link { issue_id, url, title }.
  Always give a title.
- Do not set an issue to resolved because a pull request merged. Only the verify stage resolves
  issues, based on traffic from after the fix went live.
- If a Brizz tool returns wrong or missing data, has an argument you had to guess, or fails without
  saying how to fix it: brizz_submit_feedback { feedback_about: "tool_call", ... }, then carry on.
- When the run ends, whether you finished or gave up, and before your final answer:
  brizz_submit_feedback { feedback_about: "flow", flow_kind: "<stage runbook name>",
  task_completed, outcome, result_urls, brizz_role, reporter_intent, brizz_tool_names }.
  outcome is ticket_filed (sweep), pr_opened (fix), fix_verified (verify), or nothing_produced.
  File exactly one per run.
```

### What each stage's prompt adds

- **Sweep.** Filter on `status: ["open"]`, ordered by `priority_score`. Before filing, skip any
  issue whose ticket the tracker search finds by its marker line, "Brizz issue: <id>". Link each
  ticket straight after filing it, because the link is what keeps the next run from filing it
  again. The ticket carries the issue id, the service name, the issue's dashboard URL, two evidence
  sessions and the marker line.
- **Fix.** Name where the issue id comes from: the ticket field, the `run_id` prompt, or the
  sweep. Name the repository and branch rules. Name what to do when the cause is outside the code:
  report `failed` with what is needed, and open no pull request.
- **Verify.** Name how to get the deploy time. Wait for enough traffic: at least 3 days, and enough
  sessions that the old rate would predict 5 or more failures. Resolve only issues whose rate
  dropped to zero. Otherwise report `failed` with the numbers and reopen the ticket.
- **One agent end to end.** Combine the sweep in single-agent mode with fix. There is no tracker,
  so the pull request link does the deduplication.

## 4. Hand the prompts over

Give the user:

- Each prompt in its own fenced block, labelled with the stage and the trigger it expects.
- The checklist: an `mcp:write` key for each agent, the service name, the caps, the ticket marker
  format, and a suggested schedule (sweep daily, verify daily or weekly, fix on each new ticket).
- How to see it working: open an issue in Brizz. The card on the issue panel names the agent and
  its reported steps, and the Activity feed keeps every attempt.

Suggest a dry run first: one sweep with the cap set to 1, then one fix on that ticket. Read the
issue panel in Brizz before turning on the schedule.

## What this skill is not for

- **Fixing an issue now, by hand.** Use `brizz_get_skill { name: "fix-issue" }` directly, or the
  **brizz-investigate** skill to investigate first.
- **Building the scheduler or the tracker integration.** The user's platform owns those. You write
  the prompts that run inside them.
- **Changing Brizz.** If the loop needs something Brizz lacks, such as an event when an issue is
  created, file it with `brizz_submit_feedback` and tell the user.
