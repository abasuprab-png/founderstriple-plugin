# Connecting FoundersTriple

Use this when FoundersTriple's tools are missing. App menus change, so describe the path in general terms and point the owner to their app's own help if the wording differs.

**Connector address:** `https://founderstriple.com/mcp`
**Setup guide:** https://founderstriple.com/connect

The owner signs in with the FoundersTriple account that holds their Business Profile. Nothing needs to be copied or pasted besides the address.

- **Claude:** add FoundersTriple from the directory if it's listed there. Otherwise add a custom connector with the address above and sign in. The FoundersTriple plugin installs the connector and this skill together.
- **ChatGPT:** add FoundersTriple from the app or plugin directory if it's listed there. Otherwise add it as a custom app with the address above (this may need developer mode, depending on the plan) and sign in. Then select FoundersTriple in a chat.
- **Gemini:** eligible personal accounts can add a custom app with the address above under Connected Apps.
- **Coding and work agents** (Codex, Cursor, GitHub Copilot, VS Code and others): add the address as a remote MCP server, or install the FoundersTriple plugin, and sign in when prompted.

Apps that support MCP skills also receive this skill from the connector itself. After connecting, start again with `workspace_get_overview`.

Connecting an AI assistant comes with FoundersTriple's paid plans. If the owner has no FoundersTriple account yet, the Free Checkup at https://founderstriple.com runs one free baseline across all four AI assistants, in FoundersTriple itself.
