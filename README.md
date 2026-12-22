[![AllMCPs Verified](https://allmcps.com/api/badge/paperloo-compliance-mcp)](https://allmcps.com/mcp/paperloo-compliance-mcp?verify=ef42d9d3-890d-48bb-bf35-3a69c7dab0f5)

# Paperloo MCP Server

[![Listed on clauderules.net](https://clauderules.net/api/badge/io-github-yassinemohamedali-paperloo)](https://clauderules.net/mcp/io-github-yassinemohamedali-paperloo)

**Paperloo** is website compliance operations for digital agencies, delivered as a remote MCP server. It runs the same loop your compliance work already follows: **Detect > Explain > Fix > Verify > Document**.

- **Detect**: live audits of TLS, security headers, cookies and third-party trackers, WCAG 2.1 AA, and EU AI Act Article 50 disclosures.
- **Explain**: every finding arrives with the statute or standard behind it and the priority to fix it.
- **Fix**: Consent Mode v2 defaults, Google Tag Manager wiring, and pre-consent tracker blocking, with ready-to-paste embed snippets.
- **Verify**: re-audit a site and get a verification hash, an evidence summary and an embeddable badge that states what was measured.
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

- `audit_site`: Runs a live HTTP/HTTPS multi-vector audit checking TLS, security headers, cookies, tracking scripts, Consent Mode v2, legal policy links, WCAG 2.1 AA DOM metrics, and EU AI Act disclosures.
- `audit_accessibility`: Evaluates a target URL against WCAG 2.1 AA, WCAG 2.1 AAA, or U.S. Section 508 standards for alt text, landmarks, form labels, title, and language attributes.
- `audit_ai_transparency`: Evaluates a live website for EU AI Act Article 50 transparency and GDPR Article 22 readiness, including AI chatbot detection, disclosures, and AI crawler policies.
- `configure_cookie_banner`: Updates and persists cookie consent banner UI settings, Google Consent Mode v2 synchronization, and pre-consent tracker blocking for a monitored site.
- `get_cookie_banner_script`: Generates a framework-specific cookie consent banner embed snippet (`html`, `react`, `nextjs`, `wordpress`, `webflow`, `shopify`) with Consent Mode v2 default `denied` initialization.
- `get_consent_banner_code`: Generates developer Google Consent Mode v2 integration code supporting `v2_basic` and `v2_advanced` modes across `html`, `react`, `nextjs`, and `vue`.
- `configure_gtm_integration`: Configures and saves a Google Tag Manager container binding, Consent Mode v2 default signals, and consent update trigger settings for a monitored site.
- `get_gtm_container_setup`: Generates ready-to-install Google Tag Manager `<head>` and `<body>` snippets pre-populated with Consent Mode v2 defaults and consent trigger recipes.
- `scan_cookies`: Scans a target URL for `Set-Cookie` headers and third-party tracking scripts, returning an inventory grouped into Necessary, Analytics, Marketing, and Preferences.
- `generate_documents`: Synthesizes a tailored legal document suite (Privacy, Terms, Cookie Policy, EULA, Acceptable Use, Disclaimer, Return Policy, Accessibility Statement) from company and jurisdiction inputs.
- `generate_docs_questionnaire`: Synthesizes a legal compliance document suite from answers gathered against the structured intake questionnaire schema.
- `generate_dpa`: Generates a standalone GDPR Article 28 Data Processing Addendum (DPA) in Markdown between a named Data Controller and Data Processor.
- `verify_compliance`: Evaluates a registered site's audit evidence and issues a verification hash, an evidence summary, an inline SVG badge that states what was measured, and an HTML embed snippet.
- `list_sites`: Lists monitored website properties belonging to your organization with status filters (`all`, `active`, `compliant`, `needs_audit`) and pagination.
- `get_site`: Retrieves the full stored profile for a single monitored website, including cookie banner configuration, GTM settings, legal documents, and embed snippets.
- `add_site`: Registers a new monitored website property in your Paperloo workspace with default GDPR/CCPA jurisdictions and embed script.
- `delete_site`: Permanently removes a monitored website property and its associated compliance records after explicit domain confirmation.
- `get_questionnaire_schema`: Returns the structured compliance intake questionnaire schema scoped by document type.
- `export_documents`: Exports legal compliance documents attached to a monitored site in Markdown, semantic HTML, or structured JSON format.

## Example Prompts

1. **Full Client Compliance Audit**
   > Audit `https://example.com` using Paperloo for GDPR, CCPA, pre-consent cookie tracking, Google Consent Mode v2 defaults, WCAG 2.1 AA accessibility, and EU AI Act Article 50 disclosures, then summarize prioritized remediation steps.

2. **Client Onboarding & Consent Setup**
   > Register `https://client-site.com` as "Client Co" in Paperloo, scan its cookies, configure Google Consent Mode v2 with GTM container `GTM-XXXXXXX`, and generate a Privacy Policy and Cookie Policy for GDPR and CCPA.

## Links

- **Paperloo Website:** [https://paperloo.vercel.app](https://paperloo.vercel.app)
- **LLM & Agent Guide:** [https://paperloo.vercel.app/llms.txt](https://paperloo.vercel.app/llms.txt)
