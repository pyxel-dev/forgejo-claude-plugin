# Forgejo plugin for Claude Code

Connects Claude to a Forgejo instance (Codeberg or self-hosted) through
[forgejo-mcp](https://git.b4mad.industries/agentic-forges/forgejo-mcp).

## Requirements

The `forgejo-mcp` binary must be in your `PATH`:

```bash
go install git.b4mad.industries/agentic-forges/forgejo-mcp/v3@latest
```

Other options: release binaries, AUR, Nix, OCI image (see the forgejo-mcp README).

## Installation

```
/plugin marketplace add Pyxel-dev/forgejo-claude-plugin
/plugin install forgejo@forgejo-marketplace
```

When the plugin is enabled, Claude Code asks for your instance URL and an access token
(stored in the credential store). To change them later: `claude plugin configure forgejo`.

## Limitations

- One instance per plugin installation. To use several (e.g. Codeberg and a private
  instance), add a second MCP server manually with `claude mcp add` (see the forgejo-mcp README).
