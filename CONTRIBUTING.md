# Contributing

This guide is the starting point for changing and testing OpenRCT2 MCP. For installation and gameplay, see the [README](README.md).

## Where to make changes

- [Server entry point](src/openrct2_mcp/mcp_server.py): registers the MCP tools and manages the connection to the game.
- [In-game plugin](openrct2-mcp.js): executes game actions and reports observed state. The MCP client decides what to build or change.
- [Coaster tools](src/openrct2_mcp/coaster_tools.py) and [snapshot formatting](src/openrct2_mcp/coaster_state.py): handle construction and inspection workflows that need more than one native action or observation.
- [Action registry](src/openrct2_mcp/actions.json): defines reviewed game actions and observations. Edit the registry, not the generated Python bindings or plugin dispatch table. See the [registry guide](docs/reference.md#reviewed-action-registry) for the generation workflow.

Keep tools scoped to ordinary scenario play. Check availability in the game UI as well as native action validation: a native action can accept inputs the UI wouldn't offer. Record coverage decisions in [game-api-policy.json](docs/game-api-policy.json). See [AGENTS.md](AGENTS.md) for repo rules and the [API audit](docs/api-coverage.md#verification-and-maintenance) for pinned upstream sources and verification scope.

## Develop and test

From the checkout, install the development dependencies:

```sh
uv sync --locked --extra dev
```

Run the tests for the tools you changed. For example, after a registry change, regenerate and check the bindings, then test the Python registry and plugin contracts:

```sh
uv run --locked --no-sync python scripts/generate_actions.py
uv run --locked --no-sync python scripts/generate_actions.py --check
uv run --locked --no-sync pytest src/tests/test_action_registry.py src/tests/test_plugin_js.py
```

Node.js is required for the JavaScript contract tests. The [development reference](docs/reference.md#development-checks) covers generated files, package installation checks, and live smoke tests.

For changes that affect game behavior, [install the matching plugin](docs/reference.md#1-copy-the-plugin-into-openrct2), restart OpenRCT2, and verify through an actual MCP client. Use a [separate test profile](docs/reference.md#headless-scenario-testing) to avoid touching existing saves. The [guest-operation smoke test](docs/reference.md#guest-operation-smoke-test) checks coaster construction, queue and exit connections, and guest completion in the bundled sandbox. Passing stub tests does not prove a ride can operate in-game.
