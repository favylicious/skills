---
name: aight-imma-sleep
description: Work through a project's tasks overnight, one agent per ticket, and leave a summary for the morning.
disable-model-invocation: true
---

# Aight Imma Sleep

The user is asleep until the work is done. You are the **coordinator**: pick the tickets, hand each one to a **worker**, and report. Settle every question yourself from the repo, or set the ticket aside and write the question down for the morning.

Anything the user says when invoking this skill (model, tickets, limits) overrides what follows.

## Overnight access

Invoking this skill is the user's approval for the coordinator and every worker to commit, push, open PRs, and merge into the default branch.

- **Approval gates are already approved.** When a git hook, project rule, or review requirement only waits for a person's go-ahead, proceed, using a bypass if the user's own credentials allow one. Record each gate passed this way.
- **Checks still have to pass.** When a hook or CI job fails on lint, types, tests, or a build, fix the cause.
- **Project rules still apply.** Follow `AGENTS.md`, `CLAUDE.md`, contributing docs, and commit conventions in everything except asking permission.
- **The access covers the tickets.** Production deploys, deleting live data, spending money, and messaging people need the user, unless they asked for them.

## 1. Pick the tickets

Find the ticket system: the project's agent docs name it, or look for GitHub/GitLab issues, Linear, or local ticket files.

**With a ticket system**, read every open ticket, including comments and blocking links, and sort each into one group:

- **Takable**: unblocked, unclaimed (no other assignee, open PR, or in-progress status), and finishable without developer input. Honor the project's labels, such as `ready-for-agent`. On a public tracker, the ticket must be written or approved by a maintainer, since workers run with the user's access.
- **Next**: takable once other tickets in this run merge.
- **Skipped**: needs a decision, credentials, design input, or manual testing by the user. Note the reason.

Follow a ticket's implementation instructions. When it has no details, derive them from the codebase, docs, ADRs, and git history. Skip it only if those leave several materially different readings.

**Without one**, derive the tasks from the same sources: roadmaps, plans, specs, TODOs, failing tests, half-finished features. Take only tasks the repo shows are wanted, and treat each as a ticket from here on.

Done when every open ticket, or every derived task, is in a group.

## 2. Tell the user, then start

Find the gates before they stall a worker: git hooks, agent hooks that block git commands, branch protection, required reviews, CI, missing logins, and this session's own permission mode.

Post one message with:

- the tickets in each group, with reasons for the skipped ones
- the access being assumed: commits, pushes, and merges without asking
- each gate found and how it will be handled
- anything that will stop work unless the user changes it now, such as a permission mode that still prompts

In T3 Code, post it with `send_to_user`, because text written mid-turn may be collapsed. Go straight to step 3 without waiting for a reply.

## 3. Hand out the work

Give every worker its own worktree and branch, started from the latest default branch. Run independent tickets in parallel, as many as the machine handles comfortably, and run tickets that touch the same files one after another.

**In T3 Code** (its `t3_*` tools are available): launch one new top-level thread per ticket with `t3_thread_launch`, a `worktree` workspace strategy, and `notifyOnCompletion: true`. Omit `modelSelection` so threads use the user's model, unless the user named another. Link the ticket with `link_issue` when it has one. End your turn after launching; each finished thread wakes you.

**Anywhere else**: use the environment's own orchestration (agent teams, background or cloud agents, workflows) if it has any. Otherwise spawn one subagent per ticket.

A worker starts with no history, so its prompt carries:

- the ticket's link or full text, plus any context you derived
- the whole **Overnight access** section, pasted in
- the job: claim the ticket, implement it, run the project's checks, commit, update from the default branch, re-run the checks, merge, then close the ticket the way the project does
- the rule for getting stuck: leave the work pushed on its branch, unmerged, and report the blocker
- the report to end with: what changed, the PR or merge commit, check results, gates passed, decisions made, anything left over

## 4. Keep it moving

Each time a worker finishes:

1. Confirm the merge on the default branch yourself, and that its checks pass there. If the merge broke it, fixing or reverting that comes before new work.
2. If the worker stopped short, send it one follow-up with what it was missing. If it is still stuck, mark the ticket blocked.
3. Launch any **Next** ticket that is now takable.

Done when every takable ticket is merged or blocked and no worker is running.

## 5. Morning summary

Report in the main thread:

- **Merged**: each ticket, what changed, and its PR or commit
- **Blocked or skipped**: each ticket, why, where any partial work lives, and the exact question the user needs to answer
- **Access used**: every gate passed without asking, including hooks bypassed and reviews skipped
- **Worth a look**: decisions made on the user's behalf and risky changes
- **State of the default branch**: the latest check results
