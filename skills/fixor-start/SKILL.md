---
name: fixor-start
description: Start an ordinary working day in Fixor. Reads who the person is, their companies, the decisions that wait on them (quote, purchase order, requisition, stock adjustment and credit override approvals their roles allow), their overdue and due tasks, their unread notifications and the tasks they may claim; says in two or three sentences what waits, and offers the single most useful next job with one yes-or-no question. Writes nothing. Load when the person asks what is pending, what they have today or where to start, such as "¿qué tengo pendiente?", "¿qué hay para hoy?" or "¿por dónde empiezo?", or runs /fixor:fixor-start. A greeting alone does not load it. For a new store, load fixor-setup-store instead.
compatibility: "Requires the Fixor MCP server. Uses organization_whoami, erp_queries_run, erp_tasks_list and erp_notifications_list. Writes nothing."
metadata:
  author: Fixor
  version: 0.3.1
---

# Starting the day with Fixor

This skill reads what waits on the person and offers one job. It changes nothing in Fixor. Follow `fixor-workflow` for everything else, and load the skill of the job the person accepts. `fixor-setup-store` is the entry for a new store; this skill is the entry for an ordinary day.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## Read what waits

Make these reads back to back, with no text between them. When the host defers Fixor's tools, load `organization_whoami`, `erp_queries_run`, `erp_tasks_list` and `erp_notifications_list` by those exact names in one search first. Read the first page of each list only.

0. **The language of the reply.** Note the language the person asked in. The reads below may answer in another language, and the reply is still in the language the person asked in.
1. **Who.** Call `organization_whoami`: the person's name, user id, roles, time zone (`user.timezone`) and the companies (empresas) they act in.
2. **Decisions that wait on them.** Run `organization.list_waiting_approvals` through `erp_queries_run`, once. With no input it reads every company the person acts in; when the person names a company, pass its `company_id`. It answers a document with three members:
   - `counts`: how many documents of each kind wait on the person: `quote` (aprobación de cotización), `purchase_order` (aprobación de orden de compra), `requisition` (aprobación de requerimiento), `inventory_adjustment` (aprobación de ajuste de inventario) and `credit_override` (excepción de crédito).
   - `approvals`: the 20 oldest requests, oldest first. Each row gives its `kind`, `company_id` and `company_name`, `document_id`, `number`, `party`, `amount` and `currency`, `requested_at`, `requested_by` (the name of the person who asked), `reasons` and the `command` that decides it. `number`, `party`, `amount` and `currency` can be null. A credit override has no number of its own: its `number` is the number of the sales order it is for, and its `document_id` is the override's id. Name it as the order's, such as "the credit override on order OV-1204".
   - `truncated`: true when more documents wait than `approvals` holds. Give the counts, and when the person asks for more, run the query again with `kinds` or `company_id` to narrow it.

   Fixor returns a row only when the person may take that decision now: their roles, their level and their own requests are already applied, so never filter the rows yourself. An answer of `denied` with `missing_permission` means that no approval waits on the person: count every kind as zero and go on with the other reads. `denied` with `not_company_member` means the person does not act in the company you passed: tell them, and run the query again without `company_id`.
3. **Their tasks.** Call `erp_tasks_list` with `view` `mine` and `overdue` true. Then call it with `view` `mine`, `open` true, `overdue` false, `order` `due` and `due_before`: the open tasks not yet overdue that fall due before the bound, soonest first, so no overdue task counts twice.
   - `due_before` keeps tasks due strictly before it. Fixor's assistant stores a task given only a day at 23:59:59 of that day in the organization's zone (`organization.timezone`), so when the person's zone differs, a task can fall on the next or the previous day in theirs. `organization_whoami` answers `user.timezone`, the zone the person's task screens show dates in: set `due_before` to 00:00:00 of tomorrow in that zone, such as `2026-12-16T00:00:00-05:00`, and call these tasks "due today". When you do not know the current date, skip this second read.
   - When a list has a `next_cursor`, say "at least" with the number of tasks you read.
4. **Their notifications.** Call `erp_notifications_list` with `unread` true.
5. **Unassigned tasks they may take.** Call `erp_tasks_list` with `view` `queue`. `queue` is only the API's name for this view: to the person, these tasks are unassigned (sin asignar), and each belongs to an area, such as Almacén or Compras. Never call the view or the area a queue (cola), in any language.

A read that answers `denied` or `missing_scope` drops that signal: leave it out of the reply, and name a missing scope only when every read answered it. A company whose domain answers `authority_connector` or `authority_external` keeps that record in another system: leave it out too. Count only what a read returned.

## Rank what waits

Rank every item by these rules, in order. The first item is the job you offer.

1. A decision of step 2 that waits on the person ranks above everything else, because other people wait on it. Among decisions, keep the order of `approvals`: the oldest `requested_at` first.
2. Then a task they hold that is overdue (vencida), the most overdue first; on a tie, the higher priority.
3. Then a task they hold that is due today, the earliest due first.
4. Then an unread notification, the newest first.
5. Then an unassigned task they may take, the higher priority first, then the oldest.

