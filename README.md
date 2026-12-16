<img src="taxai.png" alt="TaxAI" width="72">

# TaxAI MCP

Use [TaxAI](https://taxai.tech/) to estimate UAE VAT and corporate tax. Supported OAuth clients can also read company books, payment reports and compliance deadlines.

## Gemini CLI

Run `gemini extensions install https://github.com/marsolab/taxai-mcp` and review the extension permissions. Restart Gemini CLI and check `/mcp list`. This extension selects three public calculators. It sends numeric inputs to TaxAI. Use sample amounts when trying it out.

- Calculate VAT on AED 100 output VAT and AED 40 input VAT. Expect AED 60 payable.
- Check VAT registration for AED 400,000 in taxable supplies over the last 12 months. Expect a mandatory registration assessment.
- Estimate standard UAE corporate tax for AED 5 million revenue and AED 800,000 taxable income without relief. Expect AED 38,250.

Calculator inputs are in AED. Monetary results in fils must be divided by 100 once. Check the returned assumptions before relying on any estimate.

## TaxAI calculators for other assistants

For a custom connector, select Streamable HTTP, enter `https://mcp.taxai.tech/calculators` and choose no authentication. Only three read-only tools are available. No company records are accessible through this endpoint. Send amounts and tax assumptions only. Never include personal identifiers or account information.

Merge the TaxAI entry into the relevant configuration, preserving any other servers.

| Client | Configuration | Example |
| --- | --- | --- |
| Cursor | MCP settings, mcp.json | [JSON](clients/cursor.json) |
| VS Code with GitHub Copilot | .vscode/mcp.json | [JSON](clients/vscode.json) |
| Codex | ~/.codex/config.toml | [TOML](clients/codex.toml) |

Use the examples above to test. Two additional VAT checks are AED 70 output and AED 120 input (AED 50 recoverable), and zero for both amounts (nothing payable). These are estimates. TaxAI does not submit a return or initiate a payment.

## Remote MCP server

Use Streamable HTTP at `https://mcp.taxai.tech/mcp`. The hosted catalog is read-only. Private reports require a supported OAuth client, a TaxAI account, and access to the relevant company. TaxAI checks redirect URLs against a client allowlist. If the callback is unregistered, send the client name and its public callback address to support@taxai.tech. Keep passwords, tokens and provider keys out of messages.

For example, ask a connected assistant to compare Stripe, Polar and Lemon Squeezy sales and refunds for a closed month. Confirm the company and date range. An empty report means no imported activity was found for that selection. Reported payment movements may already be included in the books.

[Setup and access](https://taxai.tech/support/mcp/) · [Privacy](https://taxai.tech/privacy/) · [Terms](https://taxai.tech/terms/)
