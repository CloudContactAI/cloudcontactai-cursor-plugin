# CloudContactAI for Cursor

Connect Cursor to your CloudContactAI account. Ask the agent to find a contact, build a list, draft and send an SMS or email campaign, check how a campaign performed, or look through your inbox, and it carries out the request using your account's data.

This plugin contains only configuration that points Cursor at CloudContactAI's hosted [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server. The server itself is operated by CloudContactAI and is not part of this repository.

| | |
|---|---|
| **Server URL** | `https://mcp.cloudcontactai.com/mcp/v1` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 (recommended) or a CloudContactAI API key |
| **Tools** | 47 (41 read-only, 6 that create or change data) |

> Use the URL exactly as shown. Do not add a trailing slash. `/mcp/v1/` returns a 404.

## What you can do

- "Find the contact with the phone number ending in 4821 and show me their message history."
- "Create a list called *March Open House* and add everyone who matches 'Garcia'."
- "How did last week's SMS campaigns perform? Which one had the most errors?"
- "Summarize my conversation with Maria Lopez and tell me what she asked for."
- "Draft an SMS campaign to my *VIP Customers* list reminding them of Saturday's sale."
- "Is my email domain verified in SES, and are any addresses on the suppression list?"

## Requirements

- A CloudContactAI account with at least one client (sub-account) you can sign in to.
- Cursor with plugin support.

## Install

Install **CloudContactAI** from the Cursor Marketplace, or add it from this repository:

1. Open Cursor Settings and go to **Plugins**.
2. Add this repository (or a local clone of it).
3. Open the CloudContactAI server under **Tools & MCP** and select **Connect**.
4. Sign in with your CloudContactAI login, choose the account and client to use, and approve access.

You can disconnect at any time from the same screen.

### Manual setup (no plugin)

Add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "cloudcontactai": {
      "url": "https://mcp.cloudcontactai.com/mcp/v1"
    }
  }
}
```

### API key (for clients that cannot complete OAuth)

Create a key from your account settings (see [Create an API Key](https://developer.cloudcontactai.com/docs/introduction)) and send it as a bearer token:

```json
{
  "mcpServers": {
    "cloudcontactai": {
      "url": "https://mcp.cloudcontactai.com/mcp/v1",
      "headers": { "Authorization": "Bearer <API_KEY>" }
    }
  }
}
```

Keep your API key private. Anyone with the key can act on your account. Do not commit it to a repository. Revoke a key from your account settings if it is exposed.

Optionally send an `X-Timezone: <IANA zone>` header, for example `America/Los_Angeles`, so tools that work with dates use your timezone.

## Permissions (scopes)

| Scope | What it allows |
|---|---|
| `mcp:read` | Read-only tools: searching contacts, listing campaigns and messages, stats, billing usage, and SES deliverability reports. |
| `mcp:write` | Everything in `mcp:read`, plus tools that create or change data: add or update a contact, create a contact list, add contacts to a list, and create SMS or email campaigns. |

If you grant only `mcp:read`, the agent can look at your data but cannot change it.

## How it behaves

- **Your account only.** The agent can see and act only on the account and client you signed in to.
- **Campaigns are never sent without approval.** `create_sms_campaign` and `create_email_campaign` first return a preview and create nothing. They send only when called again with `confirmed: true`, after you approve the preview. Review the message, recipients, and schedule first.
- **Updates overwrite.** `update_contact` replaces a contact's current values with the ones provided.
- **Adding a contact never edits an existing one.** `add_contact` returns an existing contact with the same first and last name unchanged.
- **Rate limit.** 60 tool calls per minute per connection. Calls over the limit return `429` with a `Retry-After` header.
- **Logging.** CloudContactAI records metadata about each call (which tool ran, when, and whether it succeeded). It does not log arguments, results, or tokens.

## Tools

Tools marked **Writes** need the `mcp:write` scope.

**Contacts and lists:** `search_contacts`, `add_contact` (Writes), `update_contact` (Writes), `list_contact_lists`, `get_contact_list_details`, `get_contact_list_contacts`, `search_contact_lists_by_contact`, `create_contact_list` (Writes), `add_contacts_to_list` (Writes)

**Campaigns:** `list_sms_campaigns`, `list_email_campaigns`, `get_sms_campaign_stats`, `get_email_campaign_stats`, `get_short_link_stats`, `create_sms_campaign` (Writes), `create_email_campaign` (Writes)

**Messages and inbox:** `list_sms_messages`, `list_email_messages`, `get_sms_message_details`, `get_email_message_details`, `search_sms_messages_by_contact`, `search_email_messages_by_contact`, `get_conversation_thread`, `summarize_conversation`, `list_inbox_conversations`, `search_conversations`

**Stats and billing:** `get_sms_stats`, `get_sms_daily_stats`, `get_email_stats`, `get_billing_usage`, `get_current_date`

**Email deliverability (Amazon SES, read-only):** `ses_get_account`, `ses_list_email_identities`, `ses_get_email_identity`, `ses_get_email_address_insights`, `ses_list_suppressed_destinations`, `ses_get_suppressed_destination`, `ses_get_message_insights`, `ses_batch_get_metric_data`, `ses_list_recommendations`, `ses_get_dedicated_ips`, `ses_get_blacklist_reports`, `ses_get_domain_statistics_report`, `ses_list_domain_deliverability_campaigns`, `ses_get_domain_deliverability_campaign`, `ses_list_deliverability_test_reports`, `ses_get_deliverability_test_report`

Full tool descriptions are in the [documentation](https://developer.cloudcontactai.com/docs/connect-claude-mcp).

## Troubleshooting

| Problem | What to try |
|---|---|
| Cursor can't connect, or you get a 404. | Check the URL is exactly `https://mcp.cloudcontactai.com/mcp/v1` with no trailing slash. |
| You get a `401`. | Your sign-in or API key is missing, expired, or revoked. Disconnect and reconnect, or create a new API key. |
| The agent can read data but can't create or change it. | The connection was granted only `mcp:read`. Disconnect, reconnect, and approve write access. |
| You get a `429`. | You went over 60 tool calls in a minute. Wait for the `Retry-After` time and try again. |
| The agent can't find a contact or message. | The server only sees the account and client you signed in to. Check you chose the right one. |

## Privacy and support

- Privacy policy: https://cloudcontactai.com/cloud-contact-ai-privacy-policy/
- Terms: https://cloudcontactai.com/terms-and-conditions/
- Support: support@cloudcontactai.com

When you use this plugin, Cursor and its model providers process the CloudContactAI data needed to answer your request, such as contact details and message history, under their own terms. Only connect an account whose data you are comfortable sharing.

## License

[MIT](LICENSE). The license covers the files in this repository. It does not cover the hosted CloudContactAI service.
