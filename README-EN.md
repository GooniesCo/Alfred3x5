# Alfred 3×5

**Keep work records in one place and work with the same context across connected AI services such as ChatGPT and Claude.**

[![Alfred 3×5 Website](https://img.shields.io/badge/Website-Alfred_3%C3%975-242424?style=flat-square)](https://alfred3x5.com/en/) [![Download Alfred 3×5 for Windows](https://img.shields.io/badge/Download-Windows-d90000?style=flat-square)](https://alfred3x5.com/en/download) [![Alfred 3×5 Web App](https://img.shields.io/badge/Web_app-Open-242424?style=flat-square)](https://alfred3x5.com/app/?lang=en) [![MCP Support](https://img.shields.io/badge/MCP-HTTPS_%2B_OAuth-242424?style=flat-square)](https://alfred3x5.com/en/guide/ai) [![Supported languages: Korean, English, Japanese, Chinese, Vietnamese](https://img.shields.io/badge/Languages-ko%20%C2%B7%20en%20%C2%B7%20ja%20%C2%B7%20zh%20%C2%B7%20vi-626262?style=flat-square)](https://alfred3x5.com/en/guide) [![Supports Windows 10 and Windows 11](https://img.shields.io/badge/Platform-Windows_10%2F11-626262?style=flat-square)](https://alfred3x5.com/en/download)

Alfred 3×5 is an archive for work records including documents, schedules, and events. You can manage records directly in the [web app](https://alfred3x5.com/app/?lang=en) or the [Windows app](https://alfred3x5.com/en/download), and connect authorized archives through MCP so supported AI tools such as ChatGPT and Claude can work with the same context.

[한국어](./README.md)

- **Keep your records when switching AI (Bring Your Own Memory):** Work records live in your own archive instead of being locked inside a single AI chat history, so you can carry the same context when you move to another connected AI service.
- **Organize context with the 3×5 structure:** Arrange documents, schedules, and events across Past, Present, and Future along Period, Relationship, Project, Resource, and Topic so related context stays easy to locate.
- **Selective AI access with a same-PC local option:** Server archives connect to external AI only within the archives, roles, and scopes you approve, while a PC-local archive in the Windows app can connect directly to compatible AI apps on the same PC without signing in.

<picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/alfred-banner-dark.svg"><img src="./docs/images/alfred-banner-light.svg" alt="Alfred 3×5 brand banner — Bring Your Own Memory" width="100%"></picture>

<picture><source media="(max-width: 540px) and (prefers-color-scheme: dark)" srcset="./docs/images/dashboard-en-phone-present-dark.png"><source media="(max-width: 540px) and (prefers-color-scheme: light)" srcset="./docs/images/dashboard-en-phone-present-light.png"><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-en-pc-present-dark.png"><img src="./docs/images/dashboard-en-pc-present-light.png" alt="Alfred 3×5 Present dashboard view" width="100%"></picture>

<table width="100%">
<thead><tr><th scope="col">PC</th><th scope="col">Phone</th></tr></thead>
<tbody>
<tr><td width="77%" align="center"><strong>Past</strong><br><a href="./docs/images/dashboard-en-pc-past-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-en-pc-past-dark.png"><img src="./docs/images/dashboard-en-pc-past-light.png" alt="Alfred 3×5 Past view on PC" width="612"></picture></a></td><td width="23%" align="center"><strong>Past</strong><br><a href="./docs/images/dashboard-en-phone-past-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-en-phone-past-dark.png"><img src="./docs/images/dashboard-en-phone-past-light.png" alt="Alfred 3×5 Past view on Phone" width="177"></picture></a></td></tr>
<tr><td width="77%" align="center"><strong>Present</strong><br><a href="./docs/images/dashboard-en-pc-present-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-en-pc-present-dark.png"><img src="./docs/images/dashboard-en-pc-present-light.png" alt="Alfred 3×5 Present view on PC" width="612"></picture></a></td><td width="23%" align="center"><strong>Present</strong><br><a href="./docs/images/dashboard-en-phone-present-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-en-phone-present-dark.png"><img src="./docs/images/dashboard-en-phone-present-light.png" alt="Alfred 3×5 Present view on Phone" width="177"></picture></a></td></tr>
<tr><td width="77%" align="center"><strong>Future</strong><br><a href="./docs/images/dashboard-en-pc-future-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-en-pc-future-dark.png"><img src="./docs/images/dashboard-en-pc-future-light.png" alt="Alfred 3×5 Future view on PC" width="612"></picture></a></td><td width="23%" align="center"><strong>Future</strong><br><a href="./docs/images/dashboard-en-phone-future-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-en-phone-future-dark.png"><img src="./docs/images/dashboard-en-phone-future-light.png" alt="Alfred 3×5 Future view on Phone" width="177"></picture></a></td></tr>
</tbody>
</table>

<sub>Screenshots show fictional sample records created for illustration.</sub>

**Contents:** [Getting started](#getting-started) · [Example prompts](#example-prompts) · [MCP tools](#mcp-tools) · [The 3×5 grid](#the-35-grid) · [Teams and organizations](#teams-and-organizations) · [Security and permissions](#security-and-permissions) · [FAQ](#faq) · [Guides](#guides) · [Pricing](#pricing) · [License and copyright](#license-and-copyright)

## Getting started

Choose one of the five routes below depending on where you work and how you want to connect AI.

| Where | How | Install |
| --- | --- | --- |
| [Web app](https://alfred3x5.com/app/?lang=en) | Browser-local or server archive | Not required |
| [Windows app](https://alfred3x5.com/en/download) | PC-local or server archive | Windows app |
| ChatGPT | Hosted MCP (OAuth) connector | Not required |
| Claude.ai | Hosted MCP (OAuth) connector | Not required |
| Claude Desktop and other local MCP AI apps | Same-PC local MCP (stdio or localhost HTTP) | Windows app |

### Method 1. Use the web app

1. Open the [Alfred 3×5 web app](https://alfred3x5.com/app/?lang=en) in your browser.
2. Start with a browser-local archive without signing in, or sign in and select an authorized server archive.
3. Write your first text record and confirm that it opens as expected.

### Method 2. Use the Windows app

1. Download the Windows 10/11 64-bit installer from the [download page](https://alfred3x5.com/en/download) and install it.
2. Open the Windows app and choose a PC-local archive, or sign in to open an authorized server archive.
3. Create your first text record and verify that it saves and reopens cleanly.

**Before Methods 3 and 4:** Sign in to the Alfred web app and open the server archive you want to connect. Review the necessary read or edit permissions under **App menu › Settings › AI access for current archive**. Under **App menu › Account › External AI connections**, select **Connect** to copy the server address `https://alfred3x5.com/mcp`.

### Method 3. Connect from ChatGPT

1. In ChatGPT, choose **Plugins › + › Add custom MCP server**. If your account uses **Apps**, follow its custom-app procedure.
2. Enter `Alfred` as the name and paste the server address. Choose OAuth and review the account, archives, and permissions on Alfred’s approval screen.
3. Finish tool verification and installation. Open a new chat, select `Alfred`, and ask it to read one small record from an authorized archive to confirm the connection.

Availability and permitted read or write actions depend on your ChatGPT plan and organization policy.

### Method 4. Connect from Claude.ai

1. In Claude.ai, choose **Customize › Connectors › + Add › Add custom connector**.
2. Enter `Alfred` as the name and paste the server address. Use OAuth and review the account, archives, and permissions on Alfred’s approval screen. If **Connect** appears after adding the connector, select it to finish approval.
3. Turn on the `Alfred` connector in the chat you want to use. Ask it to read one small record from an authorized archive to confirm the connection.

Custom connectors are supported on eligible Claude accounts (such as Pro, Max, Team, or Enterprise), and organization owners or administrators may need to add the connector first.

### Method 5. Connect from Claude Desktop and other local MCP AI apps

1. Install and open the Windows app, then open a PC-local archive (no Alfred sign-in is required).
2. Open **App menu › Settings › AI access for current archive** and choose **Read only** or **Allow reading and editing**.
3. **stdio:** With Node installed, use **Copy stdio configuration** and paste the displayed settings and paths into Claude Desktop or another compatible AI app on the same PC.
4. **localhost HTTP:** For a compatible client, select **Start HTTP**, then **Copy HTTP configuration · Includes token**. Register the settings in a trusted AI app on the same PC and select **Stop HTTP** when finished.
5. Run a small permitted read from the AI app to confirm that the local archive responds.

PC-local MCP is separate from the hosted HTTPS OAuth connector (`https://alfred3x5.com/mcp`). A web browser cannot run PC-local MCP, and pasting `127.0.0.1` into a Claude.ai web connector does not connect to your PC.

## Example prompts

Use connected AI to synthesize existing records or review candidates before any write occurs. The sentences below can be copied directly into a chat.

- "Summarize the key decisions and open issues from our partnership project records from last quarter, citing each source document title."
- "List the previous versions of the exhibition operations plan and compare only what changed between the prior revision and the current version."
- "Based on the dates mentioned in last week's meeting minutes, propose follow-up schedule candidates, check for duplicates against existing schedules, and do not register anything until I approve."
- "Draft an updated project summary from our recent client meeting notes and show me the exact target and content for confirmation before saving it as a record."

## MCP tools

The table below describes the hosted MCP toolset. Which tools are available depends on your active connection, account role, and approved scopes; external public data tools are available only for enabled sources on eligible accounts.

| Group · Purpose · Tool IDs |
| --- |
| **Archives** — List, inspect, create, and rename archives<br>`list_workspaces`, `get_workspace`, `create_workspace`, `rename_workspace` |
| **Records** — Read and save documents, events, and schedules; inspect or restore versions; delete a single record<br>`get_entry`, `get_entry_text`, `get_entry_outline`, `get_entry_section`, `save_entry`, `get_event`, `save_event`, `get_schedule`, `upsert_schedule`, `list_versions`, `restore_record`, `delete_record` |
| **Browse** — Search items, read indexes, list targets, and inspect related records<br>`query_items`, `query_index`, `list_targets`, `list_related` |
| **Exchange** — Export Markdown or bundles, preview Markdown imports, and run imports<br>`export_markdown`, `preview_markdown_import`, `import_markdown`, `export_bundle`, `import_bundle` |
| **Skills and writing** — Read available skills and writing prompts<br>`list_skills`, `get_skill`, `get_writing_prompt` |
| **Organizations** — Create and inspect organizations, manage invitations and roles, and move archives into an organization<br>`list_organizations`, `get_organization`, `create_organization`, `invite_organization_member`, `accept_organization_invitation`, `update_organization_member_role`, `remove_organization_member`, `move_workspace_to_organization` |
| **Goals** — Save goal records<br>`save_goal` |
| **Friends** — List accepted friends and send an explicitly requested authorized record to an accepted friend<br>`list_friends`, `send_to_friend` |
| **Agent storage** — Manage access-controlled private or member-shared agent notes<br>`list_agent_storage`, `get_agent_storage`, `put_agent_storage`, `delete_agent_storage` |
| **External public data** — List and query enabled public data sources on eligible accounts<br>`list_sources`, `call_source` |
| **Secure references** — Read permitted reference tokens and masked metadata for personal archive secure items without exposing plaintext<br>`list_secure_items` |

## The 3×5 grid

Alfred 3×5 organizes records across three time rows (**Past**, **Present**, and **Future**) and five classification columns (**Period**, **Relationship**, **Project**, **Resource**, and **Topic**). The diagram below explains this classification model conceptually rather than implying that a literal 3×5 grid is always shown on every screen.

For example, notes from a completed exhibition meeting sit in **Past**, linked to the relevant **Project** and **Relationship**. A scheduled follow-up sits in **Future**, connected to the same project and timeline.

<picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/grid-en-dark.svg"><img src="./docs/images/grid-en-light.svg" alt="Alfred 3×5 classification diagram showing Past, Present, and Future rows across Period, Relationship, Project, Resource, and Topic columns" width="100%"></picture>

## Teams and organizations

On the server, personal archives and team or organization archives are kept separate. Team and organization archives use three member roles:

- **Owners:** Manage archive settings and team roles. Only owners can manage member roles.
- **Editors:** Can read and edit records in the archive.
- **Viewers:** Can read records without editing them.

Members can be invited by email, `name#0000`, or invite codes. Connected AI tools do not hold these organization roles independently; they act only within the authorizing member's role and the granted connection scope.

## Security and permissions

- **Authorized server access only:** Hosted MCP connections access only the archives you approve, within your current account role and the permissions you granted.
- **Explicit confirmation before direct writes:** Writing or updating a record directly requires reviewing and explicitly confirming the exact target and content with the user.
- **Single-record deletion only:** Deletion through AI applies to one explicitly identified record at a time after confirming the exact target and effect, never bulk deletes.
- **Masked secure document metadata:** Secure item MCP access (`list_secure_items`) exposes only permitted reference tokens and masked metadata in personal archives, never plaintext values.
- **Same-PC local MCP boundary:** PC-local MCP runs on the same PC without an Alfred sign-in and cannot run from a browser. Keep localhost HTTP tokens strictly inside a trusted client on the same PC and never share or expose them.
- **External AI data handling:** Retrieved record content and tool responses may be sent to the connected external AI service, so Alfred cannot make promises about that external service's retention policies or complete privacy.

## FAQ

<details>
<summary>Do existing browser-local records automatically move to a server or PC-local archive?</summary>

No. Browser-local, PC-local, and server archives are separate and do not automatically move or sync records between each other.

</details>

<details>
<summary>Can I connect a Windows PC-local archive directly to Claude.ai in the browser?</summary>

No. PC-local MCP runs on the same PC for compatible local clients and cannot run from a browser. Entering `127.0.0.1` into a Claude.ai web connector will not reach your PC; use a server archive with the hosted OAuth connector for Claude.ai instead.

</details>

<details>
<summary>Why can AI read my records but not edit or save changes?</summary>

Check your role in the archive (for example, viewer versus editor or owner), confirm that edit scope is enabled in **App menu › Settings › AI access for current archive** and on the OAuth approval screen, and verify whether your AI service plan or organization policy restricts write actions.

</details>

<details>
<summary>Where can I check plans and pricing?</summary>

Because plans and pricing may change, check the official [pricing page](https://alfred3x5.com/en/pricing) for current details.

</details>

## Guides

- [User guide](https://alfred3x5.com/en/guide)
- [Getting started](https://alfred3x5.com/en/guide/getting-started)
- [AI connection guide](https://alfred3x5.com/en/guide/ai)
- [Record types](https://alfred3x5.com/en/guide/records)
- [Organization and links](https://alfred3x5.com/en/guide/groups)
- [Troubleshooting](https://alfred3x5.com/en/guide/troubleshooting)

## Pricing

View current plans and terms on the [Alfred 3×5 pricing page](https://alfred3x5.com/en/pricing). For sales inquiries, contact `sales@goonies.kr`.

## License and copyright

This repository contains only public documentation, introduction materials, and images for Alfred 3×5. Product source code is not included.

Alfred 3×5 is developed and operated by [Goonies Corp.](https://goonies.kr).

© GOONIES (Goonies Corp.). All rights reserved.

<p align="center"><a href="https://github.com/GooniesCo"><img src="./docs/images/goonies-logo.png" alt="Goonies Corp. GitHub organization logo" width="128"></a></p>
