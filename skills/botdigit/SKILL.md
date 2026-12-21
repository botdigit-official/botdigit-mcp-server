---
name: botdigit
description: Official BotDigit Work OS & Freelance Project Skill. Use for "/botdigit status", "/botdigit milestones", "/botdigit link", "/botdigit submit", or when the user asks to manage BotDigit tasks, check project or milestone status, search freelance gigs, stage proposal drafts, link git commits to milestones, check the AI work queue, or submit contract milestone deliverables.
tools:
  - botdigit_search_projects
  - botdigit_get_project
  - botdigit_stage_proposal_draft
  - botdigit_list_my_bids
  - botdigit_list_proposal_drafts
  - botdigit_approve_proposal_draft
  - botdigit_list_messages
  - botdigit_get_thread
  - botdigit_stage_message_draft
  - botdigit_list_contracts
  - botdigit_get_contract
  - botdigit_submit_deliverable
---

# BotDigit Autonomous Work OS Guide for Antigravity

When working on a BotDigit-connected workspace or freelance project, follow this operational protocol:

## 0. /botdigit Actions (project, milestone and deliverable workflows)

Tools may be listed with a `botdigit_` prefix or without it, depending on the client; use whichever name is present.

Use the BotDigit MCP tools. If a tool answers that sign-in is needed, tell the user to open
Plugins > Installed > BotDigit and sign in; do not ask for a token in chat.

Read the first word after `/botdigit` as the action. With no action, run `status`.

### Find the project

1. If the user named a project, use it.
2. Otherwise call `list_my_projects`. One active project: use it. Several: list them and ask which one.
3. Remember the choice for the rest of the conversation.

### Actions

**status**: call `get_project_status`. Report the project state, the current milestone, its due
date and what is still open, in a few lines.

**milestones**: call `get_milestones`. Show each milestone with its status, amount and due date,
current one first.

**link** (link a commit): get the commit with `git log -1 --format='%H %s'` unless the user gave
one. Find the current milestone with `get_milestones`, then call `link_commit_to_milestone`.
Report the milestone it was linked to.

**submit** (submit a deliverable):
1. Call `get_milestones` and pick the current milestone. Confirm it with the user.
2. Gather the evidence: the branch, the commits since the last submission (`get_git_activity`),
   and any preview URL the user gives.
3. Show the user the summary you will send, and wait for them to approve it.
4. Call `submit_deliverable`. Tell the user the client reviews it in BotDigit; payment is
   released by a person there, never by this skill.

### Rules

- Never submit a deliverable or change a milestone without the user's approval in this chat.
- Contracts, payments and escrow releases are confirmed by a person in the BotDigit app. Do
  not promise or attempt them.
- Quote tool errors as they are, and say which action failed.

## 1. Discovering Tasks & Work Queue
- When the user asks: *"What should I work on?"* or *"What are my BotDigit tasks?"*:
  1. Call `botdigit_search_projects` with `{ limit: 10 }` to check active projects.
  2. Inspect the project details via `botdigit_get_project` to obtain the technical requirements.

## 2. Staging Proposals with Human-in-the-Loop Safety
- **CRITICAL**: Never submit a binding legal bid directly. Always call `botdigit_stage_proposal_draft`.
- The draft will be held in `pending_approval` state for human review on the BotDigit dashboard (`botdigit.com/dashboard`).
- Inform the user: *"I have drafted a proposal for project '[Title]' with a bid of $X. You can review and approve it at botdigit.com."*

## 3. Git Branch & Commit Synchronization
- When starting work on a task:
  - Recommended branch format: `feat/bd-<task_id>-<slug>`
  - Reference the task ID in git commit messages: `feat(scope): BD-<id> <description>`
  - When submitting PRs or deliverables, invoke `botdigit_submit_deliverable` with the pull request link and test instructions.

## 4. Milestone Deliverable Submission
- When a milestone is ready for review:
  1. Verify all tests pass.
  2. Call `botdigit_submit_deliverable` with `{ milestone_id, work_summary, attachment_urls: [pr_url] }`.
  3. The client will be notified to review the deliverable and release the funded escrow.
