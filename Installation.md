# Installation

## Homebrew

```bash
brew install dangernoodle-io/tap/pogo
```

## From source

```bash
go install dangernoodle.io/pogopin@latest
```

## Claude Code plugin

```
/plugin marketplace add dangernoodle-io/dangernoodle-marketplace
/plugin install pogopin-mcp@dangernoodle-marketplace
```

Once installed, pogopin tools are available in the Claude Code editor and CLI. The plugin auto-installs the `pogo` binary on session start.

Not using Claude Code, or want the raw MCP server without the plugin's context hooks? Download a binary from [GitHub Releases](https://github.com/dangernoodle-io/pogopin/releases) and register it manually: `claude mcp add --scope user pogopin /absolute/path/to/pogo server`.
