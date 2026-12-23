# ClearMetric MCP

Connect your AI to ClearMetric to build and run business apps, query shared
records, measure business results and propose changes under your existing access
and review rules. ClearMetric hosts the service. This repository contains its
public documentation, connection metadata and plugin package.

[ClearMetric](https://www.clearmetric.ai) · [Download the plugin package](clearmetric-plugin.zip)
· [Public catalog](catalog.json) · [Release verification](release.json)

## Connect

You need an active ClearMetric account and access to a business. Request access
on the website if you do not have one. Your AI client's subscription and workspace
permissions are separate requirements.

If your account requires an authenticator, sign-in opens the shared verification
screen and returns you to the connection afterward.

The remote server uses Streamable HTTP with OAuth sign-in.

```text
https://api.clearmetric.ai/mcp
```

Sign in, choose the business and select Allow. The connection stays bound to that
business. Switching businesses in the console does not move the AI connection.
To switch the AI connection, reconnect through OAuth, choose the other business
and select Change business. Owners can manage connected AI clients in
ClearMetric's access controls.

### Claude

1. In Claude web or Desktop, open Customize → Connectors → Add → Add custom connector. Name it ClearMetric and paste this server address.
2. Choose OAuth sign-in and Register automatically. Connect, sign in to ClearMetric, choose your business and select Allow.
3. Start a conversation and enable ClearMetric from the + menu under Connectors. Paste the starter prompt.

A Team or Enterprise workspace may need its owner to add the connector first.

[Official instructions](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).
Documentation checked 2026-11-21. Client connection tested not recorded.

### ChatGPT

1. Open Plugins → + → Add custom MCP server. Name it ClearMetric, paste this server address and choose OAuth authentication.
2. Review ChatGPT’s connection notice and choose Create as a plugin. Sign in to ClearMetric, choose your business and select Allow. Review the discovered tools.
3. Install the plugin, start a conversation and type @ to select ClearMetric. Paste the starter prompt and confirm actions when prompted.

Custom MCP access depends on your plan and workspace permissions. If your account shows the earlier Apps interface, use Settings → Apps → Create, choose OAuth, Scan Tools and Create.

[Official instructions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).
Documentation checked 2026-11-21. Client connection tested not recorded.

### Cursor

1. Add the configuration below to .cursor/mcp.json in your project. Keep any other servers already configured.
2. Open Cursor’s MCP settings and connect ClearMetric. Complete the browser sign-in, choose your business and select Allow.
3. Open Agent with ClearMetric enabled and paste the starter prompt.

Cursor configuration

```
{
  "mcpServers": {
    "clearmetric": {
      "url": "https://api.clearmetric.ai/mcp"
    }
  }
}
```

[Official instructions](https://cursor.com/docs/mcp).
Documentation checked 2026-11-21. Client connection tested not recorded.

### Claude Code

1. Run the command below in your project to add ClearMetric as an HTTP MCP server.
2. In Claude Code, run /mcp, choose ClearMetric and authenticate. Sign in in the browser, choose your business and select Allow.
3. Return to Claude Code and paste the starter prompt.

Claude Code command

```
claude mcp add --transport http clearmetric https://api.clearmetric.ai/mcp
```

[Official instructions](https://code.claude.com/docs/en/mcp).
Documentation checked not recorded. Client connection tested not recorded.

### Codex

1. Add the configuration below to your Codex configuration at ~/.codex/config.toml. Keep any other servers already configured.
2. Run codex mcp login clearmetric, or authenticate ClearMetric in MCP settings. Sign in in the browser, choose your business and select Allow.
3. Open a new Codex conversation with ClearMetric enabled and paste the starter prompt.

Codex configuration

```
[mcp_servers.clearmetric]
url = "https://api.clearmetric.ai/mcp"
```

[Official instructions](https://developers.openai.com/codex/mcp).
Documentation checked not recorded. Client connection tested not recorded.

### Other MCP client

1. Add a remote MCP server named ClearMetric using the server address above. Choose HTTP or Streamable HTTP transport.
2. Use OAuth with automatic client registration. Sign in to ClearMetric, choose your business and select Allow.
3. Enable ClearMetric’s tools in your conversation and paste the starter prompt.

Your client must support remote HTTP MCP servers and OAuth sign-in.

[Official instructions](https://modelcontextprotocol.io/docs/develop/connect-remote-servers).
Documentation checked not recorded. Client connection tested not recorded.

## Start a conversation

Ask your AI to use ClearMetric to confirm the connected business, describe what
you can access and explain the next permitted step. For example, ask it to help
plan an app for your team's process, find records you can read or explain a
business metric. It should call `describe_model` before naming business fields,
metrics or actions. Use names returned for your business rather than assuming
sample entities exist.

```text
Use ClearMetric's describe_model to confirm my connected business and role.
Read development_guide and show which apps I can develop and the
next permitted step. Keep this read-only.
```

For app work, ask the connected client to read `get_app_development_catalog`.
To bring in an existing app, open the project in Claude Code, Codex or another
client with file access. Ask the client to package the source and assets and
call `start_app_import`. Copy the prompt in **Apps → New app → Bring in an app**.
ClearMetric returns a job link while the worker prepares the draft. A separate
backend needs supported adaptation. Independent QA runs both versions before
the reviewed build can be published.

A client that can run local commands can use the helper included in the
[portable plugin package](clearmetric-plugin.zip). It uses the same MCP server
and browser OAuth. The archive travels directly from the local process.

```sh
uv run --script /path/to/clearmetric/import_workspace.py ./my-app --name my_app --business my_business
```

Use the exact business slug from `describe_model.tenant`. The helper returns
the progress link and prints the request key. If the response is interrupted,
read `get_app_conversion_status` using that key before trying again.
New apps appear in **Apps → Drafts**. Existing apps use **Manage → Versions** to
preview and publish exact builds inside the same business.
Ask for the **Preview draft** or **Open published app** link in chat. The
connector reads the link from ClearMetric. It opens the connected business and
checks your access.

## Tools

The service defines 128 tools. Discovery and execution follow your
permissions. The [public catalog](catalog.json) includes their complete runtime
descriptions. These tools work with the business definitions you are permitted
to see.

| Tool | Purpose | Access |
| --- | --- | --- |
| `describe_model` | Read business catalog | Business permissions |
| `search` | Search records | Business permissions |
| `query` | Query an entity | Business permissions |
| `get_record` | Get one record | Business permissions |
| `measure` | Measure a metric | Business permissions |
| `list_apps` | List apps | Business permissions |
| `propose_create_record` | Propose creating a record | Business permissions |
| `propose_update_record` | Propose updating a record | Business permissions |
| `propose_delete_record` | Propose deleting a record | Business permissions |
| `propose_model_composition` | Propose a business model composition | Business permissions |
| `propose_model_fields` | Propose adding model fields | Business permissions |
| `propose_model_metrics` | Propose adding model metrics | Business permissions |
| `get_app_requirements` | Read an app requirements brief | Business permissions |
| `save_app_requirements` | Save an app requirements brief | Business permissions |
| `prepare_app_backend` | Prepare an app backend proposal | Business permissions |
| `plan_backend_release` | Plan a backend release | Business permissions |
| `read_backend_release_plan` | Read a backend release plan | Business permissions |
| `propose_backend_release` | Propose adopting a backend release | Business permissions |
| `propose_app` | Propose an app layout | Business permissions |
| `propose_app_from_template` | Propose an app from a template | Business permissions |
| `compare_app_template` | Compare an app with its template | Business permissions |
| `list_proposals` | List proposals | Business permissions |
| `get_proposal` | Get a proposal | Business permissions |
| `propose_access` | Propose a member access change | owner |
| `propose_role_grants` | Propose changes to business role grants | owner |
| `invite` | Invite a person | owner |
| `view_as` | Preview a person's permissions | owner |
| `access_summary` | Access summary | owner |
| `get_source_setup` | Read data connection setup | owner |
| `connect_source` | Propose connecting a data source | owner |
| `sync_status` | Sync status | manager, owner |
| `submit_feedback` | Send feedback to ClearMetric | Business permissions |
| `start_app_import` | Bring an existing app into ClearMetric | Business permissions |
| `get_analytics_catalog` | Read available analytics | Business permissions |
| `get_analytics_report` | Read an analytics report | Business permissions |
| `list_analytics_events` | List analytics events | Business permissions |
| `preview_analytics_export` | Preview an analytics export | Business permissions |
| `get_notification_catalog` | Read notification options | Business permissions |
| `get_notification_settings` | Read notification settings | Business permissions |
| `list_notification_inbox` | Read the notification inbox | Business permissions |
| `list_notification_history` | Read notification history | Business permissions |
| `list_notification_schedules` | Read notification schedules | Business permissions |
| `save_notification_setting` | Save a notification setting | Business permissions |
| `mark_notification_read` | Mark a notification read | Business permissions |
| `save_notification_schedule` | Save an app notification schedule | Business permissions |
| `remove_notification_schedule` | Remove an app notification schedule | Business permissions |
| `get_app_development_catalog` | Get app development catalog | Business permissions |
| `list_app_source_projects` | List app source projects | Business permissions |
| `get_app_source` | Get app source | Business permissions |
| `save_app_source` | Save app source | Business permissions |
| `build_app_source` | Build app source | Business permissions |
| `list_app_builds` | List app builds | Business permissions |
| `list_app_diagnostics` | List app diagnostics | Business permissions |
| `propose_app_publication` | Propose app publication | Business permissions |
| `inspect_app_import` | Inspect app import | Business permissions |
| `save_app_import` | Save app import | Business permissions |
| `convert_app_source` | Convert app source | Business permissions |
| `get_app_conversion_status` | Get app conversion status | Business permissions |
| `resume_app_conversion` | Resume app conversion | Business permissions |
| `get_app_update_status` | Get app update status | Business permissions |
| `create_app_test_business` | Create app test business | Business permissions |
| `check_app_source_update` | Check app source update | Business permissions |
| `link_app_upstream_source` | Link app upstream source | Business permissions |
| `prepare_app_source_update` | Prepare app source update | Business permissions |
| `check_app_acceptance` | Check app acceptance | Business permissions |
| `close_company_request` | Close a company request | Business permissions |
| `assign_project_task` | Assign a project task | Business permissions |
| `create_request_company` | Add a company | Business permissions |
| `submit_company_request` | Submit a request | Business permissions |
| `edit_company_request` | Edit the request | Business permissions |
| `reopen_company_request` | Reopen the request | Business permissions |
| `create_project` | Create project from task plan | Business permissions |
| `create_blank_project` | Create blank project | Business permissions |
| `edit_project` | Edit project | Business permissions |
| `create_project_task` | Add task | Business permissions |
| `edit_project_task` | Edit task | Business permissions |
| `start_project_task` | Start work | Business permissions |
| `submit_project_work` | Submit for review | Business permissions |
| `return_project_work` | Return with feedback | Business permissions |
| `approve_project_work` | Approve work | Business permissions |
| `create_crm_company` | Add a company | Business permissions |
| `create_crm_contact` | Add contact | Business permissions |
| `edit_crm_contact` | Edit contact | Business permissions |
| `create_crm_deal` | Create detailed deal | Business permissions |
| `edit_crm_deal` | Update deal details | Business permissions |
| `assign_crm_deal` | Change owner | Business permissions |
| `qualify_crm_deal` | Qualify deal | Business permissions |
| `move_crm_deal_to_proposal` | Move to proposal | Business permissions |
| `mark_crm_deal_won` | Mark won | Business permissions |
| `mark_crm_deal_lost` | Mark lost | Business permissions |
| `schedule_crm_follow_up` | Schedule follow-up | Business permissions |
| `edit_crm_follow_up` | Edit follow-up | Business permissions |
| `complete_crm_follow_up` | Complete follow-up | Business permissions |
| `create_content_launch` | Create launch | Business permissions |
| `create_content_draft` | Create draft | Business permissions |
| `edit_content_draft` | Edit content draft | Business permissions |
| `submit_content_for_review` | Submit content for review | Business permissions |
| `return_content_for_changes` | Return for changes | Business permissions |
| `approve_content` | Approve content | Business permissions |
| `schedule_content` | Schedule content | Business permissions |
| `reschedule_content` | Reschedule | Business permissions |
| `unschedule_content` | Remove from schedule | Business permissions |
| `record_content_publication` | Record publication | Business permissions |
| `create_outreach_initiative` | New initiative | Business permissions |
| `record_outreach_research` | Record evidence | Business permissions |
| `create_outreach_sequence` | New sequence | Business permissions |
| `save_outreach_sequence` | Save sequence steps | Business permissions |
| `apply_outreach_plan` | Apply outreach plan | Business permissions |
| `pause_outreach` | Pause outreach | Business permissions |
| `resume_outreach` | Resume outreach | Business permissions |
| `prepare_outreach_draft` | Prepare draft | Business permissions |
| `edit_outreach_draft` | Edit draft | Business permissions |
| `approve_outreach_draft` | Approve draft | Business permissions |
| `log_outreach_send` | Log outreach already sent | Business permissions |
| `log_outreach_outcome` | Log outcome | Business permissions |
| `opt_out_outreach` | Opt out | Business permissions |
| `create_wiki_collection` | Add collection | Business permissions |
| `create_wiki_article` | New article | Business permissions |
| `start_wiki_revision` | Start revision | Business permissions |
| `edit_wiki_revision` | Edit article draft | Business permissions |
| `submit_wiki_revision` | Submit article for review | Business permissions |
| `return_wiki_revision` | Return to draft | Business permissions |
| `publish_wiki_revision` | Publish revision | Business permissions |
| `claim_support_ticket` | Assign to me | Business permissions |
| `assign_support_ticket` | Assign ticket | Business permissions |
| `add_support_note` | Add private note | Business permissions |
| `resolve_support_ticket` | Resolve | Business permissions |
| `reopen_support_ticket` | Reopen | Business permissions |

## Connectors

These implemented source types come from the shared connector registry. Actual
availability depends on ClearMetric configuration, provider registration, your
plan and your permissions. Owners can use `get_source_setup` to inspect
current setup availability in their business.

| Connector | Purpose | Authentication |
| --- | --- | --- |
| GitHub (`github_oauth`) | Read application source from the GitHub repositories you select | `oauth` |
| GitHub repository (`github`) | Read application source from one authorized GitHub repository | `secret` |
| Apollo (`apollo`) | Look up a company by its domain | `secret` |
| Microsoft 365 mailbox (`microsoft_mail`) | Send business email from an authorized Outlook mailbox | `oauth` |
| Mastodon (`mastodon`) | Connect a Mastodon account for social drafts and scheduled posts | `oauth` |
| CSV file (`csv`) | A CSV file uploaded by a person | `none` |
| Google Sheets (shared with ClearMetric) (`google_sheets`) | A Google Sheets file shared with ClearMetric's account Use `google` for new connections when this path is unavailable. | `service_account` |
| Google Sheets (`google`) | The sheets you pick from your Google account | `oauth` |
| A database of ours (`sql_database`) | Your own Postgres or MySQL database, read only | `secret` |
| An API (`rest_api`) | Any other tool with an API | `secret` |
| QuickBooks Online (`quickbooks`) | Invoices, bills, payments, customers and hours | `oauth` |
| HubSpot (`hubspot`) | Companies, contacts, deals and tickets | `secret` |
| Stripe (`stripe`) | Customers, invoices, payments and payouts | `secret` |
| Salesforce (`salesforce`) | Accounts, contacts, leads and opportunities | `oauth` |
| Shopify (`shopify`) | Orders, customers and products | `client_credentials` |
| Microsoft 365 (`microsoft`) | Named Excel tables from OneDrive or lists from SharePoint | `oauth` |
| Google Drive (`google_drive`) | Google Drive: the files in a folder shared with ClearMetric's account Requires ClearMetric platform configuration. | `service_account` |

Source connections import or read external records and application source as
described above. They do not imply arbitrary write access to an external service.
Credentials are entered through ClearMetric's connection flow. OAuth provider
consent and ClearMetric business-change approval are separate steps.

## Access and approvals

Your signed-in identity and selected business determine access. Record, field,
app and action permissions apply to AI operations through the same engine used
by the console. A tool's availability does not grant access to every record.

<details>
<summary>Runtime instructions supplied to AI clients</summary>

Use the ClearMetric connector. Use describe_model to read the signed-in business, role and permitted record types, fields, metrics and apps. Select the named tool for the operation the person requests. For an app that requires a plan, read and save its requirements, then use prepare_app_backend before proposing the layout. Every write uses the shared pipeline. The returned status and needs say whether it applied or requires review or confirmation. Do not request another approval or code for an applied change. Pending changes are not done; approval controls stay in the console and there is no approve tool. Identity, business and environment come from the authenticated context, never extra tool arguments. Use query for current ClearMetric records within the person's access. For external PostgreSQL or MySQL, a production business owner can connect a read-only database account in Sources and select tables to sync. MCP reads the latest successful sync of those tables. Direct SQL and writeback to the source database are outside the connector's scope. Check source freshness in describe_model. Use get_app_development_catalog for the connected business's permitted app bindings and current build, preview and publishing steps.

</details>

The AI client may also ask you to authorize a tool call. That client confirmation
does not replace ClearMetric's business review. Disconnecting or revoking a
client removes its ClearMetric connection authority. Each AI provider processes
data under its own terms, which you should review before connecting it.

## Troubleshooting

If custom MCP is missing, check the client's current plan and workspace policy
using its official guide. If sign-in fails, confirm you have business access and
reconnect through OAuth. If a tool is denied, ask your business owner to review
your permissions. If a change is pending, open its returned ClearMetric review
link. A request for review does not mean the change has applied.

Reconnect when account verification expires and follow the authenticator prompt.
If the app import tool is missing, refresh the tool list or reconnect directly
to the ClearMetric MCP endpoint.
If the client keeps an old login configuration, remove and re-add the connection
to refresh OAuth discovery. Email sign-in codes do not replace an authenticator.

## Version and maintenance

The server reports version 4.0.0. [Registry metadata](server.json)
provides a remote service definition and does not establish a published Registry
listing. Each directory has its own submission and acceptance process.

These files are generated from ClearMetric's shared runtime definitions and
client setup catalog. [Release verification](release.json) records the deployed
engine revision and published file hashes. Client documentation review dates
are separate from successful authenticated connection tests. A metadata check
alone does not establish a working client connection.

For support or access requests, contact ClearMetric through the website. Report
issues without credentials, tokens or private business records.
