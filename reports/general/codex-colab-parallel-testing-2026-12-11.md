# Codex parallel supplemental testing with Colab — 2026-12-11

The local Codex host now has a global Colab MCP registration backed by Google's official browser bridge, pinned at googlecolab/colab-mcp commit b9ab3899e0f1fa493390b1fd6d54aa2e464ecdf1 and installed in an isolated Python environment. Codex's tool-list notification feature was enabled because the Colab bridge advertises execution tools after the browser notebook connects. All unrelated configuration values were checked against the previous parsed configuration.

Global Codex guidance now starts eligible independent Colab checks alongside an existing or new official server CI run. It directs each concurrent task to a separate notebook or session, limits uploads to authorized material and preserves the project's official release approval. The browser notebook is available when the bridge cannot connect.

Verification completed with a fresh local Codex app-server: it discovered the global bridge, paired to a scratch notebook, discovered the seven notebook tools after pairing, and ran a synthetic Python assertion in Colab that returned 42. Python dependency checking passed. Direct notebook connection uses Google's scratchpad pairing flow, which is scoped to a browser notebook. The Colab bridge may request a new pairing when a notebook session changes.

This setup changed local configuration and guidance only. No application commit, server runner change, release gate or production deployment was made for this setup. The ongoing official cover-media job continued independently.
