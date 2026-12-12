# FoundersTriple for your AI

See who ChatGPT, Claude, Google Gemini and Perplexity recommend instead of you, and take the lead before your market locks in. This plugin runs FoundersTriple from the AI assistant you already use: it connects your assistant to your FoundersTriple account and teaches it the six steps, from your AI answers baseline to the coverage that changes them.

## Questions it answers

Ask the way you would ask a colleague:

- "What does ChatGPT say when customers ask about companies like ours?"
- "Why do our competitors show up in AI answers and we don't?"
- "Which customer questions name no clear leader yet?"
- "What position could we own, and what proof would we need?"
- "Write a press release / a reporter pitch / a LinkedIn post from our Positioning Plan."
- "Which publications do AI assistants cite in our market, and which should we pitch first?"
- "Has anything changed since our last baseline?"

If you came here looking for AI visibility, GEO or AEO: FoundersTriple measures how AI assistants answer your customers, then goes past tracking. It finds the open ground your competitors missed, turns it into one Positioning Plan, and points you to the outlets AI already cites, so you can earn the mention rather than watch for it.

## What it does

1. **Your Business.** Saves who you are, what you do and the proof you can stand behind.
2. **AI Baseline.** Asks your customers' questions on ChatGPT, Claude, Google Gemini and Perplexity, and shows who each one names instead of you.
3. **Market Map.** Places your competitors by what AI says about them and computes the open positions.
4. **Positioning Plan.** One positioning sentence, three key messages and three matching statements AI can read.
5. **Media.** The publications and sites AI cited for your customers' questions, ranked by the answers you lose.
6. **Earned Media Loop.** Drafts for the outlets you choose, written from your plan, then the same questions asked again to show what changed.

Your assistant reads your saved FoundersTriple results first. It asks before anything that uses an AI Run or changes your account, and it never adopts a plan, publishes or sends anything for you.

## Who it's for

Business owners and marketing leads who want their business to be the one AI recommends, and PR, communications and marketing agencies doing this for clients.

## What's inside

- **The connector** (`.mcp.json`, `mcp.json`): a link to `https://founderstriple.com/mcp`. You sign in with your own FoundersTriple account. Connecting an AI assistant comes with FoundersTriple's paid plans; the Free Checkup runs on the website.
- **The skill** (`skills/founderstriple/`): instructions that tell your assistant when to use FoundersTriple, in what order, what needs your go-ahead, and how to write from your adopted plan.

## Install

- **Claude:** add FoundersTriple from Claude's directory (Customize), or upload this folder under Customize > Plugins, then connect FoundersTriple from the plugin's Connectors tab.
- **Claude Code:** run `/plugin marketplace add abasuprab-png/founderstriple-plugin`, then `/plugin install founderstriple@founderstriple`.
- **Agents that support Agent Plugins** (ChatGPT and Codex, Cursor, GitHub Copilot, VS Code and others): install from your app's plugin settings, then sign in when asked.
- **Skills only:** upload the `skills/founderstriple` folder as a skill and add the connector address separately.
- **Connector only:** apps that support MCP skills receive this same skill from the connector itself, at `skill://founderstriple/SKILL.md`.

Full guide: https://founderstriple.com/connect

## Data

The skill is instructions only; it runs no code and contacts nothing. The connector is the only thing that sends data, and it sends it to one place: `https://founderstriple.com/mcp`, under your own account. It reads your saved workspace, and it runs an audit or saves a change only after you confirm. It does not send anything to other services. Privacy policy: https://founderstriple.com/privacy · Terms: https://founderstriple.com/terms

## License

Free to use with a FoundersTriple account. See [LICENSE](LICENSE).
