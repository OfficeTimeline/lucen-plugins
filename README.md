# Lucen plugins for Claude

Bring Lucen Software products into Claude. This repo is a Claude plugin
marketplace — install it once, then add the plugins for the Lucen products
you actually use.

## Available plugins


| Plugin                                 | What it does                                                                                         |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| [`lucen-track`](./plugins/lucen-track) | Track time entries, manage timers, search projects and todos, and generate reports — all from chat. |

More plugins will land here as new Lucen products gain MCP servers.

## Quick start

Add the marketplace, then install a plugin:

```text
/plugin marketplace add OfficeTimeline/lucen-plugins
/plugin install lucen-track@lucen
```

The first time you use a plugin, Claude will open your browser to authorize
the relevant Lucen account via OAuth. After that, talking to Claude is the
same as using the product — say what you want, and Claude calls the right
tools.

## Repo layout

```
.
├── .claude-plugin/
│   └── marketplace.json     # marketplace manifest — lists all plugins
├── plugins/
│   └── lucen-track/         # one folder per plugin
│       ├── .claude-plugin/plugin.json
│       ├── .mcp.json
│       ├── skills/
│       └── README.md
├── README.md
└── LICENSE
```

The repo root *is* the marketplace root. Claude discovers the marketplace via
`.claude-plugin/marketplace.json` at the top of the tree.

## Adding a new product plugin

1. Create `plugins/lucen-<product>/` with the standard plugin layout
   (`.claude-plugin/plugin.json`, optional `.mcp.json`, `skills/`, etc.).
2. Add an entry to the `plugins` array in `.claude-plugin/marketplace.json`.
3. Bump the plugin's version in its own `plugin.json` (not the marketplace's).
4. Commit and tag a release.

Each plugin ships and versions independently — the marketplace is just the
index. Keep it small.

## License

MIT — see [LICENSE](./LICENSE).
