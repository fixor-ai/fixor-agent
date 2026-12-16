# Fixor agent kit

Turn Claude, or your coding assistant, into an expert at operating your company with Fixor.

[Leer en español](README.es.md)

The kit has two parts. Fixor's MCP server gives the assistant tools over your company: quotes, sales orders, stock, purchase orders, dispatch, returns and tasks. The skills in this repository teach the assistant how to use them: the order of each flow, what to confirm with you, and when to stop because your role does not allow a step.

## Install

You need a Fixor account. Every app connects to `https://app.fixor.ai/mcp` and opens a Fixor page where you sign in and approve.

### Claude on the web or Claude Desktop

1. Add Fixor as a connector. In Claude, open **Customize > Connectors**, choose **Add**, then **Add custom connector**. Enter `https://app.fixor.ai/mcp` and choose **Continue**. As the sign-in method, choose **OAuth**, then **Your own OAuth client**, and enter the client id `fixor-claude`. Leave the secret blank. Choose **Add**, then **Connect**: a Fixor page opens where you sign in and approve.

   On a Team or Enterprise plan, an owner adds the connector once in **Organization settings > Connectors**, and each member then connects it in **Customize > Connectors**. If Fixor does not accept the client id, ask your Fixor contact to enable Claude.

2. Add the skills. Open **Customize > Plugins**, choose **Add**, then **Add marketplace**, enter `fixor-ai/fixor-agent`, and install the **fixor** plugin. The plugin page lists a Fixor connector of its own, which is the one Claude Code uses: leave it as it is, because step 1 already connects Fixor.

   Skills need code execution. Turn on **Create and edit files** in **Settings > Capabilities**; on a Team or Enterprise plan, an owner allows skills for the organization.

3. Start a new conversation and ask "What do I have pending today?".

The plugin is saved to your Claude account, so Claude Code and Cowork get it too.

### A coding assistant

#### Claude Code

Install the plugin, which carries the skills and the server:

```bash
claude plugin marketplace add fixor-ai/fixor-agent
```

```bash
claude plugin install fixor@fixor-agent
```

Or install the skills and connect the server yourself:

```bash
npx skills add fixor-ai/fixor-agent -g
```

```bash
claude mcp add --transport http --client-id fixor-claude-code fixor https://app.fixor.ai/mcp
```

#### Gemini CLI

Install the extension, which carries the server and the entry skill:

```bash
gemini extensions install https://github.com/fixor-ai/fixor-agent
```

#### Other assistants

Install the skills for every assistant on this computer, in every project:

```bash
npx skills add fixor-ai/fixor-agent -g
```

Then add the server `https://app.fixor.ai/mcp` in the assistant's MCP settings, and ask your Fixor contact to enable your assistant. An assistant that supports OAuth Client ID Metadata Documents signs in on its own once Fixor allows its host. For any other assistant, Fixor registers a client and gives you its id.

## Before your first question

- The assistant acts as you. It can read and change only what your Fixor role allows.
- It asks you before every change and shows what it will send.
- It can approve, validate or decide what your role lets you decide in Fixor, when you ask it to. It cannot decide what your role does not allow, and Fixor refuses it to approve what you made or asked for yourself unless your role or your organization allows that.

Then ask, for example: "What do I have pending today?", "Which quotes are waiting for approval?" or "Register the RFQ in this email and build a quote for it."

## Skills

| Skill | Teaches |
|---|---|
| `fixor-workflow` | The rules every change follows, how to connect, and which skill to load |
| `fixor-start` | The start of your day: what waits on you, and the one job to begin with |
| `fixor-sales` | Customer RFQs, quotes, approvals, acceptances, sales orders |
| `fixor-procurement` | Suppliers, requisitions, supplier RFQs, purchase orders |
| `fixor-inventory` | Stock, receipts, transfers, counts, lots, picking and packing |
| `fixor-dispatch` | Dispatch orders, shipments, trips, schedules, incidents |
| `fixor-after-sales` | Customer cases and returns |
| `fixor-tasks` | Work tasks |
| `fixor-document-templates` | How quotes and orders look as PDFs: build a template from your own sample, headers, footers, logo |
| `fixor-masters` | Products, customers, companies, warehouses and shared records |
| `fixor-accounting` | A company's books: configuration, journal entries, ledger, trial balance, posting monitor |
| `fixor-billing` | Invoices, credit and debit notes, payment terms and sends of a company's sales |
| `fixor-fixed-assets` | A company's fixed asset register: assets, the monthly depreciation, disposals, reconciliation |
| `fixor-management-accounting` | A company's management accounting: movements, results by cost center and profit center, exceptions, reassignments, reconciliation with the ledger, drivers and the monthly allocation runs |
| `fixor-finance` | Receivables and payables: what is owed, aging, supplier invoices, payment holds, treasury, payment runs and collections |
| `fixor-assistance` | The assistant's findings in a company's books, why a figure changed, and the policy sources it quotes |
| `fixor-credit` | Customer credit: blocked orders, limits, available credit and override requests |
| `fixor-banking` | Bank reconciliation: statement imports, lines, proposed matches, movement requests and the reconciliation at a cut-off |
| `fixor-setup-store` | Setting a new store up by chat |
| `fixor-import-catalog` | Loading many records from a file, with a dry run first |
| `fixor-cut-over` | Moving a company's balances and open work to Fixor on one date: the plan, batches, rehearsal, reconciliation and signed record |
| `fixor-migrate-erp` | Moving master data from NavaSoft, SAP Business One or Odoo |

## Contributing

This repository is published from Fixor's main repository and takes no pull requests. Every release overwrites it. Report a problem to your Fixor contact.
