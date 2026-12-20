# FitLink AI — Robot Vacuum Accessory Compatibility API & MCP

**Verify before you buy.** Evidence-based compatibility intelligence for AI shopping agents and commerce developers.

FitLink AI is an independent private pilot that checks replacement filters, dust bags and other selected Roborock accessories against recorded US manufacturer listing evidence. It complements product search; it does not authorize purchases or guarantee physical fit.

## Discover and connect

- [Website](https://fitlink-ai.onrender.com/)
- [API documentation](https://fitlink-ai.onrender.com/docs) · [OpenAPI JSON](https://fitlink-ai.onrender.com/openapi.json)
- [Agent guide](https://fitlink-ai.onrender.com/llms.txt) · [Health](https://fitlink-ai.onrender.com/health)
- [Official MCP Registry listing](https://registry.modelcontextprotocol.io/?q=fitlink-ai)

MCP endpoint: `https://fitlink-ai.onrender.com/mcp` (Streamable HTTP, Bearer authentication). Registry name: `io.github.mirrorwolf202-arch/fitlink-ai`, version `0.5.0`. Discovery preview V0.6 uses the V0.5 verification engine.

## What the service does

- Search accessory groups by device model and country.
- Verify supported official listing URLs, internal group IDs or previously verified identifiers.
- Return structured compatibility status, source, evidence grade and review date.
- Distinguish missing evidence, explicit incompatibility and conflicting evidence.

## Example (illustrative, not a live result)

Request: `{"model":"Roborock S8 Pro Ultra","part":"F01","region":"US"}`

Response excerpt: `{"status":"compatible","evidence_grade":2,"sku_verified":false,"purchase_authorized":false}`

F01 is an internal group identifier, not a retail SKU. Actual results depend on current recorded evidence.

## Developer documentation

- [Quickstart](QUICKSTART.md)
- [MCP integration](MCP.md)
- [REST API](API.md)
- [Verification policy](VERIFICATION_POLICY.md)
- [Registry metadata](server.json)

## Access and limitations

Private pilot only. A provisioned API key and client configuration are required. No public signup, anonymous live verification, live pricing, inventory, checkout or purchase approval. Retail SKU validation is incomplete. Registry listing is not a quality certification. FitLink AI is not affiliated with Roborock. This repository contains documentation, not the server implementation or an open-source software distribution.
