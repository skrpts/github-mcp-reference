# Release Notes

## v1.0.0
Initial catalogue release as `github-mcp-reference` — renamed from the legacy `github-mcp-service` skrpt (last published as v1.1.12). The rename frees the `github-mcp` namespace for the future `hub-shared/github-mcp` catalogue entry tracked on skrptiq-issues#626 (MCP per-consumer overlay model).

Same canonical GitHub MCP service descriptor content as `github-mcp-service` v1.1.12. Users of the legacy skrpt remain on the previous version trail; new installs should reference `github-mcp-reference` going forward.

Naming convention for future sibling MCP wrappers: `<service>-mcp-reference` (e.g. `gmail-mcp-reference`, `google-calendar-mcp-reference`) — to be defined when GH#626 introduces the per-consumer overlay model.
