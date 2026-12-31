# KelvinLab Lighting MCP

![Philips WarmGlow 2700K vs IKEA Solhetta 4000K comparison card](https://kelvinlab.org/api/visual/compare?left=philips-warmglow&right=ikea-solhetta-e27-806-4000k)

Official public connector, agent manifests, and documentation for the **KelvinLab Lighting MCP** server at [`https://kelvinlab.org/mcp`](https://kelvinlab.org/mcp).

Connect any MCP compatible assistant to search, compare, and audit **334 verified European LED light bulbs** (**327 registered in EU EPREL**, **286 unique EAN barcodes**, and **48 IKEA article numbers**) with calibrated room previews, official EU EPREL lab metrics, dynamic SVG comparison cards, and an interactive MCP App viewer.

* Zero API key or signup required
* All 7 tools are read only and idempotent
* Returns `kelvinlab.org` preview links (`?src=mcp`) alongside verified lab specs
* Built on Streamable HTTP (`v2.0.1`) with SEP 1865 MCP App UI (`ui://kelvinlab/viewer.html`)

## Connect

Add this remote server configuration to Claude Desktop, Claude Code, Cursor, VS Code, or any MCP client supporting Streamable HTTP:

```json
{
  "mcpServers": {
    "kelvinlab": {
      "type": "http",
      "url": "https://kelvinlab.org/mcp"
    }
  }
}
```

Or use the included [`.mcp.json`](./.mcp.json), [`.cursor-plugin/plugin.json`](./.cursor-plugin/plugin.json), [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json), and [`gemini-extension.json`](./gemini-extension.json) manifests.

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

Every tool sets `annotations: { readOnlyHint: true, idempotentHint: true, openWorldHint: false }` and returns official EU EPREL fields when available (`cieX`, `cieY`, `duv`, `efficacyLmW`, `flickerPstLm`, `stroboscopicSvm`, `sdcm`, `flickerPassEu`, `eprelId`, `eprelUrl`, `eprelSpdSheetUrl`, `verdict`).

## Resources and Prompts

* Interactive MCP App UI: `ui://kelvinlab/viewer.html` (`text/html;profile=mcp-app`)
* Catalog summary resource: `kelvinlab://catalog/summary`
* Kelvin guide resource: `kelvinlab://guides/kelvin-chart`
* Per bulb dossier template: `kelvinlab://bulb/{id}`
* Prompts: `choose_room_bulb`, `audit_bulb_by_ean`, `compare_two_bulbs`

## Glama Connector

[![KelvinLab MCP connector](https://glama.ai/mcp/connectors/org.kelvinlab/incandescence-lighting-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/org.kelvinlab/incandescence-lighting-mcp)

Visit the [KelvinLab MCP connector listing on Glama](https://glama.ai/mcp/connectors/org.kelvinlab/incandescence-lighting-mcp) to:

* browse all available tools and check the quality score
* test the live endpoint online using [MCP Inspector](https://glama.ai/mcp/inspector)

## Dynamic SVG Comparison Cards

Embed live CDN cached `1200x630` photometric comparison cards directly in Markdown, web apps, or chat responses:

```text
https://kelvinlab.org/api/visual/compare?left=philips-warmglow&right=ikea-solhetta-e27-806-4000k
```

## Links and Discovery

* Human install guide: [https://kelvinlab.org/en/mcp/](https://kelvinlab.org/en/mcp/)
* Main site and comparator: [https://kelvinlab.org](https://kelvinlab.org)
* MCP discovery manifest: [https://kelvinlab.org/.well-known/mcp.json](https://kelvinlab.org/.well-known/mcp.json)
* OpenAPI 3.1 schema: [https://kelvinlab.org/openapi.json](https://kelvinlab.org/openapi.json)
* LLM reference: [https://kelvinlab.org/llms.txt](https://kelvinlab.org/llms.txt) and [https://kelvinlab.org/llms-full.txt](https://kelvinlab.org/llms-full.txt)
* Official MCP Registry entry: `org.kelvinlab/incandescence-lighting-mcp`

## Scope

This public repository contains only the connector documentation, skill definition, and registry manifests for the hosted KelvinLab Lighting MCP endpoint. Photometric datasets, EU EPREL ingestion pipelines, and the WebGL2 darkroom site remain hosted on [`kelvinlab.org`](https://kelvinlab.org).

## License

MIT. See [LICENSE](./LICENSE).
