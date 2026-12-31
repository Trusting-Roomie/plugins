# Trusting Roomie

This plugin connects your AI app to your personal chat accounts through the Trusting Roomie MCP server at `https://trustingroomie.com/mcp`. Your AI can read and search conversations, catch up on threads, and draft or send replies under the rules you set.

Google Chat and Zalo are available. Slack, Telegram, WhatsApp, Instagram, and Messenger are in beta.

## Before you install

Create an account at [trustingroomie.com](https://trustingroomie.com) and connect at least one chat account.

## Install

### Claude Code

1. Run the install command:

   ```
   /plugin install trusting-roomie --marketplace Trusting-Roomie/plugins
   ```

2. Run `/mcp`, select **roomie**, and sign in through your browser.

### Claude on the web and desktop

1. Open **Settings**, then **Connectors**, then **Add custom connector**.
2. Enter `https://trustingroomie.com/mcp`.
3. Sign in through your browser.

### OpenAI Codex

```bash
codex plugin marketplace add Trusting-Roomie/plugins
codex plugin add trusting-roomie@trusting-roomie
codex mcp login roomie
```

### Google Antigravity

1. Download the [plugin bundle](https://trustingroomie.com/download/trusting-roomie-plugin.zip).
2. Extract it into `~/.gemini/config/plugins/trusting-roomie/`.
3. Enable **Trusting Roomie** in Customizations and sign in.

### Any other MCP client

Add a Streamable HTTP server with the URL `https://trustingroomie.com/mcp`. The server supports OAuth 2.1 with dynamic client registration.

## Try it

- Summarize today's unread messages across my chat accounts.
- Find follow-ups I missed in my recent chats.
- Draft a reply to my latest direct message and wait for my approval.

## Permissions

Your AI can read messages after you sign in. It cannot send, reply, react, edit, or delete until you add a rule that allows the action. An action that needs review waits in the approval queue in Trusting Roomie.

On WhatsApp, Instagram, and Messenger, the AI only drafts. You approve every message.

## Privacy and platform risk

The plugin contains no code and stores no credentials. Your AI app sends each request to `trustingroomie.com`, and the messages it reads go to the AI provider you use. Read the [privacy policy](https://trustingroomie.com/privacy/) and the [terms](https://trustingroomie.com/terms/).

Trusting Roomie is not affiliated with, sponsored by, or endorsed by Google, Zalo, or any other messaging platform. Several connections, including Google Chat and Zalo, use the unofficial web protocol of the platform. A platform can block the connection or limit your account at any time.

## Support

Open an [issue](https://github.com/Trusting-Roomie/plugins/issues) or write to support@trustingroomie.com.
