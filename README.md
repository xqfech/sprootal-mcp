# Sprootal MCP server for LinkedIn

Connect Claude, ChatGPT or Cursor to your [Sprootal](https://sprootal.com) workspace. You can find contacts, read LinkedIn conversations, draft replies for review and check campaign performance.

**Server URL** · `https://sprootal.com/api/mcp`  
**Transport** · Streamable HTTP  
**Sign-in** · OAuth 2.1

Sprootal hosts the server. You can connect with your browser without installing a package or pasting an API key.

## Connect your assistant

For your first connection, grant read access to projects. You can add permissions for other tasks later. If your workspace restricts custom integrations, ask an administrator to enable them.

### Claude

1. Open [Claude's connector settings](https://claude.ai/customize/connectors) and choose **Add custom connector**.
2. Name it **Sprootal**, paste the server URL above and continue. Choose OAuth if prompted.
3. Connect, sign in to Sprootal and review the permissions. Enable Sprootal in a new chat.
4. Try the read-only check below.

### ChatGPT

1. In ChatGPT on the web, open **Plugins** and choose **+ → Add custom MCP server**.
2. Enter **Sprootal** and paste the server URL into **Connection**.
3. Choose OAuth. If asked, select dynamic client registration and leave the client ID empty.
4. Review the permissions and warnings, create and install the plugin, then sign in to Sprootal. In a new chat, select Sprootal with `@`.

### Cursor

Add this entry to `~/.cursor/mcp.json`. If you already use other servers, add only the `sprootal` entry inside your existing `mcpServers` object.

```json
{
  "mcpServers": {
    "sprootal": {
      "url": "https://sprootal.com/api/mcp"
    }
  }
}
```

Open the MCP server list, enable **sprootal** and complete the browser sign-in.

## Check the connection

> Use Sprootal's list_projects tool to show the names of my projects. Do not change anything.

A project list or an empty result confirms the call worked. If access is denied, check your workspace and the permissions you granted.

## Drafts, sending and limits

To review a reply before sending it, grant draft permissions and leave sending disabled. Try this with a conversation you can identify by name.

> Read my latest conversation with Alex Chen and save a short reply as a draft. Leave it for me to review.

- Direct LinkedIn actions require an owner or admin connection with the relevant permissions and a connected sender. Messages, invitations, profile visits and likes can affect real LinkedIn accounts.
- Sprootal queues actions and applies the sender's working hours and daily limits. A queued response confirms scheduling. Check `search_message_queue` before retrying.
- MCP and the REST API share the workspace request limit. If you receive HTTP 429, wait for the indicated retry time.
- A test API key can perform real actions. For a read-only check, use read-only permissions.

## Documentation

- [MCP and public API reference](https://sprootal.com/docs)
- [Connection guide for Claude, ChatGPT and Cursor](https://sprootal.com/resources/guides/connect-ai-assistant)
- [Account safety and daily limits](https://help.sprootal.com/account-safety)
