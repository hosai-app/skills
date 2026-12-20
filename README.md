# Hosai skills

Free agent skills for [Hosai](https://hosai.app), where teams review prototypes built by coding agents. People comment on the exact element and state they saw, and the agent reads the comments, publishes the next version and resolves the threads.

| Skill | What it does |
| --- | --- |
| [publish-for-review](skills/publish-for-review/SKILL.md) | Makes a prototype reviewable (stable element ids, every state reachable by URL hash, realistic data, design notes), publishes it to Hosai and works through the feedback. |
| [taste-xray](skills/taste-xray/SKILL.md) | Reviews your app, site or prototype for design consistency the way a design lead would: works out your house style from what you already shipped, publishes the screens that break it to Hosai and pins taste suggestions. The ones your team approves become rules every assistant reads with `get_rules`. |

Once it's installed, ask your agent to "publish it to Hosai", or to "run a Taste X-ray on our app".

## Install

The skills call the Hosai MCP server (`https://app.hosai.app/api/mcp`, Streamable HTTP, OAuth). Sign-in opens in your browser on the first call and the account is free.

### Claude Code: plugin (skill and MCP server together)

```
/plugin marketplace add hosai-app/skills
/plugin install hosai@hosai
```

### Any agent: skills CLI

Works with Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot and the other agents the [skills CLI](https://skills.sh) supports:

```bash
npx skills add hosai-app/skills
```

Then add the MCP server to your agent:

```bash
claude mcp add --transport http hosai https://app.hosai.app/api/mcp
```

```bash
codex mcp add hosai --url https://app.hosai.app/api/mcp
```

```bash
gemini mcp add --transport http --scope user hosai https://app.hosai.app/api/mcp
```

For Cursor, VS Code, Windsurf, ChatGPT and others, follow the setup guide at [docs.hosai.app](https://docs.hosai.app).

### By hand

Copy `skills/publish-for-review/` and `skills/taste-xray/` (with its `references/` folder) into your agent's skills folder, such as `~/.claude/skills/` for Claude Code or `.agents/skills/` in a project, and add the MCP server as shown above.

## License

MIT
