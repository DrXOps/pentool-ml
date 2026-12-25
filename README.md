# pentool-ml

Local AI backend for [Pentool](https://github.com/DrXOps/pentool) and the MCP server:
a small HTTP service on `127.0.0.1` (`GET /v1/health`, `POST /v1/generate`) behind the
`pentool-core` AI gateway.

- **Public in this repository:** the code and the HTTP API contract.
- **Private artifacts:** pre-trained model weights (distilled classifier ONNX, generator GGUF,
  checkpoints/adapters) and datasets derived from labs. They are distributed separately — never
  committed here, never published to PyPI, not baked into public images.
- **Without model files** the AI layer degrades gracefully (`ai_status` → backend off): Pentool
  and `pentool-mcp` keep working, finding analysis falls back to heuristics.
- **How Pentool uses it:** the optional `pentool[ai]` extra installs `pentool-ml`; see
  `pentool ai setup` / `pentool ai status`.

## Status

Repository scaffold: the public code and API are being prepared; the ML layer is paused and the
package is not published to PyPI yet. No model weights or datasets are available in this
repository.

## Links

- Pentool (TUI + CLI): <https://github.com/DrXOps/pentool>
- Agent MCP server: <https://github.com/DrXOps/pentool-mcp>
- Core library: <https://github.com/DrXOps/pentool-core>
- Website: <https://pentool.pro>
- License: AGPL-3.0. See [LICENSE](LICENSE).
