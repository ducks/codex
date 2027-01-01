# Configuration

For basic configuration instructions, see [this documentation](https://developers.openai.com/codex/config-basic).

For advanced configuration instructions, see [this documentation](https://developers.openai.com/codex/config-advanced).

For a full configuration reference, see [this documentation](https://developers.openai.com/codex/config-reference).

## Working directory for stdio MCP servers

By default, a stdio server starts in the project directory. For a server whose
tools are independent of the project, choose a fixed, trusted directory when
adding the server. For example, on Unix, run the following with an existing
directory and a server executable on your PATH.

```sh
codex mcp add docs --cwd "$HOME/.local/share/docs-server" -- docs-server
```

Place `--cwd` before `--` and use an absolute path. This sets
`mcp_servers.docs.cwd` in `config.toml`. For an existing registration, edit
that field directly to preserve its other settings.

A fixed directory lets eligible chats in the same app server reuse a cached
tool list across projects. Calling a tool may still launch a separate process.
Keep the default for servers that read project files or discover tools based
on the current directory.

## Lifecycle hooks

Admins can set top-level `allow_managed_hooks_only = true` in
`requirements.toml` to ignore user, project, and session hook configs while
still allowing managed hooks from requirements and managed config layers. This
setting is only supported in `requirements.toml`; putting it in `config.toml`
does not enable managed-hooks-only mode.
