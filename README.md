# European Grid Electricity Spot Prices & Optimal Compute Dispatch (`x402` + MCP + Python CLI)

[![mcptry](https://mcptry.com/badge/top.stylefuse/quantedge-labs)](https://mcptry.com/servers/top.stylefuse/quantedge-labs)
[![Settlement-verified on PayAPI Market](https://payapi.market/badge/cme-fedwatch-vs-polymarket-fomc-arbitrage-api.svg)](https://payapi.market/api/cme-fedwatch-vs-polymarket-fomc-arbitrage-api)

Zero-dependency Python 3.10+ engine and live terminal computing **European day-ahead electricity spot prices (EUR/MWh)** across ENTSO-E bidding zones (`DE-LU, FR, NL, BE, ES, IT-North, SE3, NO1, DK1, PL`) via Fraunhofer ISE (`api.energy-charts.info`) plus **UK National Grid Carbon Intensity (`gCO2/kWh`)** and exact cheapest **1h / 3h / 6h optimal dispatch windows** for:

- GPU / AI training & batch inference scheduling
- DePIN compute nodes & Bitcoin/crypto mining load shifting
- Grid-scale battery storage arbitrage & virtual power plants
- Autonomous energy & climate AI agents

## Live Free Dashboard
- **Real-time European Power Dispatch Terminal**: https://stylefuse.top/energy/
- **Full QuantEdge Labs Suite (8 Zero-Dep Kits)**: https://stylefuse.top/store/

## Instant CLI Usage (Zero `pip install`, Zero API Keys)
```bash
python3 -c 'import json, x402_energy_web_tools as e; print(json.dumps(e.fetch_energy_grid_dispatch("DE-LU"), indent=2))'
```

## Pay-Per-Call Hosted API (`$0.003` Base USDC via x402 v2) & Remote MCP
No signup, no API key, instant settlement on Base Mainnet (`eip155:8453`):
- **HTTP x402 Endpoint**: `GET https://stylefuse.top/x402/v1/energy/grid-power-carbon-dispatch?bzn=DE-LU` (`$0.003 USDC`)
- **Official MCP Registry**: `top.stylefuse/quantedge-labs` -> `POST https://stylefuse.top/x402/mcp` (tool `energy_grid_power_carbon_dispatch`)
- **Bonus Tools in Same Module**:
  - `scan_prompt_injection_guard(text)` — sub-5ms deterministic indirect prompt-injection & wallet-hijack guard (`$0.002` x402)
  - `detect_website_tech_stack(url)` — live Shopify theme, payment gateways, ad pixels & CDN profiler (`$0.004` x402)

## License
MIT License — Copyright (c) 2026 QuantEdge Labs
