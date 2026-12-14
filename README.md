# Use a Copilot Studio agent in Microsoft Copilot Cowork via MCP

This guide packages an existing Copilot Studio agent’s HTTPS MCP endpoint as a connector-only Microsoft 365 app. The agent stays in Copilot Studio; the ZIP tells Cowork where to connect and which OAuth configuration to use.

## 1. Get the agent’s MCP endpoint

Publish the agent and copy its exposed MCP server URL. Use that exact URL throughout this guide, not the agent’s chat or web channel URL. Check the endpoint’s `WWW-Authenticate` challenge and protected-resource metadata to confirm the issuing tenant and required scope. An unauthenticated MCP `initialize` request returning `401` is expected for a protected endpoint.

## 2. Register an OAuth client in Microsoft Entra

Create a single-tenant app registration in the tenant that owns the endpoint. Add `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect` as a **Web** redirect URI. Configure the delegated permission advertised by the MCP endpoint, typically `https://api.powerplatform.com/copilotstudio-mcp/MCS.InvokeAsMCP`, and have your administrator confirm the permission can be granted and provide consent as required. Create a client secret for the web client and keep it out of source control and the package.

## 3. Register the OAuth configuration in Teams Developer Portal

Open [Teams Developer Portal](https://dev.teams.microsoft.com/tools) and select **Tools > OAuth client registration**. Enter the exact MCP URL as the base URL, then enter the Entra app’s client ID and secret directly in the portal. For a single-tenant deployment, restrict organization usage to your organization. Use **Any Teams app** for the app restriction per the MCP OAuth guidance.

Use the tenant-specific endpoints below, replacing `<TENANT_ID>` with your directory ID:

| Setting | Value |
| --- | --- |
| Authorization URL | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/authorize` |
| Token and refresh URL | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token` |
| Scopes | `https://api.powerplatform.com/copilotstudio-mcp/MCS.InvokeAsMCP openid profile offline_access`, if advertised by your endpoint |
| PKCE | Enabled |

Save and copy the generated **OAuth client registration ID**. This is the token-store reference, **not** the Entra application client ID or secret. Entra does not support Dynamic Client Registration for this flow, so don’t omit the authorization configuration.

## 4. Build the Microsoft 365 app package

Create `manifest.json` and the two referenced PNG icons: `color.png` (192 × 192) and `outline.png` (32 × 32, single-color on transparent). Replace the sample app GUID with a new one and keep it stable across updates. Replace the publisher URLs, MCP URL, and OAuth reference with your own values before packaging.

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/teams/v1.29/MicrosoftTeams.schema.json",
  "manifestVersion": "1.29",
  "version": "1.0.0",
  "id": "c1ff3b48-7d54-461c-b553-cd605b8f5ab3",
  "developer": {
    "name": "Example Publisher",
    "websiteUrl": "https://example.com/",
    "privacyUrl": "https://example.com/privacy",
    "termsOfUseUrl": "https://example.com/terms"
  },
  "name": {
    "short": "Studio MCP Agent",
    "full": "Copilot Studio MCP Agent for Cowork"
  },
  "description": {
    "short": "Connects Cowork to an existing Copilot Studio agent.",
    "full": "Makes an existing Copilot Studio agent available through its remote MCP endpoint in Microsoft Copilot Cowork."
  },
  "icons": { "color": "color.png", "outline": "outline.png" },
  "accentColor": "#742774",
  "agentConnectors": [
    {
      "id": "studio-mcp-agent",
      "displayName": "Copilot Studio MCP Agent",
      "description": "Use the tools exposed by the Copilot Studio agent.",
      "toolSource": {
        "remoteMcpServer": {
          "mcpServerUrl": "https://example.com/mcp",
          "authorization": {
            "type": "OAuthPluginVault",
            "referenceId": "REPLACE_WITH_TEAMS_OAUTH_REGISTRATION_ID"
          }
        }
      }
    }
  ]
}
```

From the folder containing those three files, run:

```powershell
Compress-Archive -Path .\manifest.json, .\color.png, .\outline.png -DestinationPath .\studio-mcp-cowork.zip
```

The three files must sit at the ZIP root, not inside a parent folder. This connector-only package has no `SKILL.md`; Cowork discovers tools from the endpoint.

## 5. Deploy from the Microsoft 365 admin center

In the Microsoft 365 admin center, go to **Agents > Tools > Registry > Upload**. Upload the ZIP, complete the installation flow, and scope availability to your intended test users or groups. If Cowork’s **Upload skill** dialog asks for `SKILL.md`, you’re in the skill uploader. Don’t add a dummy skill; use the admin center route for this package.

## 6. Enable and test in Cowork

Sign in with an authorized work account. Find the plugin in Cowork, enable it under **Sources & Skills**, and complete **Connect** if prompted. Start with a read-only request for something the agent is known to return. Confirm the result comes from the connector. Installing the plugin does not grant access to the agent or its downstream data sources; those still depend on the agent’s settings, user permissions, and configured connections.

If the plugin is missing, check installation and user assignment in the admin center. If sign-in fails, check the exact base URL, callback URI, delegated scope and consent, client secret validity, and that `referenceId` contains the Teams OAuth configuration ID rather than the Entra client ID.

**Microsoft Learn:** [Build Cowork plugins](https://learn.microsoft.com/en-us/copilot/cowork/cowork-plugin-development) · [Configure remote MCP authentication](https://learn.microsoft.com/en-us/plugins/configure-plugin-mcp-servers#configure-authentication) · [Deploy plugins](https://learn.microsoft.com/en-us/plugins/deploy-plugin#organization-upload)
