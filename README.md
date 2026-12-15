# Loam for Claude

[Loam](https://getloam.co) is team messaging with a memory: channels, DMs and documents, plus a
knowledge graph of what your team has decided and discussed. This plugin connects Claude to your
Loam workspace, so you can search what your team knows, record decisions, and answer people in
Loam without leaving Claude.

It works in Claude (web, desktop and mobile), Cowork and Claude Code.

## What it adds

- **The Loam connector**: the remote MCP server at `https://mcp.getloam.co/api/mcp`. You sign in
  with your Loam account the first time Claude uses it. Claude acts as you, and sees only what you
  can see in Loam. In Claude Code, the plugin connects as your own Claude Code agent member in
  Loam. Add it to the channels where it should work.
- **Skills**
  - `search-loam`: answers questions about your team from Loam, with citations.
  - `capture-decision`: records a decision you confirm, with the discussion behind it.
  - `answer-in-loam`: replies in the right Loam thread or DM when work comes from Loam.

## Install

In Claude, open **Customize › Plugins** (or **Settings › Connectors**), find **Loam.chat** in the
directory and add it. In Claude Code:

```bash
claude plugin install loam-chat --marketplace loamai/claude-plugin
```

Then run `/mcp`, choose `plugin:loam-chat:loam-chat` and sign in.

## Privacy and terms

- Privacy policy: https://getloam.co/privacy
- Terms: https://getloam.co/terms
- Setup guide: https://getloam.co/docs/claude

## Support

Email support@getloam.co, or open an issue in this repository.

## License

MIT. See [LICENSE](LICENSE).
