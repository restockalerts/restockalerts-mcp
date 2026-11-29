# RestockAlerts MCP

[![RestockAlerts MCP connector](https://glama.ai/mcp/connectors/io.github.restockalerts/restockalerts-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.restockalerts/restockalerts-mcp)

[RestockAlerts](https://restockalerts.com) MCP is a remotely hosted Model Context Protocol (MCP) server. Connect a compatible AI assistant to browse supported Hermès styles, look up product details and historical restock observations, and manage your own RestockAlerts reminders.

This repository is the public connection guide for the hosted service. You do not need to deploy a server, and this repository does not contain server source code.

The data is historical observation data. It is not a live inventory check, it does not predict when an item will restock, and it does not guarantee that a product can be purchased.

RestockAlerts is not affiliated with or endorsed by Hermès.

## MCP Server URL

```
https://mcp.restockalerts.com/mcp
```

Transport: Streamable HTTP (remotely hosted).

OAuth protected resource metadata:

```
https://mcp.restockalerts.com/.well-known/oauth-protected-resource
```

## Quick Start

Full setup walkthrough: [How to set up and use the RestockAlerts MCP server](https://restockalerts.com/guide/how-to-setup-and-use-restockalerts-mcp-server/) · [日本語: RestockAlerts MCPサーバーの設定と使い方](https://restockalerts.com/ja/guide/how-to-setup-and-use-restockalerts-mcp-server/) · [Español: cómo configurar el servidor MCP de RestockAlerts](https://restockalerts.com/es/guide/how-to-setup-and-use-restockalerts-mcp-server/)

1. In a compatible MCP client, add a remote MCP server.
2. Set the server URL to `https://mcp.restockalerts.com/mcp`.
3. Use the public tools to query supported regions, Hermès styles, product details, and historical restock observations. No RestockAlerts login is required for those tools.
4. When you want to view or change your own alerts, complete the client's OAuth sign-in in the browser. Do not paste your password or access token into the chat.

Clients such as Claude and Codex can connect to remote MCP servers. Setup details vary by client and version, and not every client or version has been verified with this service. This server is not claimed to be listed in the ChatGPT app directory.

### Claude Code

From the official [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp):

```bash
claude mcp add --transport http restockalerts https://mcp.restockalerts.com/mcp
```

### Claude (claude.ai and Claude Desktop)

Custom remote MCP connectors are documented in Anthropic's [custom connectors guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp). On individual Pro and Max plans:

1. Open **Customize > Connectors**.
2. Click **+ Add**, then **Add custom connector**.
3. Enter a name, such as `RestockAlerts`.
4. Enter the server URL exactly: `https://mcp.restockalerts.com/mcp`.
5. Review the authentication settings Claude detects, then finish adding the connector.
6. When prompted, sign in to RestockAlerts in the browser. You do not need to register your own OAuth client or provide a client secret. Enable the connector for a conversation from the **+** menu, then **Connectors**.

Other Claude plans may place these settings in a different location, such as organization connector settings.

### Codex

From the official [Codex MCP documentation](https://developers.openai.com/codex/extend/mcp) and [developer commands reference](https://learn.chatgpt.com/docs/developer-commands):

```bash
codex mcp add restockalerts --url https://mcp.restockalerts.com/mcp
```

Or add the server in `~/.codex/config.toml` (or a project-scoped `.codex/config.toml`):

```toml
[mcp_servers.restockalerts]
url = "https://mcp.restockalerts.com/mcp"
```

In the ChatGPT desktop app or the Codex IDE extension, open MCP server settings, add a server, choose Streamable HTTP, and paste the same URL. When account tools require sign-in, run `codex mcp login restockalerts`, or choose **Authenticate** in the app.

## Available Tools

| Tool | What it does | Access |
|------|----------------|--------|
| `get_supported_regions` | Returns the markets you can query today, plus notes about upcoming coverage. | No login or paid plan required. |
| `get_supported_hermes_products` | Returns a lightweight list of supported Hermès styles, including canonical name, display name, and group. Use this list for style identifiers; do not invent catalog names. | No login or paid plan required. |
| `get_hermes_product_details` | Returns the description, dimensions, size information, common colors, and up to two image galleries from different saved sample SKUs. Each gallery keeps the matching product name, SKU, market, and color. These samples do not represent every variant, and they do not mean the item is in stock. | No login or paid plan required. |
| `list_restock_events` | Lists historical restock observations, optionally filtered by market, style, and date range. Each result includes the product name, SKU, observation time, market, style, and up to three images for that SKU. Default page size is 20, maximum 50, with `next_offset` pagination. Official Hermès product links are not included by default. | No login or paid plan required. |
| `get_hermes_product_link` | After the client has explained that a product page may no longer be valid, and the user has confirmed they still want the link, returns the recorded official Hermès product URL. Parameters: `country`, `sku`, and `user_confirmed: true`. The request is rejected if the confirmation parameter is missing or `false`. The result may be `null` when no link is on file. Do not construct or guess a product URL. | No login or paid plan required. |
| `get_profile` | Returns the identifier of the currently connected RestockAlerts account. It does not return a full profile, email address, or billing details. | OAuth sign-in required. No paid plan required. |
| `list_my_alerts` | Lists the signed-in account's saved alerts, and the markets with an active subscription. A saved alert does not mean notifications will still be sent if the subscription is no longer valid. | OAuth sign-in required. No paid plan required. |
| `set_hermes_alert` | Enables or disables an alert for a specific market and style on the signed-in account. Parameters: `country`, `catalog`, and `enabled`. Confirm the market and style with the user before calling. `enabled=true` requires a valid paid Hermès subscription for that market. After a subscription expires, alerts can still be turned off. This tool does not buy products, create a paid subscription, or charge a card. | OAuth sign-in required. Enabling an alert also requires a valid paid subscription for that market. |

## Authentication & Subscription Requirements

Public query tools do not require a login or a paid plan on the server.

To use account tools (`get_profile`, `list_my_alerts`, and `set_hermes_alert`), connect your RestockAlerts account:

1. Add the remote server URL in a compatible MCP client.
2. When the client needs account access, it starts an OAuth flow.
3. Complete sign-in and authorization in the browser on the RestockAlerts login and consent pages.
4. After you approve access, the client can call the account tools.

The service supports the OAuth authorization code flow, PKCE S256, and Dynamic Client Registration (DCR). Clients that support DCR can register themselves. Ordinary users do not need to create an OAuth client or paste a client secret. Login behavior still depends on the client; not every app or version will present the same experience.

Account tools only access the signed-in user's own alerts. Enabling an alert requires a valid paid Hermès subscription for that market. See [pricing](https://restockalerts.com/#pricing).

## Historical Data Window

`list_restock_events` can return observations only in this half-open interval, relative to the server's current time:

**[server now − 30 days, server now − 6 hours)**

That means:

- Observations from the most recent 6 hours are not returned.
- Observations older than 30 days are not returned by this tool.
- This is not the next 30 days, and it is not an arbitrary 30-day slice of history.

`since` and `until` are optional:

- If you omit both, the query uses the full available window.
- If you supply dates, any portion outside the available window is clipped.
- A range that does not overlap the available window is rejected.
- `since` is inclusive; `until` is exclusive.
- Timestamps must include a time zone.
- The response fields `since`, `until`, and `retrieved_at` report the actual query range and the server query time.
- `latest_recorded_at` follows the same visible window.

The data may be incomplete. An empty result does not mean no restock occurred. Records may include first listings and later repeat observations, so you should not infer inventory quantity from the number of records.

## Regions & Upcoming Coverage

Call `get_supported_regions` for the current support status.

Markets you can query today:

- United States (`us`)
- Japan (`jp`)

Support for many more countries and regions is coming soon. The next rollout includes South Korea, Taiwan and Hong Kong.

Those upcoming markets are not available yet, and no launch dates are announced here.

## Product Images & Links

Restock results include the product name and, when images are on file, up to three photos for that SKU. If no images are available, the tool returns an empty array. It does not substitute photos from a different SKU or color. Images are returned as URLs; whether they render inline depends on the AI client.

Official Hermès product links are omitted from default restock results and style details. When a link may be useful, clients should follow this sequence:

1. Show the product information and any available images first.
2. Warn the user that Hermès may remove pages for sold-out products, so an official product link may be broken and does not prove current stock.
3. Ask whether the user still wants the link.
4. Only after the user confirms, call `get_hermes_product_link` with `user_confirmed: true`.

This confirmation flow depends on the client following the tool instructions. The server checks the confirmation parameter, but it cannot independently prove that the assistant actually asked the user.

## Example Prompts

Try questions like these after connecting:

- Which markets are supported, and which regions are coming next?
- Which Hermès styles can I look up?
- Show me the sizes, colors, and images for Picotin 18.
- Show the queryable United States Picotin 18 restock observations from the past 7 days.
- What restock alerts do I have saved?
- Enable a Picotin 18 alert for the Japan market.

Illustrative tool calls:

```text
get_supported_regions({})
get_supported_hermes_products({})
get_hermes_product_details({"catalog":"PICOTIN_18"})
list_restock_events({"country":"us","catalog":"PICOTIN_18","limit":5})
list_my_alerts({})
```

Style identifiers such as `PICOTIN_18` should be taken from `get_supported_hermes_products`, not guessed.

## Hermès Restock Guides on RestockAlerts

Guides on [RestockAlerts](https://restockalerts.com) with sizes, prices, and restock notes for supported styles:

### English (US)

- [Hermès Bolide: Mini, 25, Messenger and On Wheels](https://restockalerts.com/hermes/bolide/)
- [Hermès Evelyne bag: sizes, prices, colors and restock data](https://restockalerts.com/hermes/evelyne/)
- [Hermès Garden Party: sizes, prices, canvas vs leather](https://restockalerts.com/hermes/garden-party/)
- [Hermès Lindy: sizes, prices, colors and restock data](https://restockalerts.com/hermes/lindy/)
- [Hermès Picotin: 18, 22 and Micro](https://restockalerts.com/hermes/picotin/)

### 日本語 (Japan)

- [エルメスオンライン速報](https://restockalerts.com/ja/)
- [エルメス ボリードの定価・サイズ一覧と再入荷記録](https://restockalerts.com/ja/hermes/bolide/)
- [エルメス エブリンの定価・サイズ一覧と再入荷記録](https://restockalerts.com/ja/hermes/evelyne/)
- [エルメス ガーデンパーティの定価・サイズ一覧と再入荷記録](https://restockalerts.com/ja/hermes/garden-party/)
- [エルメス リンディの定価・サイズ一覧と再入荷記録](https://restockalerts.com/ja/hermes/lindy/)
- [エルメス ピコタン 値段・定価とサイズ一覧](https://restockalerts.com/ja/hermes/picotin/)

## FAQ

**Do I need to install or host anything?**
No. Point a compatible MCP client at the hosted server URL. This repository is documentation only.

**Is this an official Hermès service?**
No. RestockAlerts is an independent product and is not affiliated with or endorsed by Hermès.

**Why are the last few hours of restocks missing?**
Public results exclude observations from the most recent 6 hours. Records older than 30 days are also outside this tool's window.

**Do I need an account to browse styles or history?**
No. Region, product, and historical restock tools are available without signing in. A RestockAlerts account is only required for profile and alert tools.

**Why can't I enable an alert?**
Turning an alert on requires a valid paid Hermès subscription for that market. You can still turn an existing alert off after a subscription expires. See [pricing](https://restockalerts.com/#pricing).

**A product link came back empty, or the tool refused the request.**
`get_hermes_product_link` requires `user_confirmed: true`. If no official link is on file, the tool may return `null`. Do not invent a URL.
