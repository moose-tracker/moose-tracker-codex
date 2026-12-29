# Moose Tracker for Codex

Install the Moose Tracker plugin in Codex from this repository:

```bash
codex plugin marketplace add moose-tracker/moose-tracker-codex
codex plugin add moose-tracker@moose-tracker
```

Moose Tracker is a synthesizer, sampler and music tracker. The plugin connects Codex to the hosted MCP server at `https://mcp.moosetracker.app/mcp`. No sign-in and no API key are needed, and nothing runs locally.

Start a new Codex session after installing, then ask for music, a song or a sound effect, or ask for Moose Tracker.

## Contents

- `.agents/plugins/marketplace.json`: the Codex marketplace `moose-tracker`.
- `plugins/moose-tracker/`: the plugin, with `.codex-plugin/plugin.json`, the remote MCP config `.mcp.json`, and the skill in `skills/moose-tracker/`.
- `openai-submission/`: source of the separate OpenAI plugin directory package (`plugin.json` and `mcp.json` at its root). It is not part of the Codex install.

## License

MIT. See [LICENSE](LICENSE). The Moose Tracker service itself is not part of this repository.
