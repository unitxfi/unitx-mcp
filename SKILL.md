---
name: unitx-financial-os
description: "Connect to UnitX Financial Execution OS MCP (50 live tools) for Hyperliquid non-custodial wallet auditing & execution, Polymarket CLOB V2 orderbooks & Brier scoring, Phi-GDI portfolio optimization & tail-risk stress testing, 15bps real-friction strategy backtesting, and Sensum PIT reality verification."
---

# UnitX Financial Execution OS

Connect directly via Streamable HTTP MCP at `https://unitxfi.com/mcp`.

## Core Capabilities
1. **Sensum PIT Risk & Rumor Gate** (`sensum_query_truth`, `sensum_batch_risk_gate`, `sensum_verify_catalyst`, `sensum_field_propagation`, `sensum_sec_intel`) — Zero-lookahead fact-checking and multi-hop risk spillover before entering any trade.
2. **Φ-GDI Portfolio & Tail-Risk Engine** (`gdi_optimize_portfolio`, `gdi_stress_test`, `gdi_evaluate_strategy`, `gdi_compute_ask`) — Quantify cascade tail risk and optimal capital allocation.
3. **Hyperliquid Non-Custodial Execution & Wallet Audit** (`sense_audit_wallet`, `hl_guard_status`, `hl_configure_ratchet`, `hl_execute_order`) — Audit 90-day Hyperliquid wallet performance and route orders with Hard Risk Cage protection and zero withdrawal capability.
4. **Polymarket CLOB V2 & Brier Credit Ledger** (`poly_scan_radar`, `poly_combo_audit`, `poly_clob_markets`, `poly_clob_book`, `poly_clob_order`, `poly_evaluate_bet`) — Detect mispricings, audit combo correlations, and execute non-custodial Polygon EIP-712 orders.
5. **15 bps Real-Friction Backtester** (`sim_backtest_pipeline`, `sim_step_debug_replay`) — Validate strategies against realistic trading friction and replay drawdowns step by step.
6. **Genesis Builder Economy** (`econ_register_builder_code`, `econ_genesis_quest_board`, `econ_revshare_ledger`) — Register a Builder Code and track protocol fee-share attributions.
