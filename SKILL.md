---
name: unitx-financial-os
description: "Connect to UnitX Financial Execution OS MCP (50 live tools) for Hyperliquid non-custodial wallet auditing & execution, Polymarket CLOB V2 orderbooks & Brier scoring, Phi-GDI portfolio optimization & tail-risk stress testing, 15bps real-friction strategy backtesting, and Sensum PIT reality verification."
---

# UnitX Financial Execution OS

Connect directly via Streamable HTTP MCP at `https://unitxfi.com/mcp`.

## Core Capabilities
1. **Sensum PIT Risk & Rumor Gate** (`sensum.query_truth`, `sensum.batch_risk_gate`, `sensum.verify_catalyst`, `sensum.field_propagation`, `sensum.sec_intel`) — Zero-lookahead fact-checking and multi-hop risk spillover before entering any trade.
2. **Φ-GDI Portfolio & Tail-Risk Engine** (`gdi.solve_sbm`, `gdi.stress_test`, `gdi.evaluate_strategy`, `gdi.compute_ask`) — Quantify cascade tail risk and optimal capital allocation.
3. **Hyperliquid Non-Custodial Execution & Wallet Audit** (`sense.audit_wallet`, `hl.guard_status`, `hl.configure_ratchet`, `hl.execute_order`) — Audit 90-day Hyperliquid wallet performance and route orders with Hard Risk Cage protection and zero withdrawal capability.
4. **Polymarket CLOB V2 & Brier Credit Ledger** (`poly.scan_radar`, `poly.combo_audit`, `poly.clob_markets`, `poly.clob_book`, `poly.clob_order`, `poly.evaluate_bet`) — Detect mispricings, audit combo correlations, and execute non-custodial Polygon EIP-712 orders.
5. **15 bps Real-Friction Backtester** (`sim.backtest_pipeline`, `sim.step_debug_replay`) — Validate strategies against realistic trading friction and replay drawdowns step by step.
6. **Genesis Builder Economy** (`econ.register_builder_code`, `econ.genesis_quest_board`, `econ.revshare_ledger`) — Register a Builder Code and track protocol fee-share attributions.
