---
name: incandescence-lighting
description: Search, compare, audit, and recommend 334 verified EU LED light bulbs with calibrated room previews, official EU EPREL data, EAN barcodes, flicker metrics, and an interactive MCP App viewer via https://kelvinlab.org/mcp.
---

# KelvinLab Lighting MCP

Connect to the free Streamable HTTP MCP server at `https://kelvinlab.org/mcp` (no API key required). Every tool is read only and returns `kelvinlab.org` preview links (`?src=mcp`), full EU EPREL lab specs, calibrated room renders, and dynamic SVG comparison cards.

## Tools

| Tool | Purpose |
| --- | --- |
| `recommend_bulbs` | Recommend top 3 verified EU LED bulbs for a room, fixture, priority, and country. |
| `compare_bulbs` | Compare any two bulbs with full photometric deltas and a dynamic SVG visual comparison card. |
| `search_bulbs` | Filter all 334 verified EU bulbs by socket, Kelvin, lumens, CRI, dimmability, brand, or EAN (limit capped at 20). |
| `check_bulb_fit` | Verify physical bulb dimensions (`lengthMm`, `diameterMm`) against lampshade clearance. |
| `get_bulb_details` | Look up full EU EPREL photometric dossier and flicker audit by bulb id, EAN, EPREL id, or Amazon ASIN. |
| `find_replacement_bulb` | Convert old incandescent or halogen watts into top 3 LED upgrades with yearly savings estimates. |
| `calculate_room_lumens` | Calculate target lux, total lumens, lumens per bulb, and matching local models for any room size. |

## Resources and Prompts

* Interactive MCP App UI: `ui://kelvinlab/viewer.html` (`text/html;profile=mcp-app`)
* Catalog summary resource: `kelvinlab://catalog/summary`
* Kelvin guide resource: `kelvinlab://guides/kelvin-chart`
* Per bulb dossier template: `kelvinlab://bulb/{id}`
* Prompts: `choose_room_bulb`, `audit_bulb_by_ean`, `compare_two_bulbs`

## Discovery Endpoints

* Human install guide: `https://kelvinlab.org/en/mcp/`
* Dynamic SVG comparison cards: `https://kelvinlab.org/api/visual/compare?left=philips-warmglow&right=ikea-solhetta-e27-806-4000k`
* MCP manifest: `https://kelvinlab.org/.well-known/mcp.json`
* OpenAPI 3.1: `https://kelvinlab.org/openapi.json`
* LLM reference: `https://kelvinlab.org/llms.txt` and `https://kelvinlab.org/llms-full.txt`
