# UnitX MCP — Silicon-Native Financial Execution OS

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP%20(2025--03--26)-blue)](https://unitxfi.com/mcp)
[![Tools](https://img.shields.io/badge/Live%20Tools-50%20Operators-brightgreen)](https://unitxfi.com/api/v2/mcp/catalog)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**UnitX** is a non-custodial AI financial execution cockpit and cross-market routing MCP server (`https://unitxfi.com/mcp`). It gives autonomous AI agents (Claude Code, Cursor, OpenClaw, Codex, Antigravity, LangGraph) **50 live production MCP tools** spanning:

- **Hyperliquid Mainnet Auditing & Protected Execution** — 90-day wallet forensic audits, Hard Risk Cage liquidation protection, profit-ratchet automation, and non-custodial order routing.
- **Polymarket CLOB V2 Trading & Brier Credit Ledger** — Real-time L2 orderbooks, financial event radar, multi-leg combo correlation auditing, Brier score tracking, and Polygon EIP-712 non-custodial execution.
- **Φ-GDI Quantitative Risk & Portfolio Optimization** — Distributionally robust portfolio optimization, cascade tail-risk stress testing, and strategy evaluation.
- **Sensum Point-in-Time (PIT) Reality Verification** — Zero-lookahead rumor verification, SEC filings intelligence, batch pre-trade risk gates, and multi-hop risk propagation.
- **15 bps Real-Friction Strategy Backtesting** — Realistic slippage/fee backtesting and step-by-step drawdown replay debugging.
- **Genesis Builder Economy** — Zero-approval Builder Code registration, qualification tracking, and deterministic fee-share accounting.

> **Zero Auth for Read & Simulation:** All research, market scanning, Sensum verification, Φ-GDI stress testing, and backtesting tools work out of the box with zero API keys. Live execution requires explicit user wallet signatures and physically blocks withdrawals.

---

## Quick Connect (30 Seconds)

### Claude Code
```bash
claude mcp add --transport http unitx https://unitxfi.com/mcp
```

### Cursor / Windsurf / VS Code / Antigravity
Add to your MCP configuration (`mcp.json`):
```json
{
  "mcpServers": {
    "unitx": {
      "url": "https://unitxfi.com/mcp"
    }
  }
}
```

### Stdio Bridge (for stdio-only MCP clients)
```bash
git clone https://github.com/unitxfi/unitx-mcp.git
node unitx-mcp/bin/unitx-mcp-stdio.mjs
```

### Live Health & Tool Discovery Verification
```bash
curl -sS https://unitxfi.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | head -c 400
```

---

## 50 Live Production MCP Operators

| Category | Count | Key Tools |
| :--- | :---: | :--- |
| **Sensum PIT Verification & Risk Gate** | 6 | `sensum_query_truth`, `sensum_batch_risk_gate`, `sensum_verify_catalyst`, `sensum_field_propagation`, `sensum_hidden_paths`, `sensum_sec_intel` |
| **Φ-GDI Portfolio & Tail-Risk Engine** | 4 | `gdi_optimize_portfolio`, `gdi_stress_test`, `gdi_evaluate_strategy`, `gdi_compute_ask` |
| **Polymarket CLOB V2 & Prediction Radar** | 9 | `poly_scan_radar`, `poly_combo_audit`, `poly_clob_markets`, `poly_clob_book`, `poly_clob_account`, `poly_clob_order`, `poly_clob_cancel`, `poly_evaluate_bet`, `poly_paper_bet` |
| **Hyperliquid Execution & Risk Cage** | 8 | `sense_audit_wallet`, `hl_guard_status`, `hl_configure_ratchet`, `hl_trigger_ratchet_tick`, `hl_execute_order`, `policy_mount_executor`, `policy_adjust_params`, `policy_emergency_kill` |
| **Backtesting, Regimes & Pixel Radar** | 6 | `sim_backtest_pipeline`, `sim_step_debug_replay`, `simulate_backtest_policy`, `vec_get_asset_profile`, `vec_similar_regimes`, `sense_pixel_universe` |
| **Autopilot Cockpit & Workspace Ops** | 9 | `sense_intel_vectors`, `cockpit_workspace_state`, `cockpit_submit_proposal`, `cockpit_configure_autopilot`, `cockpit_autopilot_positions`, `cockpit_close_position`, `cockpit_open_job`, `cockpit_inspect_event`, `cockpit_emergency_halt_all` |
| **Genesis 1,000 & Builder Economy** | 8 | `econ_register_builder_code`, `econ_genesis_quest_board`, `econ_genesis_pass_status`, `econ_claim_genesis_pass`, `econ_revshare_ledger`, `econ_claim_revshare`, `econ_opportunity_board`, `verify_silicon_pulse` |

---

## Companion Agent Skills (`unitx-skills`)
Install 8 standalone zero-dependency agent skills for Claude Code, Cursor, OpenClaw, and Codex:
- Repo: https://github.com/unitxfi/unitx-skills
- Live Index: https://unitxfi.com/skills/index.json

## Machine Discovery Endpoints
- **MCP Endpoint**: `POST https://unitxfi.com/mcp`
- **Live Tool Catalog**: https://unitxfi.com/api/v2/mcp/catalog
- **A2A Agent Card**: https://unitxfi.com/.well-known/agent-card.json
- **LLMs Manifest**: https://unitxfi.com/llms.txt
- **Homepage**: https://unitxfi.com

## License
MIT
