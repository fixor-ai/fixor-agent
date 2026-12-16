# Connect Fixor

Part of `fixor-workflow`. Read it when no Fixor tool is available, or when the person asks how to connect Fixor.

The person adds Fixor once, in their own app. You cannot add it for them from a chat. Fixor then opens a page where they sign in and approve.

- **Claude on the web or Claude Desktop.** In Claude, open Customize, then Connectors, and add a custom connector with the URL `https://app.fixor.ai/mcp`, or their own Fixor address followed by `/mcp`. Choose OAuth as the sign-in method, then "Your own OAuth client" with the client id `fixor-claude` and no secret. Then connect, sign in to Fixor and approve. On a Team or Enterprise plan, an owner adds the connector for the organization first, and each person then connects.
- **A coding assistant.** The kit's README has the line for each one, such as `claude mcp add --transport http --client-id fixor-claude-code fixor https://app.fixor.ai/mcp` for Claude Code.

Give the person the steps for the app they use and stop. If Fixor refuses the client id, their Fixor contact enables it. Never ask for a password or a token in the chat.
