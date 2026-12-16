---
name: fixor-tasks
description: Work tasks in Fixor. List the person's tasks and the queue, create a task, claim it, assign it, start, block, resume and complete it, comment, attach files, add dependencies, change its due date and read the supervision counts. Load for any question about tasks, tareas, pendientes, asignar, tomar, la cola, la bandeja, vencidas or supervisión.
compatibility: "Requires the Fixor MCP server. Uses the erp_tasks_* tools and erp_notifications_list. Also uses the generic erp_commands_* tools."
metadata:
  author: Fixor
  version: 0.3.2
---

# Working tasks with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change, and a decision only the person's roles allow.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What tasks hold

A **work task** (tarea) is delegated work with one **executor** (ejecutor) at a time: a user, or an agent acting for a user. It links the documents it is about, such as a quote or a procurement requirement, but never carries their prices or costs. Assigning a task never moves ownership of a linked document. Each task has a **task type** (tipo de tarea): `general`, a company type named `company.<slug>`, or a system type such as the **buyer task** (`procurement.cover_requirement`). An unassigned task waits in its type's **queue**. Name a queue to the person by its area, such as Almacén or Compras, and call its tasks sin asignar (unassigned), never cola, even when the person says cola. A `general` task has no queue, so it always has an executor. A task is **overdue** (vencida) when it is open and past its `due_at`. Every status change, assignment, link, dependency, new due date or escalation moves the task's `version`. A comment or a file does not. A person may link a document in Fixor, and Fixor escalates an overdue task by itself, so a `version_conflict` can arrive with no step you saw.

| Status | Spanish | Moves to | With |
|---|---|---|---|
| `unassigned` | Sin asignar | `pending` | `erp_tasks_claim`, `erp_tasks_assign` |
| `pending` | Pendiente | `in_progress` | `erp_tasks_start` |
| `pending` | Pendiente | `unassigned` | `erp_tasks_assign` with `to: null`, only for a task with a queue |
| `pending`, `in_progress` | | `completed` | `erp_tasks_complete` |
| `in_progress` | En curso | `blocked` | `erp_tasks_block` |
| `blocked` | Bloqueada | `in_progress` | `erp_tasks_resume` |
| `completed`, `cancelled` | Completada, Cancelada | | Finished. A person with `tasks:reopen` reopens one (see the rules below). |

A reassignment keeps the status, so started work stays started. A blocked task is resumed before it is completed.

## Flows

### See what is waiting

1. List the person's tasks with `erp_tasks_list`. View `mine` (the default) is what the person or you hold. Filter with `status`, `priority`, `overdue: true` or `due_before`. `open: true` keeps only open tasks, and `order: "due"` lists the tasks that have a due date, soonest first. View `created` is what the person or you opened.
2. List what the person may take with view `queue`.
3. Read one task with `erp_tasks_get`: status, executor, `version`, linked documents, dependencies, comments, files and history. Pass `events: ["assigned"]` to see who reassigned it, when and why.
4. To find the tasks about one document, call `erp_tasks_list` with `entity_type` and `entity_id`. Use view `all`, `created` or `queue`. View `mine` returns only the tasks the person or you hold.
5. Unread task notifications come from `erp_notifications_list`, in `fixor-workflow`.

### Create a task

1. Find the company with `erp_list_companies`.
2. Confirm with the person: title, executor or queue, priority, due date and linked documents.
3. Create it with `erp_tasks_create`. A `general` task needs an `executor` with a `user_id` (`executor_or_queue_required` otherwise). Leave `executor` out of a company type to put the task in its queue. A company type may have no queue either. Then it also needs an `executor`, and leaving it out answers `executor_or_queue_required`. A `template_id` fills every field you leave out.
4. Link the documents in `links`, each with `entity_type`, `entity_id` and a `relationship`: `origin`, `related` or `result`. The origin is fixed once the task exists.

### Claim and work a task

1. List the queue with `erp_tasks_list` and view `queue`.
2. Confirm with the person, then claim it with `erp_tasks_claim`. It needs no `expected_version`. The person becomes the executor.
3. Read it with `erp_tasks_get` for its `version`, confirm, and start it with `erp_tasks_start`.
4. When the work cannot go on, such as while a person approves a purchase order, block it with `erp_tasks_block` and a `reason`. Resume it with `erp_tasks_resume` when the wait is over. Read the task before each step for its current `version`.

