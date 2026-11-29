# Flat Finder MCP Directory & Registry Submission Kit

All discovery files are live on Cloudflare Pages:
- **Streamable HTTP MCP Endpoint:** `https://tabkhan.fyi/flat-finder/mcp` (alternate: `https://flat-finder.pages.dev/mcp`)
- **MCP Server Card:** `https://tabkhan.fyi/flat-finder/.well-known/mcp/server-card.json` (alias: `/.well-known/mcp.json`)
- **LLM Index:** `https://tabkhan.fyi/flat-finder/llms.txt`
- **Robots:** `https://tabkhan.fyi/flat-finder/robots.txt`
- **Official Registry Manifest:** [`server.json`](../../server.json)

---

## 1. Official MCP Registry (`registry.modelcontextprotocol.io`) — Submit First
*(Feeds GitHub MCP Registry, Glama, PulseMCP, and major MCP clients automatically.)*

```bash
# Install mcp-publisher CLI (macOS/Linux)
brew install mcp-publisher
# or: go install github.com/modelcontextprotocol/registry/cmd/publisher@latest

# Authenticate with GitHub (authorizes io.github.tabish527112/* namespace)
mcp-publisher login github

# Publish repo-root server.json
mcp-publisher publish
```

Verify live listing:
```bash
curl -s "https://registry.modelcontextprotocol.io/v0.1/servers?search=flat-finder" | jq .
```

---

## 2. Anthropic Claude Connectors Directory (Self-Serve)
1. Open Claude Settings → **Connectors** → **Submit a Connector** (or Claude Directory submission portal).
2. **Name:** `Flat Finder (India Housing Societies)`
3. **Remote MCP URL:** `https://tabkhan.fyi/flat-finder/mcp`
4. **Authentication:** `None (Public read-only)`
5. **Category:** `Real Estate / Data & Research`
6. **Description:**
   > Search, filter, and compare 12,311+ Bengaluru & Gurugram housing societies by verified floor-plan bedroom dimensions, multi-portal buy/rent medians, K-RERA & HRERA legal dossiers, Core Khata status, CPCB air quality, Cauvery/GMDA water zones, and 30 m Copernicus DEM flood screening. Zero auth, zero broker spam.
7. *(All 5 tools already include strict `readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: false` annotations required by Claude Connector review.)*

---

## 3. OpenAI ChatGPT & Codex Plugins Directory
Zip `docs/mcp-submissions/plugin.json` + `docs/mcp-submissions/mcp.json` and upload via the ChatGPT Plugins Directory dashboard:
```bash
zip -j flat-finder-chatgpt-plugin.zip docs/mcp-submissions/plugin.json docs/mcp-submissions/mcp.json
```

---

## 4. Glama (`glama.ai/mcp/servers`) & `mcp.so`
- **Glama:** Visit https://glama.ai/mcp/servers → **Add Server** → paste `https://github.com/tabish527112/flat-finder-mcp` and remote URL `https://tabkhan.fyi/flat-finder/mcp`.
- **mcp.so:** Visit https://mcp.so/submit → submit name `Flat Finder`, GitHub URL `https://github.com/tabish527112/flat-finder-mcp`, remote endpoint `https://tabkhan.fyi/flat-finder/mcp`.

---

## 5. Awesome-MCP GitHub PR Entries (Ready to Open)

### A. `punkpeye/awesome-remote-mcp-servers`
Category: `Location / Real Estate` (or `Data & Analytics`):
```markdown
- **[Flat Finder](https://tabkhan.fyi/flat-finder/)** (`https://tabkhan.fyi/flat-finder/mcp`) — Zero-auth Indian housing society intelligence covering 12,311+ Bengaluru & Gurugram societies with verified bedroom dimensions, multi-portal prices, K-RERA/HRERA legal dossiers, flood terrain, and CPCB AQI.
```

### B. `TensorBlock/awesome-mcp-servers`
Category: `Real Estate`:
```markdown
- [tabish527112/flat-finder-mcp](https://github.com/tabish527112/flat-finder-mcp) — Remote Streamable HTTP MCP server (`https://tabkhan.fyi/flat-finder/mcp`) for searching, comparing, and auditing 12,311+ Bengaluru & Gurugram housing societies by verified bedroom dimensions, K-RERA/HRERA legal records, water zones, and flood risk.
```
