# apitap-mcp — Official MCP Server & AI Skill for `apitap`

Move whole tables, incremental deltas, and daemonless `log_based` CDC change streams across **Postgres, MySQL, MariaDB, ClickHouse, BigQuery, GCS, S3/MinIO/R2, Apache Iceberg (REST catalog), Google Sheets, and GitHub** in **one Python call** inside **256 MB / 0.5 vCPU**, or run cross-database SQL joins and aggregations (`apitap.sql()`) without intermediate staging.

`apitap-mcp` turns **Claude Code**, **Google Antigravity (`agy`)**, **Google Gemini CLI**, **Cursor**, and **Codex** into zero-hallucination `apitap` data engineers — with live schema probing, offline call validation, cross-DB SQL execution, `_apitap_state` CDC watermark inspection, and **`env:VAR_NAME` credential isolation** so database passwords never enter LLM chat transcripts.

- **Engine & Benchmarks**: [apitap.dev](https://apitap.dev) · [github.com/apitap/apitap-lib](https://github.com/apitap/apitap-lib) (`pip install apitap`)
- **Live 256 MB Browser Sandbox**: [apitap.dev/extract](https://apitap.dev/extract)
- **LLM Context (`llmstxt.org`)**: [apitap.dev/llms.txt](https://apitap.dev/llms.txt) · [apitap.dev/llms-full.txt](https://apitap.dev/llms-full.txt)

---

## Quickstart

### Claude Code
```bash
claude mcp add --scope user apitap -- uvx apitap-mcp
npx skills add apitap/apitap-lib
```

### Google Antigravity (`agy`)
```bash
agy plugin install https://github.com/apitap/apitap-mcp
```

### Google Gemini CLI
```bash
gemini extensions install https://github.com/apitap/apitap-mcp
```

### Cursor / Codex / Local Workspace Initializer
```bash
uvx apitap-mcp init --agent all        # or: claude | gemini | agy | cursor | codex
```

### Zero-Package 1-Line Installer
```bash
curl -fsSL https://apitap.dev/ai/install.sh | sh
```

---

## Tools Exposed Over MCP (`stdio`)

| Tool | Mode | Purpose |
|---|---|---|
| `apitap_capabilities` | Read-only | Reports installed `apitap` version, cgroup memory limit, supported 6×7 routes, and exact kwargs. |
| `apitap_validate_call` | Offline | Validates `apitap.transfer()`, `apitap.read()`, and `apitap.sql()` calls — catches hallucinated `dlt`/`Airbyte` kwargs, ClickHouse TCP `:9000` vs HTTP `:8123` traps, MySQL/Iceberg TLS pitfalls, and `apitap.sql()` refused syntax (`SELECT *`, `UNION`, `OFFSET`), emitting clean Python code. |
| `apitap_inspect_source` | Read-only | Lists tables in Postgres, MySQL, or ClickHouse, or probes exact column names/types via `apitap`'s built-in Rust wire probe (`env:VAR_NAME` supported). |
| `apitap_preview_table` | Read-only | Streams up to `100` sample rows from Postgres or MySQL via `apitap.read()` in bounded memory. |
| `apitap_run_sql` | Read-only | Executes cross-database `apitap.sql()` joins and aggregations over `env:VAR_NAME` sources. |
| `apitap_inspect_state` | Read-only | Reads `_apitap_state` watermarks on ClickHouse, Postgres, or MySQL destinations to diagnose incremental and `log_based` CDC progress. |
| `apitap_run_transfer` | Guarded | Defaults to `dry_run=True` (safe validation + Python script output). Executes real transfers only when `--allow-transfer` or `APITAP_MCP_ALLOW_TRANSFER=1` is set. |

---

## Zero-Custody Credential Isolation (`env:VAR_NAME`)

Store database URLs in your MCP `env` configuration and pass `"env:VAR_NAME"` in tool calls — `apitap-mcp` resolves `os.environ["VAR_NAME"]` locally and scrubs passwords/tokens (`***`) from all outputs and error messages:

```json
{
  "mcpServers": {
    "apitap": {
      "command": "uvx",
      "args": ["apitap-mcp"],
      "env": {
        "PROD_PG_RO": "postgres://readonly:encoded_pw@pg.internal:5432/app?sslmode=require",
        "CRM_MYSQL_RO": "mysql://readonly:encoded_pw@my.internal:3306/crm?ssl-mode=required",
        "APITAP_MCP_ALLOW_TRANSFER": "0"
      }
    }
  }
}
```

## License

MIT — [apitap.dev](https://apitap.dev)

mcp-name: io.github.apitap/apitap-mcp