### Complete a task

1. Upload each file of evidence first with `erp_organization_upload_attachment` (`fixor-masters`).
2. Read the task with `erp_tasks_get` for its `version` and its open dependencies.
3. Confirm with the person what was done and which files prove it.
4. Complete it with `erp_tasks_complete`: a `result` of up to 1000 characters and up to 10 `attachment_ids`. A file already on the task is reused.
5. A buyer task never completes with this tool (`task_completed_by_process`). It completes by itself once purchase orders cover its requirement. Load `fixor-procurement` to draft, submit and issue the order.

### Hand a task on

1. Read the task with `erp_tasks_get` for its `version`.
2. Confirm with the person who gets it and why.
3. Assign it with `erp_tasks_assign`. `to` is an object, `{"user_id": 42}`, or `null` to send a pending task back to its queue. A bare user id is `invalid`. Add `agent_principal` to `to` to give the task to an agent acting for that user. Giving it to another user needs a `reason` and the `tasks:assign` permission.
4. Fixor has no tool that lists people. Take a `user_id` from a task's executor or creator, or from the executors `erp_tasks_supervision` counts. When you have none, ask the person to assign the task in Fixor.

### Comments, files and dependencies

- Comment with `erp_tasks_comment`: a `body` and up to 10 `attachment_ids`. It needs no `expected_version` and never conflicts with the executor's work.
- Put an uploaded file on a task with `erp_tasks_attach`, as `kind` `evidence` or `document`, with an optional `note`.
- Make a task wait for another with `erp_tasks_add_dependency` and `depends_on_task_id`. A mandatory dependency (the default) stops completion while the other task is open. It never stops starting, blocking or resuming. Remove one with `erp_tasks_remove_dependency`. Both need the task's `version`, and both work only on a task you hold or opened (`missing_permission` otherwise).

### Change the due date

1. Read the task with `erp_tasks_get` for its `version` and `due_at`.
2. Confirm the new date and the reason with the person.
3. Reschedule it with `erp_tasks_reschedule`: a new `due_at`, or `null` for none, and a `reason`. Reminders and escalations start over for the new date. You reschedule only a task you hold or opened (`not_executor` otherwise). For any other task, ask the person to change the date in Fixor.

### Supervise

- Read the open work with `erp_tasks_supervision`: per queue the open, unassigned, overdue, blocked and critical tasks and the oldest overdue one, and per executor the open, overdue and blocked tasks. It needs `tasks:supervise`.
- List every task of a company with `erp_tasks_list` and view `all`, which needs `tasks:assign` or `tasks:supervise`. Add `overdue: true` or `executor_user_id` to narrow it.

## Tools

| Tool | Does |
|---|---|
| `erp_tasks_list` | List tasks by view: mine, queue, created or all, with filters |
| `erp_tasks_get` | Read one task with its `version`, links, dependencies, comments, files and history |
| `erp_tasks_create` | Open a task for someone or for its type's queue |
| `erp_tasks_claim` | Take an unassigned task from a queue |
| `erp_tasks_assign` | Give a task to someone, or back to its queue |
| `erp_tasks_start` | Move a pending task you hold to in progress |
| `erp_tasks_block` | Mark a task in progress as blocked, with a reason |
| `erp_tasks_resume` | Move a blocked task back to in progress |
| `erp_tasks_complete` | Complete a task with what was done and its evidence |
| `erp_tasks_comment` | Comment on a task, with files |
| `erp_tasks_attach` | Put an uploaded file on a task as evidence or a document |
| `erp_tasks_add_dependency` | Make a task wait for another task |
| `erp_tasks_remove_dependency` | Remove a dependency of a task |
| `erp_tasks_reschedule` | Give a task a new due date, or none, with a reason |
| `erp_tasks_supervision` | Count open work per queue and per executor |

## Rules of this context

