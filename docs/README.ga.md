[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Gaeilge**

# Taighde Dlí Oifigiúil do do Chúntóir IS — Éire (`ie-legal-mcp`)

Soláthraíonn an stór seo freastalaí Model Context Protocol (MCP) inléite amháin a nascann d'fheidhmchlár IS (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) go díreach le Leabhar Reachtanna na hÉireann (`irishstatutebook.ie`), Tithe an Oireachtais, agus breithiúnais Chúirteanna na hÉireann (`courts.ie` — An Chúirt Dúiche, An Chúirt Chuarda, An Ard-Chúirt, An Chúirt Achomhairc agus An Chúirt Uachtarach).

**Saor in Aisce & Foinse Oscailte (MIT) · Inléite amháin ó thairseacha oifigiúla · Gan eochracha API · Gan rochtain ar chomhaid phearsanta · Díshuiteáil le 1 chlic**

---

## Suiteáil Éasca (Gan Códú, Gan ZIP)

> [!TIP]
> **Suiteálaí 1 Chomhad (Gan ZIP de dhíth):** Íoslódáil an t-aon chomhad thíos agus déan cliceáil dúbailte air — íoslódálann sé na comhaid riachtanacha go léir ó GitHub go huathoibríoch sa chúlra agus osclaíonn sé an fhuinneog shuiteála. Tá an ZIP iomlán (`<> Code` → `Download ZIP`) ar fáil mar rogha freisin.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/ie-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/ie-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - An dteastaíonn níos mó ná tír amháin uait? Úsáid an **[Suiteálaí Aontaithe Il-Tíre (jurisatlas/cli)](https://github.com/jurisatlas/cli)** nó **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Íoslódáil 1 Chomhad:** Cliceáil ar an nasc Windows (`.bat`) nó macOS (`.command`) thuas (nó an ZIP iomlán roghnach).
2. **Déan Cliceáil Dúbailte:** Íoslódálann an tosaitheoir na comhaid is déanaí ó GitHub go huathoibríoch sa chúlra agus osclaíonn sé an suiteálaí amhairc.
3. **Nasc do Chliaint IS:** Athbhreithnigh na feidhmchláir IS a braitheadh go huathoibríoch (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), cliceáil ar **Install to Selected AI Clients**, agus atosaigh d'fheidhmchlár IS.

**Nóta do ChatGPT Desktop / Web & Claude Web:** Úsáideann na haipeanna seo URL iargúlta HTTPS MCP (`--transport streamable-http`, féach thíos).

### Conas Ceangal trí Nasc MCP nó JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `ie-legal-mcp` via `https://github.com/jurisatlas/ie-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `ie-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>An bhfeiceann tú rabhadh Windows SmartScreen nó macOS Gatekeeper? (Gnáth & Sábháilte)</b></summary>

- **Windows (SmartScreen):** Cliceáil ar **More info** → **Run anyway**.
- **macOS (Gatekeeper / Sequoia):** Oscail **System Settings → Privacy & Security** agus cliceáil ar **Open Anyway**.

</details>

**Slándáil & Díshuiteáil le 1 Chlic:** Oibríonn an uirlis seo i mód inléite amháin ar thairseacha poiblí oifigiúla agus ní dhéanann sé teagmháil le haon chomhaid phearsanta. Chun é a bhaint, oscail an suiteálaí arís agus cliceáil ar **Uninstall / Remove**.

---

## Bain triail as anois: 3 leideanna samplacha

1. > Fíoraigh an tagairt `[2024] IESC 10 or [2024] IECA 45` i gcláir oifigiúla na hÉireann (Éire) agus déan achoimre ar an bpríomhriail.
2. > Déan taighde ar reachtaíocht reatha agus cásdlí in Éire maidir le ceist dhlíthiúil ar leith le naisc oifigiúla.
3. > Léarscáiligh ordlathas trí chéim na gcúirteanna in Éire agus aimsigh breithiúnais le déanaí ón gCúirt Achomhairc.

---

## Ordlathas na gCúirteanna agus Foinsí Oifigiúla

| Céim Bhreithiúnach | Cúirteanna Clúdaithe |
|:---|:---|
| **Céad Chéim (An Chúirt Dúiche, An Chúirt Chuarda & An Ard-Chúirt)** | District Court of Ireland, Circuit Court of Ireland & High Court of Ireland (IEHC) |
| **Achomharc (An Chúirt Achomhairc — IECA)** | Court of Appeal of Ireland (IECA — Civil & Criminal) |
| **An Chúirt Uachtarach (IESC)** | Supreme Court of Ireland / Cúirt Uachtarach na hÉireann (IESC) |

- **electronic Irish Statute Book (irishstatutebook.ie) & Oireachtas Open Data API:** [https://www.irishstatutebook.ie](https://www.irishstatutebook.ie) (`irishstatutebook.ie`, `oireachtas.ie`)
- **Courts Service of Ireland Judgments Registry (courts.ie/judgments — IEHC, IECA, IESC):** [https://www.courts.ie/judgments](https://www.courts.ie/judgments) (`courts.ie`, `bailii.org`)

---

<details>
<summary><b>Tagairt Theicniúil d'Fhorbróirí (6 Uirlis MCP, 3 Leideanna, uvx, JSON Lámhleabhar & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Ireland. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Ireland, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Court of Appeal of Ireland (IECA), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Ireland. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Ireland citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/ie-legal-mcp/archive/refs/heads/main.zip ie-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/ie-legal-mcp/archive/refs/heads/main.zip ie-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "ie-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/ie-legal-mcp/archive/refs/heads/main.zip",
        "ie-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "ie-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/ie-legal-mcp/archive/refs/heads/main.zip",
        "ie-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Ní Comhairle Dhlíthiúil é seo:** Is uirlis taighde é JurisAtlas. Fíoraigh reachtaíocht agus breithiúnais i gcónaí sna foinsí oifigiúla. Ní thagann ach `VERIFIED_OFFICIAL_RECORD` ó API oifigiúil. ([MIT License](../LICENSE))
