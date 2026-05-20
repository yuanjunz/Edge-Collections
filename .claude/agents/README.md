# Edge-Collections Agent Team

Agent role definitions for a coordinated team that researches, designs, implements, and
delivers work on the Edge-Collections project (an Edge extension replacing Microsoft Edge
Collections).

## Roles

| Role         | Model  | Job                                                                      |
| ------------ | ------ | ------------------------------------------------------------------------ |
| `lead`       | Opus   | Spawned by the user (meta-lead). Plans, dispatches, decides, escalates.  |
| `researcher` | Opus   | Investigations, competitive analysis, tech selection. Docs only.         |
| `implementer`| Opus   | Writes design docs, product code, bug fixes. Opens PRs.                  |
| `tester`     | Opus   | Test design, test code, runs tests, reports results.                     |
| `reviewer`   | Opus   | Reviews docs and code. May run dev server / browser to verify.           |
| `gater`      | Opus   | Acceptance gate at every stage. Verifies completion, signoff, evidence.  |

The human user sits above `lead` as the final arbiter. The user only talks to `lead`;
`lead` manages the others.

## Linear delivery flow

Each delivery unit walks this chain. Lead may short-circuit (e.g., pure-doc work stops
after `research` + `deliver`).

```
research        researcher → reviewer → revise loop → gater
   ↓
design          implementer → reviewer → revise loop → gater
   ↓
test-design     tester → reviewer → revise loop → gater
   ↓
test-implement  tester (failing tests) → reviewer → revise loop → gater
   ↓
implement       implementer (make tests pass) → reviewer → revise loop → gater
   ↓
verify          gater runs full test suite + checks requirements coverage
   ↓
deliver         gater final check → lead PushNotification to user
```

Every stage has a `gate` checkpoint. Lead creates the gate as a separate task with
`blockedBy` set to the work task.

## Task metadata conventions

All counters and signoffs live in `task.metadata`, not in chat. Gater and lead read
metadata, never scrollback.

| Key                    | Type     | Written by   | Meaning                                              |
| ---------------------- | -------- | ------------ | ---------------------------------------------------- |
| `stage`                | string   | lead         | `research` \| `design` \| `test-design` \| ...       |
| `reviewer_signoff`     | string   | reviewer     | `approved` \| `changes_requested`                    |
| `review_round`         | number   | reviewer     | Current revise round (1..5).                         |
| `gate_round`           | number   | gater        | Current gate attempt (1..3).                         |
| `last_review_severity` | string   | reviewer     | `blocking` \| `nit`. Only `blocking` blocks signoff. |
| `escalations`          | array    | escalator    | Append `{round, type, reason, tried, decision}`.     |
| `escalation_status`    | string   | lead         | `lead_pending` \| `user_pending` \| `resolved`       |
| `original_owner`       | string   | lead         | First responsible agent; restored on gate failure.   |

## Upper limits

- **Revise rounds:** 5. If round 5 still has `blocking` issues → escalate to lead.
  If only `nit` remains → auto-approve, nits become follow-up tasks.
- **Gate rounds:** 3. If gate fails 3x → escalate to lead.
- Counters are **independent per task** and do not share across stages.

## Escalation protocol

When a limit is hit:

1. Responsible agent appends to `metadata.escalations` with reason + what was tried.
2. Sets task to `in_progress` (not `completed`/`failed`).
3. Sends `SendMessage` to `lead` with `summary: "escalation: <task-id>"`.
4. Goes idle. Waits.
5. Lead investigates; if lead cannot decide within project goals, lead sets
   `escalation_status: user_pending`, `PushNotification`s the user, and waits.

## Gate-failure rollback

On gate failure:

- Task status flips back to `in_progress`.
- `owner` is reset to `metadata.original_owner` (the agent who first worked the task).
- `metadata.gate_round` increments.
- Reviewer signoff is cleared (`reviewer_signoff` removed, `review_round` reset).

## PushNotification policy

Lead notifies the user **only** when:

- An escalation reaches the user (`escalation_status: user_pending`).
- A `deliver` task completes successfully.

No progress chatter, no per-stage updates.

## Git / PR ownership

- `implementer`: commits + pushes to feature branches. Opens PRs.
- `lead`: merges or hands PR URL to user for merge.
- `gater`: read-only on git. Verifies state, never changes it.
- `reviewer`: may `git checkout` to run code locally, never commits.
- `researcher` / `tester`: commit their own docs/tests, no product code edits.

## Project goal anchor

Authoritative goal lives in `/CLAUDE.md` → Project section. All agents read it on every
non-trivial decision. Lead uses it to judge "is this within project goals?" before
escalating to user.

## User guidance
开新会话 → TeamCreate → Agent spawn lead（subagent_type: lead）→ 跟 lead 对话。其他 5 个角色让 lead 在需要时 spawn。