Never reorder the list by your own sense of what matters, by customer or by amount outside these rules.

## Say what waits and offer one job

Write two or three sentences in the language of the person's message that asked what waits. Fixor's records, the task titles and this skill's Spanish example may be in Spanish: an English question still gets an English answer, with the records' names and titles quoted as they are. Open in that language too: "Good morning" to a question in English, "Buenos días" to one in Spanish.

- The counts that are not zero, each with its kind, such as "2 quote approvals, 1 overdue task and 3 unread notifications". Name documents the way the person's organization does, in the language of the person's message: a sales order may be its customer's purchase order, "orden de compra" in Spanish.
- The first item by name: its document number or task title, and its date as the row gives it, such as "asked for on Monday" for an approval. Name its company when the person acts in more than one. A row whose `number` is null, such as a stock adjustment, is named by its kind, its company and who asked.

Then end with one yes-or-no question that offers that item as a job, such as "Do you want to start with the overdue task, "Llamar a Acme por la entrega"?". Ask nothing else in that message.

- **Yes:** load the skill of the job (table below), as `fixor-workflow` says in "When one skill loads another". Pass the company and the item: for a decision, the row's `document_id`, `number` and `command`; for a task, its id. Writes in that flow still need their own confirmation: the yes to this offer is not a yes to any change. When the job hands back `done` or `declined`, end it as `fixor-workflow` says in "End a job", with the offer of the next item as its one next action. When it hands back `waiting`, `refused` or `done_in_part`, close with the job's own next action, as "End a job" says, and offer the next item in the following message.
- **No:** offer the next item once, with the same kind of question. After a second no, stop and ask what the person wants to do. Declining an offer is not a declined job: nothing started, so write no closing for it.
- **Nothing waits:** say so in one sentence and ask what they want to do.

| First item | Skill to load |
|---|---|
| Quote approval | `fixor-sales` ("Decide an approval"), with the row's `document_id` as the quote's id |
| Purchase order or requisition approval | `fixor-procurement` |
| Stock adjustment approval | `fixor-inventory` |
| Credit override | `fixor-credit` |
| A task, or a notification about one | `fixor-tasks`, then the skill of the task's linked document |

## Rules

- Write nothing. This skill only reads; it never claims, starts, completes or approves.
- Name only what a read returned. Never estimate a count past what you read: when a list you stopped reading has a `next_cursor`, say "at least" with the count you found, such as "at least 12 overdue tasks".
- Show no customer or supplier data beyond what the reply needs: the document number, the party's name and the amount.

## Examples

**Español.**

> Persona: Buenos días, ¿qué tengo pendiente?
>
> Llamas a `organization_whoami` (Luis Paredes, almacenero, empresa Distribuidora Sur) y `erp_queries_run` con `organization.list_waiting_approvals` responde `denied` con `missing_permission`: ninguna aprobación espera por él. `erp_tasks_list` con `overdue` no devuelve nada; con `open` true, `overdue` false, `order` `due` y `due_before` al inicio de mañana en su zona (`user.timezone`, America/Lima) devuelve la tarea "Recibir OC-0388". Con `view` `queue` devuelve tres tareas de picking.
>
> Tú: Buenos días, Luis. Hoy vence una tarea tuya, "Recibir OC-0388", y hay tres tareas de picking sin asignar en tu área. ¿Empezamos con la recepción de la orden de compra OC-0388?
>
> Persona: No, después.
>
> Tú: ¿Quieres tomar la primera tarea de picking, la del pedido OV-1204?

**English.**

> Person: Morning. What do I have pending?
>
> You call `organization_whoami` (Ana Ruiz, sales manager, company Ferretería Andina), then `erp_queries_run` with `organization.list_waiting_approvals`: `counts` gives two quotes, and `approvals` lists Q-0231 (Acme, USD 18,400, asked for on Monday by Pedro Salas) and Q-0240 (Minera Los Andes, USD 6,250, asked for yesterday). `erp_tasks_list` returns one overdue task, "Llamar a Acme por la entrega", and `erp_notifications_list` two unread notifications.
>
> Her records are in Spanish, but she asked in English, so you answer in English.
>
> You: Good morning, Ana. Two quotes wait for your approval, you have one overdue task and two unread notifications. The oldest request is Q-0231 for Acme, USD 18,400, which Pedro Salas sent for approval on Monday. Do you want to start with Q-0231?
>
> Person: Yes.
>
> You load `fixor-sales` and follow "Decide an approval" with the row's `document_id`: `erp_sales_read_quote_draft` shows the pending version, its reason (a margin below 12% on line 2) and its total.
>
> You: Q-0231 for Acme, USD 18,400, needs approval because line 2 is below the 12% margin. Pedro Salas asked for it on Monday. Do you approve it or decline it?

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.
