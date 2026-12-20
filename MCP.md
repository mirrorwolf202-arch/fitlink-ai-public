# MCP integration

Registry identifier: `io.github.mirrorwolf202-arch/fitlink-ai` (0.5.0).

Endpoint: `https://fitlink-ai.onrender.com/mcp`  
Transport: Streamable HTTP  
Header: `Authorization: Bearer <YOUR_PILOT_API_KEY>`

Use a client that supports remote Streamable HTTP and custom authorization headers. Configure the endpoint and provisioned credential through the client's secure settings, then initialize the MCP session and discover tools with `tools/list`. Client interfaces and policies vary; registry publication does not automatically connect the server to a client.

| Tool | Arguments | Purpose |
| --- | --- | --- |
| `search_accessories` | `model`, `region`, optional `part_type` | Search recorded compatible accessory evidence; inspect `review_required` too. |
| `verify_compatibility` | `model`, `part`, `region` | Check a supported official URL, internal group ID or verified identifier. |

Example tool arguments (not live results):

```json
{"model":"Roborock S8 Pro Ultra","region":"US","part_type":"filter"}
```

```json
{"model":"Roborock S8 Pro Ultra","part":"F01","region":"US"}
```

Never interpret `purchase_authorized: false` as permission to buy. If exact seller-product identity is uncertain, hold the purchase and seek additional evidence. Unknown is not incompatible. Do not send credentials in prompts or publish them in logs.
