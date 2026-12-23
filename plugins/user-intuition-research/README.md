# User Intuition

This plugin adds research workflow skills and a hosted User Intuition MCP connection to Claude. The `user-research` skill plans studies and synthesizes existing research without an account. The other skills plan interview studies, design screeners, invite participants, monitor fielding, inspect interview quality, retrieve study results, and search prior research. The skills describe when to use the MCP tools, retain current-plan approval, and require explicit approval before sending invitations or deleting interviews. Panel recruitment can launch automatically within the workspace cap when an owner or admin enabled it in Wallet; otherwise each paid launch needs separate human approval. Participants agree to a consent step before every interview.

The bundled MCP connection uses `https://mcp.userintuition.ai/mcp` and browser-based OAuth. After installation, connect your User Intuition account through the plugin. In Claude Code, use `/mcp`. Tool calls send the inputs needed for the requested research action to User Intuition, such as study briefs, screening criteria, participant invitations, study IDs, and search queries. Responses can return study plans, interview transcripts, reports, and source references from studies your account can access. No research data is bundled in this repository.

The bundled connection advertises 38 tools for workflows such as study design, recruiting, fielding, and reporting. Workspace permissions still apply.

See the [installation and workflow guide](https://docs.userintuition.ai/skills/overview), [MCP server reference](https://docs.userintuition.ai/mcp-server/overview), and [privacy policy](https://www.userintuition.ai/privacy-policy/). For help, contact [support@userintuition.ai](mailto:support@userintuition.ai).
