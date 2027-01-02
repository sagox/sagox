<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sagox/readme-visual-skill/main/docs/showcase/icon-strip-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sagox/readme-visual-skill/main/docs/showcase/icon-strip-light.svg" />
  <img alt="sagox stack" src="https://raw.githubusercontent.com/sagox/readme-visual-skill/main/docs/showcase/icon-strip-dark.svg" width="100%" />
</picture>

# Hi, I'm Sagar (`sagox`)

Building **zero-egress, single-binary developer & AI-agent tools** in pure Rust, Go, WebAssembly, and MCP — zero telemetry, instant browser playgrounds, one-command `npx` / `brew` installs.

### Flagship Open-Source Tools

| Project | Stars | What It Does | Browser WASM | Zero-Install (`npx` / `brew`) |
|---|---:|---|---|---|
| **[`devpad`](https://github.com/sagox/devpad)** | ![stars](https://img.shields.io/github/stars/sagox/devpad?style=flat-square&color=f59e0b) | **7.5 MB zero-egress Go workbench** — scrubs API keys, JWTs & DB passwords before LLM paste (`redact`), generates Ed25519 keys & decodes MCP/SSE offline. | [Try Live WASM](https://sagox.github.io/devpad/) | `npx @sagox/devpad` · `brew install sagox/tap/devpad` |
| **[`honeyenv`](https://github.com/sagox/honeyenv)** | ![stars](https://img.shields.io/github/stars/sagox/honeyenv?style=flat-square&color=f59e0b) | **447 KB zero-dep Rust CLI, `PreToolUse` hook & HTTP tarpit** — plants HMAC-SHA256 decoy AWS/Anthropic/OpenAI/GitHub keys that catch prompt-injected agents & `wfx` CI bots red-handed. | [Attack Simulator](https://sagox.github.io/honeyenv/) | `npx honeyenv arm` · `brew install sagox/tap/honeyenv` |
| **[`readme-visual-skill`](https://github.com/sagox/readme-visual-skill)** | ![stars](https://img.shields.io/github/stars/sagox/readme-visual-skill?style=flat-square&color=f59e0b) | **703 KB offline Rust Agent Skill & MCP server** — turns repos & git diffs into 58-icon strips, React TSX / `.drawio` diagrams & 100/100 READMEs in ~3 ms. | [Visual Studio](https://sagox.github.io/readme-visual-skill/) | `npx readme-visual-skill` · `brew install sagox/tap/readme-visual-skill` |
| **[`thinkxray`](https://github.com/sagox/thinkxray)** | ![stars](https://img.shields.io/github/stars/sagox/thinkxray?style=flat-square&color=f59e0b) | **958 KB offline Rust CLI & local UI** — catches bloated MCP schemas (`mcp-audit`), `CLAUDE.md` token tax, prefix-cache drops & 30-day session deletion. | [Session X-Ray](https://sagox.github.io/thinkxray/) | `npx thinkxray mcp-audit` · `brew install sagox/tap/thinkxray` |
| **[`planpeek`](https://github.com/sagox/planpeek)** | ![stars](https://img.shields.io/github/stars/sagox/planpeek?style=flat-square&color=f59e0b) | **577 KB offline SQL migration & `EXPLAIN ANALYZE` auditor** — flamegraph/diff SVGs & index advisor for PostgreSQL, SQLite, and DuckDB with zero DB creds. | [Flamegraph Lab](https://sagox.github.io/planpeek/) | `brew install sagox/tap/planpeek` |

---

<sub>Engineering teardowns & live demos: [Bluesky (`@sagoxx.bsky.social`)](https://bsky.app/profile/sagoxx.bsky.social) · [Dev.to (`@sagox`)](https://dev.to/sagox) · Studio OS: [`sagox/oss-venture-studio`](https://github.com/sagox/oss-venture-studio).</sub>
