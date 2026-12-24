[![AllMCPs Verified](https://allmcps.com/api/badge/paperloo-compliance-mcp)](https://allmcps.com/mcp/paperloo-compliance-mcp?verify=ef42d9d3-890d-48bb-bf35-3a69c7dab0f5)

# Paperloo MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-yassinemohamedali-paperloo-mcp-54521308/badge.svg)](https://www.tensorblock.co/mcp/servers/github-yassinemohamedali-paperloo-mcp-54521308)


[![Listed on clauderules.net](https://clauderules.net/api/badge/io-github-yassinemohamedali-paperloo)](https://clauderules.net/mcp/io-github-yassinemohamedali-paperloo)

**Paperloo** gives digital agencies tools to inspect website privacy and consent signals, save consent settings, and draft policies over MCP. It does not determine legal compliance.

- **Detect**: inspect HTTPS, response headers, cookie headers and tracker references. Optional checks cover selected accessibility and AI disclosure markers in the fetched HTML.
- **Explain**: see what the scan observed, what it could not measure, and suggested next checks.
- **Configure**: save banner and Google Consent Mode settings, and get embed snippets to install and test on the live site.
- **Review audit records**: retrieve stored technical audit results and their timestamp, a record ID, a legacy status label, and inline SVG badge markup. This does not run a new audit or certify compliance. There is no hosted badge or HTML embed snippet.
- **Document**: policy suites, DPAs and accessibility statements drafted from your jurisdiction and company inputs, for counsel to review.

Run it from Claude Desktop, Cursor, or any MCP client. Discovery is open; tool calls need a workspace API key.

## What the audits found

The measurements behind the tool, published separately so you can read them without installing anything: [158 agency sites, one clean browser each: 44% fired trackers before anyone consented](https://dev.to/yassinemohamedali/158-agency-sites-one-clean-browser-each-44-fired-trackers-before-anyone-consented-pok) (20 December 2026).

## Remote Endpoint

- **URL:** `https://paperloo.vercel.app/api/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0)

## Authentication

- **Discovery (No API key required):** `initialize`, `notifications/initialized`, `ping`, and `tools/list` work without credentials.
- **Tool Execution & Workspace Access (API key required):** All `tools/call` invocations (and reading resources or rendering prompts) require a Paperloo workspace API key sent either as the `X-API-Key` header or as a `Bearer` token (`Authorization: Bearer <YOUR_PAPERLOO_API_KEY>`).

You can create and manage workspace API keys from your Paperloo account dashboard at [https://paperloo.vercel.app](https://paperloo.vercel.app).

## Client Setup

### Claude Desktop

Add the following configuration to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "paperloo": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://paperloo.vercel.app/api/mcp",
        "--header",
        "X-API-Key:<YOUR_PAPERLOO_API_KEY>"
      ]
    }
  }
}
```

### Cursor

Add the following configuration to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in your project):

```json
{
  "mcpServers": {
    "paperloo": {
      "url": "https://paperloo.vercel.app/api/mcp",
      "headers": {
        "X-API-Key": "<YOUR_PAPERLOO_API_KEY>"
      }
    }
  }
}
```

*(Alternatively, replace `"X-API-Key": "<YOUR_PAPERLOO_API_KEY>"` with `"Authorization": "Bearer <YOUR_PAPERLOO_API_KEY>"`.)*

## Available Tools

- `audit_site`: Checks a page’s HTTPS, response headers, response cookies, and tracker, consent and policy markers in HTML. By default it checks selected accessibility and AI disclosure markers. The optional browser pass is reported separately if available. Static scores summarize the technical checks, not legal compliance or proof that tags were blocked.
- `audit_accessibility`: Checks the fetched HTML for alt attributes, landmarks, form labels, a title and page language. Reference settings affect scoring; the tool does not establish WCAG or Section 508 conformance.
- `audit_ai_transparency`: Looks for possible assistant and disclosure markers in the HTML it reads. Does not assess AI Act or GDPR compliance, automated decisions, or crawler policies. It can miss widgets injected by JavaScript.
- `configure_cookie_banner`: Saves banner appearance and settings for Consent Mode v2 and tracker blocking. Returns a preview and embed snippet, without installing or testing the banner.
- `get_cookie_banner_script`: Returns banner embed code for `html`, `react`, `nextjs`, `wordpress`, `webflow`, or `shopify`, with saved consent defaults or denied fallbacks.
- `get_consent_banner_code`: Generates developer Google Consent Mode v2 integration code supporting `v2_basic` and `v2_advanced` modes across `html`, `react`, `nextjs`, and `vue`.
- `configure_gtm_integration`: Configures and saves a Google Tag Manager container binding, Consent Mode v2 default signals, and consent update trigger settings for a monitored site.
- `get_gtm_container_setup`: Generates ready-to-install Google Tag Manager `<head>` and `<body>` snippets pre-populated with Consent Mode v2 defaults and consent trigger recipes.
- `scan_cookies`: Categorizes cookies from response headers and tracking references from HTML. It does not run scripts, so an empty result does not prove there are no cookies or trackers.
- `generate_documents`: Drafts website policies, terms, and related notices from company details and reported practices. Review them before publishing.
- `generate_docs_questionnaire`: Drafts website policies and notices from answers to the intake questionnaire.
- `generate_dpa`: Returns a Markdown Data Processing Addendum draft for named parties. Missing terms, including the processor’s actual safeguards and sub-processor authorization, are marked for the parties to complete and review.
- `verify_compliance`: Reads stored audit results for a registered site. Returns the audit timestamp, a record ID, legacy status fields and an inline SVG badge that states whether an audit is on record. Does not re-audit the site or issue a compliance verdict. `badge_embed` is `null`.
- `list_sites`: Lists owned site records and saved audit summaries. The legacy `compliant` filter selects records with an audit score of at least 90; it does not indicate legal status.
- `get_site`: Retrieves stored site details, settings, documents and embed snippets. A stored findings narrative reflects the date of its audit.
- `add_site`: Registers a new monitored website property in your Paperloo workspace with default GDPR/CCPA jurisdictions and embed script.
- `delete_site`: Permanently removes a monitored website property and its associated compliance records after explicit domain confirmation.
- `get_questionnaire_schema`: Returns intake questions grouped by draft document type.
- `export_documents`: Exports stored website documents in Markdown, HTML or JSON without changing them.

## Example Prompts

1. **Technical Website Audit**
   > Inspect `https://example.com` with Paperloo. Summarize the HTTPS and response-header observations, cookie and consent markers, and the selected accessibility and AI disclosure checks. State what the scan could not measure.

2. **Client Onboarding & Consent Setup**
   > Register `https://client-site.com` as "Client Co" in Paperloo, scan its cookie headers, save GTM container `GTM-XXXXXXX`, and draft a Privacy Policy and Cookie Policy for review.

## Links

- **Paperloo Website:** [https://paperloo.vercel.app](https://paperloo.vercel.app)
- **LLM & Agent Guide:** [https://paperloo.vercel.app/llms.txt](https://paperloo.vercel.app/llms.txt)