- **Who may act.** Only the executor starts, blocks and resumes a task. The executor or the creator completes it, adds or removes a dependency and reschedules it. You reschedule, and add or remove dependencies, only on a task the person holds or created. A person with `tasks:assign` does it for any task in Fixor. Anyone who may read a task comments on it and attaches files.
- **Created means opened by the person.** The creator is the person, whether they opened the task in Fixor or through you with `erp_tasks_create`. You complete or reschedule such a task as they may. On a task another person opened and does not hold, those steps answer `not_executor`.
- **You work the person's own task.** When the person holds a task, you start, block, resume and complete it with the tools above after they confirm each change. Do not assign it to an agent principal first. When another person holds it, your steps on it answer `not_executor`. Tell the person who has it.
- **Reopening and cancelling** have no dedicated tool. Reopen a finished task with `tasks.reopen_task`, which needs `tasks:reopen`, and cancel an open one with `tasks.cancel_task` and a reason, both through `erp_commands_run`, only when the person asks.
- **Supervisors** read `erp_tasks_supervision` and view `all`. A supervisor hands on the tasks of a person who leaves a company, in Fixor or with `tasks.release_tasks_of_user` through `erp_commands_run`. Run it only when the supervisor asks.
- `task_already_assigned` on a claim names who holds the task. When that is you, the claim already worked. Otherwise tell the person who has it.
- `not_eligible` means the user may not work tasks of this type, such as a buyer task without `procurement:buy`. Name the permission and suggest someone who has it.
- `reason_required` means a reassignment to another user needs a reason. Ask the person for one. A block or a reschedule without a `reason` answers `invalid`, because both tools require it.
- `task_type_system_only` means only Fixor opens tasks of this type. Do not create it by hand.
- `dependency_open` names the open tasks this one waits for. Report them and ask whether to wait or remove the dependency.
- `dependency_cycle` returns the path that would close a loop. Show it and do not add the dependency.
- `task_transition_not_allowed` means the task's status does not allow the step, or the task already has that executor. Read the task and report its status.
- `task_not_open` means the task is completed or cancelled.
- `attachment_not_visible` means you may not read that file. `attachment_already_on_task` means it is there already. Report it as done.
- Due dates are ISO 8601 instants, such as `2026-11-12T17:00:00-05:00`. Ask for the time zone when the person gives only a day.

## Examples

**Español.**

> Persona: La tarea TSK-0388 de revisión técnica pasa al viernes, el proveedor no ha enviado la ficha.
>
> Llamas a `erp_tasks_list` con view `mine` y encuentras la TSK-0388. Llamas a `erp_tasks_get`: estado `in_progress`, el ejecutor eres tú (la tomaste del área de Compras para la persona), versión 5, vence el miércoles 11 a las 17:00.
>
> Tú: Cambio el vencimiento de la TSK-0388 del miércoles 11 al viernes 13 a las 17:00, con el motivo "El proveedor no ha enviado la ficha técnica". ¿Confirmas?
>
> Persona: Sí, y déjala bloqueada hasta que llegue.
>
> Llamas a `erp_tasks_reschedule` con `expected_version` 5 y un `request_id` nuevo. Fixor responde `applied`, versión 6.
>
> Tú: Listo, vence el viernes 13. Ahora la bloqueo con el motivo "Esperando la ficha técnica del proveedor". ¿Confirmas?
>
> Persona: Sí.
>
> Llamas a `erp_tasks_block` con `expected_version` 6 y otro `request_id`. Fixor responde `applied`, versión 7.
>
> Tú: La TSK-0388 queda bloqueada. Avísame cuando llegue la ficha y la reanudo.

**English.**

> Person: Take the next buyer task and get it moving.
>
> You call `erp_list_companies` (one company) and `erp_tasks_list` with view `queue`: TSK-0412, "Cover requirement REQ-0098", priority high, due Nov 12.
>
> You: TSK-0412 asks to buy for requirement REQ-0098, due Nov 12. I will claim it and start it for you. Go ahead?
>
> Person: Yes.
>
> You call `erp_tasks_claim` with `request_id` `claim-tsk0412-a91c`. Fixor answers `applied`. You call `erp_tasks_get`: status `pending`, version 2. You call `erp_tasks_start` with `expected_version` 2 and a new `request_id`. Fixor answers `applied`, version 3.
>
> You: TSK-0412 is yours and in progress. It completes by itself once a purchase order covers REQ-0098. Shall I draft the order?

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.
