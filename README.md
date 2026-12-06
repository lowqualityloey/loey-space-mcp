<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="loey-space-mcp — Hardened stdio MCP server providing external coding agents with read-only note access and flock-locked milestone writes">
</p>

`loey-space-mcp` is the Model Context Protocol (MCP) boundary between external AI coding agents (Field Engineers) and a [`loey_space`](https://github.com/lowqualityloey/loey_space) Obsidian vault. Ordinary notes are strictly read-only, private paths are blocked before disk access, and mutations flow exclusively through `heyloey_done` and `heyloey_learn` under kernel `flock` serialization.

> [!IMPORTANT]
> Requires **Linux** or **WSL2** with `util-linux` (`flock`), the `/proc` filesystem, and **Node.js >= 20**. Bare Windows and macOS are unsupported without WSL2 or containerization.

## Architecture & Security Model

<p align="center">
  <img src="./assets/readme/architecture-flow.svg" width="100%" alt="Four-stage loey-space-mcp architecture: coding harnesses connect over stdio to safe-mcp policy checks, spawning canonical heyloey.cjs under detached process-group isolation and util-linux flock serialization">
</p>

- **Fixed root & private exclusions**: `LOEY_VAULT_ROOT` pins the vault at startup; MCP client roots cannot expand it. `00-Private/`, `05-Personal/`, `.secrets/`, `.git/`, and `.env` are denied, and path traversal or symlink escapes are rejected.
- **Detached `/proc` reaping**: Canonical subprocesses run in detached process groups, track descendant PIDs/PGIDs via `/proc`, enforce a 30s timeout and 128 KB pipe cap, and terminate the entire tree on abort.
- **Lossless paging & local BM25 search**: `read_text_file` supports line windows (`head`, `offset`) and `char_offset` continuation; `heyloey_context` runs an in-memory Porter stemmer + BM25 ranker (`src/search-engine.cjs`) with zero runtime network dependencies.
- **Single disclosed code surface**: `heyloey_brief` may `require()` the vault's owner-controlled `06-Resources/scripts/weekly-ai-summary.js` if present.
- **Deterministic lock semantics**: Writes run under `util-linux flock`. Exit `0` logs cleanly (`already-recorded` on idempotent retry); `3` synthetic skip; `4` absent daily/handoff record; `5`/`6` write failure; `7` lock contention; `8` missing `flock` or retired lock knob; `9` legacy `.lock` file present.

## Registered MCP Tools (`9`)

| Tool | Mode | Behavior |
| :--- | :--- | :--- |
| `list_allowed_directories` | Read-only | Returns fixed `LOEY_VAULT_ROOT` and private exclusion policy |
| `list_directory` | Read-only | Lists up to 200 visible entries (`path` default `.`), omitting private/hidden folders |
| `read_text_file` | Read-only | Reads permitted Markdown (`head` 1–300, `offset`, `char_offset`) |
| `get_file_info` | Read-only | Returns file size (`bytes`) and `modified` ISO timestamp |
| `heyloey_brief` | Read-only | Returns condensed vault pulse (excludes private Kiwi/SOUL mode) |
| `heyloey_context` | Read-only | Hybrid BM25 + Porter search across `03-Dev/` and `08-Concepts/` |
| `heyloey_lock_state` | Read-only | Inspects kernel `flock` configuration and lock readiness without locking |
| `heyloey_done` | Locked write | Records a milestone (`summary`, optional `scope`, `date`, `time`, `dry_run`) via canonical CLI |
| `heyloey_learn` | Locked write | Crystallizes a reusable pattern (`title`, `fix`, `lang`) into `03-Dev/` |

## Setup & Harness Configuration

```bash
git clone https://github.com/lowqualityloey/loey-space-mcp.git
cd loey-space-mcp
npm ci
npm run install:cli   # symlink ~/.local/bin/heyloey -> canonical/heyloey.cjs
npm run install:hook  # install post-commit milestone hook into ~/.git-template/hooks/
```

Configure your coding harness using [clients/config.example.json](clients/config.example.json):

<details>
<summary>WSL / Linux JSON harnesses (Claude Code, Gemini CLI, Antigravity, VS Code, Cline, OpenCode, Command Code)</summary>

```json
{
  "mcpServers": {
    "loey-space": {
      "command": "/home/<user>/.local/bin/loey-space-mcp",
      "args": [],
      "env": {
        "LOEY_VAULT_ROOT": "/mnt/c/Users/<user>/Documents/loey_space"
      }
    }
  }
}
```

For OpenCode (`~/.config/opencode/opencode.json`), use `"type": "local"`, `"command": ["/home/<user>/.local/bin/loey-space-mcp"]`, and `"environment"`. For VS Code (`mcp.json`), wrap under `"servers"` with `"type": "stdio"`.

</details>

<details>
<summary>Codex CLI TOML (~/.codex/config.toml) & native Windows → WSL bridge</summary>

```toml
[mcp_servers.loey-space]
command = "/home/<user>/.local/bin/loey-space-mcp"

[mcp_servers.loey-space.env]
LOEY_VAULT_ROOT = "/mnt/c/Users/<user>/Documents/loey_space"
NODE_BIN = "/home/<user>/.local/bin/node"
```

From native Windows hosts bridging into WSL, pass `LOEY_VAULT_ROOT` explicitly via `env` so `wsl.exe` preserves it without `WSLENV`:

```json
{
  "mcpServers": {
    "loey-space": {
      "command": "wsl.exe",
      "args": [
        "-e",
        "env",
        "LOEY_VAULT_ROOT=/mnt/c/Users/<user>/Documents/loey_space",
        "/home/<user>/.local/bin/loey-space-mcp"
      ]
    }
  }
}
```

</details>

### Environment Variables

| Variable | Purpose | Default |
| :--- | :--- | :--- |
| `LOEY_VAULT_ROOT` | **Required** absolute path to the target `loey_space` vault | None |
| `LOEY_CLI_PATH` | Override path to canonical `heyloey` executable | `$SCRIPT_DIR/canonical/heyloey.cjs` |
| `LOEY_SPACE_DIR` | Vault path passed to canonical CLI (`heyloey_done` / `learn`) | `$LOEY_VAULT_ROOT`, else `~/loey_space` |
| `LOEY_LOCK_DIR` | Shared kernel lock directory for `flock` files | `/tmp/heyloey-locks` |
| `LOEY_LOCK_TIMEOUT_MS` | Lock wait timeout before exiting `7` | `15000` |
| `LOEY_SPACE_SYNTHETIC` | When `1`, runs CLI in synthetic skip mode (exit `3`) | Unset |

### Canonical vs. Repository CLI & Hook Notes

- `canonical/heyloey.cjs` (symlinked at `~/.local/bin/heyloey`) supports `brief`, `context`, `done`, `personal`, `learn`, `dream`, `log`, `handoff`, `status`, `lock-state`, `install-hook`, and `migrate-log`, plus `--root`, `--date`, `--time`, and writer `--dry-run`. The vault-local TypeScript CLI (`loey_space/npm run heyloey`) separately provides `--show-paths` — see [docs/cli-unification-plan.md](docs/cli-unification-plan.md).
- `hooks/post-commit` installs to `~/.git-template/hooks/post-commit`, honors `git config heyloey.cli`, and queues offline records in `.git/heyloey-milestones.pending`. Repositories keeping legacy or vault-specific `.pending.d/*.rec` hooks are documented in [docs/post-commit-hook-exceptions.md](docs/post-commit-hook-exceptions.md).

## Verification & Client Schemas

Run all `14` test suites (hermetic unit, integration, installers, hook coordination/queue, CLI parity, reconciler health, and schema parity):

```bash
npm run test:all
node tools/export-client-schemas.mjs --check
```

`clients/antigravity/` schemas are generated directly from the server's Zod definitions via `tools/export-client-schemas.mjs`. After changing tool code or symlinks, restart your host client or toggle the MCP server to reload the stdio process.
