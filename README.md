# NameStation plugins

Official [NameStation](https://www.namestation.com) plugin for AI assistants and coding agents.

AI assistants are good at inventing names, but they cannot tell whether a domain is taken, so many of the domains they suggest were registered years ago. This plugin connects your agent to NameStation, which checks every domain live. Your agent can:

- **Check the names your assistant thinks up.** When the agent brainstorms names itself, it checks their domains with NameStation and tells you which are available, taken, or listed for sale, with the price.
- **Screen a shortlist for trademarks** against USPTO and EUIPO records before anyone gets attached to a name.
- **Generate brand names with domains you can register today.** NameStation's generator writes the names and checks each domain before the agent calls it available.
- **Save picks to a NameStation list** and share one link with a cofounder, client, or team.
- **Run a naming project** from brief to winner: save names, rate them, and pick one, in a project your team can open on NameStation.
- **Hold a naming contest** where the naming community sends 150+ names in 11 days.
- **Add funds or start a contest** when you ask for it. The agent gives you a Stripe Checkout link; nothing is charged inside the chat.

## Requirements

- A NameStation account. The first time a tool runs, sign in and approve the connection, and choose the organization it uses. An agent can also create the account, or connect to yours, with a code NameStation emails you.

## What it costs

- Calls are paid from a prepaid API balance at a price per call. Every account starts with $1 free, no card needed: about 12 name searches or 500 live domain checks.
- A name search costs $0.08 and is charged only when it finds a name with an available domain. A live domain check costs $0.002 a domain, a trademark screen $0.005 a name. Saving lists, running projects, and keyword research are free. The full price list is at `https://api.namestation.com/v1/pricing`.
- Add funds from $50 on the API access page on namestation.com, where you can also turn on auto top-up, set a daily limit, and see what each call cost. A monthly limit for each connected app is in Connected apps.
- Plans and credits on namestation.com pay for searching on the website, not for calls from an agent.

## Domain checks

- Most extensions can be checked, from .com, .io, and .ai to country codes. The full list is at [namestation.com/explore/extensions](https://www.namestation.com/explore/extensions).
- One call covers up to 1,000 domains on any mix of extensions.
- A domain is only reported available after a live check. One that could not be checked comes back as unchecked, never as available.
- Live checks are paid from the API balance. With an empty balance, an agent can still check up to 100 domains a day on .com, .net, .org, .info, .ee, .se, .nu, and .fr against the registries' lists of registered names. That says which names are taken; the rest are "unconfirmed" until a registrar or a live check confirms them.

## Install

| App | Install |
|---|---|
| Claude Code | `claude plugin marketplace add namestation/plugins`, then `claude plugin install namestation@namestation` |
| Codex | `codex plugin marketplace add namestation/plugins`, then open `/plugins` and install NameStation |
| GitHub Copilot CLI | `copilot plugin install namestation/plugins` |
| VS Code | Run **Chat: Install Plugin From Source** and enter `https://github.com/namestation/plugins` |
| Grok Build | `grok plugin install namestation/plugins --trust` |
| Gemini CLI | `gemini extensions install https://github.com/namestation/plugins` |
| Cursor | [Add to Cursor](https://www.namestation.com/integrations/cursor) |
| Claude.ai and Claude Desktop | Download [namestation-plugin.zip](https://www.namestation.com/downloads/namestation-plugin.zip) and upload it under **Customize > Plugins** |
| Any agent with skills | `npx skills add https://www.namestation.com` (the skill only; add the server separately) |

The plugin adds the remote NameStation MCP server at `https://api.namestation.com/mcp`, so there is nothing to run locally. The first time a tool runs, you sign in to NameStation and approve the connection.

Setup guides for ChatGPT, Claude, Gemini, Grok, Slack, Windsurf, Antigravity, and the REST API are at [namestation.com/integrations](https://www.namestation.com/integrations).

## What to ask

- "Find 20 one-word .com names for a cozy coffee shop in Portland."
- "Is brightnest.com taken? Check .io and .co too."
- "More like Brightnest, but shorter. Skip anything you already showed me."
- "Screen Lumora, Brightnest, and Kindling for trademark conflicts."
- "Save my three favorites to a list I can send to my cofounder."
- "Start a project for my bakery name and add the five names I like best."
- "We need more ideas. Run a naming contest for this project."

The naming skill guides the agent through the session: it gathers a short brief, picks the right tool, skips names it already showed, and checks the domain of any name it came up with itself before suggesting it. It only calls a domain available when NameStation returned it as available.

## What's inside

| File | Used by |
|---|---|
| `plugin.json`, `mcp.json` | Agent Plugins standard: ChatGPT, Codex, GitHub Copilot, Cursor |
| `.claude-plugin/`, `.mcp.json` | Claude Code, Claude.ai, Grok Build |
| `.cursor-plugin/plugin.json` | Cursor Marketplace |
| `.agents/plugins/marketplace.json` | Codex marketplace |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI |
| `skills/namestation-naming/` | The naming skill, shared by all of the above |
| `server.json` | MCP Registry entry |

## Network and credentials

- The only network endpoint is the NameStation MCP server at `https://api.namestation.com/mcp`. Sign-in uses OAuth 2.1 with PKCE through `https://www.namestation.com/oauth/authorize`.
- The plugin asks for no API keys, reads no local files or environment variables, and has no hooks, scripts, or install steps. It is JSON configuration and one Markdown skill.
- Revoke a connected app any time in [Connected apps](https://www.namestation.com/settings/connected-apps).

## Support

Questions or problems: [namestation.com/contact](https://www.namestation.com/contact).
