---
name: verify
description: Boots the inkscape-mcp STDIO server with the repo's boot smoke script and runs the tests that drive a real Inkscape binary.
---

# Verify inkscape-mcp

Step 3 needs `inkscape` on PATH (tested with 1.4.4). Steps 1 and 2 do not.

1. Install: `uv sync --frozen`
2. Boot the server over STDIO and feed it EOF:

   ```bash
   uv run python scripts/ci_boot_smoke.py uv run inkscape-mcp
   # ... Starting MCP server 'inkscape-mcp' with transport 'stdio'
   # boot smoke: clean exit on EOF (returncode 0)
   ```

   The script stops the server itself; nothing is left running.

3. Exercise the real Inkscape engine (render, export, actions):

   ```bash
   uv run pytest -q -m inkscape
   # all selected tests pass; without Inkscape they are skipped instead
   ```

`scripts/ci_surface_smoke.py` is not part of this check: with the default configuration (advanced mode off) the server lists 87 tools and the script expects 99, so it exits 1 with `SURFACE DRIFT DETECTED`.

After changing a tool's name, description or parameters, regenerate the manifests with `uv run python scripts/gen_llms_txt.py`, or `tests/test_llms_txt.py` fails.
