# uvibe-skill

An [Agent Skill](https://agentskills.io) that teaches your AI coding agent to build and review React and CSS interfaces with [Uvibe](https://uvibe.dev), a free design system for AI coding agents.

## Install

```bash
npx skills add marxsen4you-svg/uvibe-skill
```

## Pair it with the Uvibe MCP server

The skill gives your agent the design rules. The optional local MCP server lets it look up components and review CSS. Requires Node.js 20 or newer.

Run `npx -y uvibe-mcp`, or add it to Claude Code:

```bash
claude mcp add uvibe --env UVIBE_SITE=https://uvibe.dev -- npx -y uvibe-mcp
```

For clients that use an `mcpServers` configuration:

```json
{
  "mcpServers": {
    "uvibe": {
      "command": "npx",
      "args": ["-y", "uvibe-mcp"],
      "env": {
        "UVIBE_SITE": "https://uvibe.dev"
      }
    }
  }
}
```

MCP server on [GitHub](https://github.com/marxsen4you-svg/uvibe-mcp) and [npm](https://www.npmjs.com/package/uvibe-mcp). More setup steps: [uvibe.dev/mcp](https://uvibe.dev/mcp).

## Usage

Ask your agent:

> Use Uvibe to build a settings page with a switch, a stepper, and a segmented control. Follow the design rules and check the CSS with review_css.

## What's included

- [skills/uvibe/SKILL.md](skills/uvibe/SKILL.md): design rules, component guidance, installation steps, and the review checklist.
- [skills/uvibe/references/DESIGN.md](skills/uvibe/references/DESIGN.md) and [skills/uvibe/references/contract.json](skills/uvibe/references/contract.json): copies of the design standard and machine-readable contract published at [uvibe.dev](https://uvibe.dev).

The [Uvibe library](https://uvibe.dev) gives you:

- **17 React components**, the **Motion Mixer** block, and the **Motion Studio** screen, copied into your project as source. Components need React 19.
- **22 interactive living surface materials**, including Ferrofluid, Reeded glass, and Liquid chrome.
- **8 themes** and one shared design standard.
- **6 read-only local MCP tools**: `search_library`, `get_item`, `get_install`, `get_design_rules`, `review_css`, and `get_example`.

## Testing

Claude Code has been tested end to end. Cursor, Codex, and other MCP or skill clients follow their documented setup and have not been tested end to end.

## Links

- [uvibe.dev](https://uvibe.dev): explore the library and interactive materials
- [Uvibe MCP](https://uvibe.dev/mcp): connect your coding agent
- [Early access](https://uvibe.dev/early-access): get the free Undertow motion preset and an invite when the full library opens
- [CSS Awards Nominee (Dec 2026)](https://www.cssawards.org/sites/uvibe)

## License

This repository is available under the [MIT License](LICENSE), Copyright (c) 2026 Aaron Marxsen. This license applies to this repository only and does not change the licensing of the uvibe.dev website or its other contents.
