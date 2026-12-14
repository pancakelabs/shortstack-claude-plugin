# Connecting the ShortStack connector

Read this when you can't find the ShortStack tools (`export_campaign`, `apply_campaign` and the rest), when a tool you expect is missing, or when a save is refused because the connection can only read campaigns.

The connector's address is `https://mcp.shortstack.com/mcp` in every app. The person signs in to ShortStack and clicks **Allow** on the ShortStack page. Never tell them to use a terminal.

Give the person the steps for the app they're using. If you can't tell which app that is, ask.

## Claude

1. Open **Settings → Connectors**.
2. If a **ShortStack** connector is already listed (for example one their organization added), click **Connect** on it. If not, click **Add custom connector**, name it ShortStack and enter `https://mcp.shortstack.com/mcp`.
3. Sign in on the ShortStack page if asked, click **Allow**, and start a new session.

If they connected before and a tool you expect is missing, the same fix applies: **Disconnect**, then **Connect** again, then a new session. Restarting the app doesn't refresh the tool list.

If a save is refused because the connection can only read campaigns: open **Settings → Connectors**, click **Disconnect** on the **ShortStack** connector, then **Connect** again and choose **Read and change campaigns** on the ShortStack page. In a Claude organization, they must never choose **Remove for everyone**: that removes the connector for the whole team.

## ChatGPT

Custom connectors work in ChatGPT Business, Enterprise, Edu and Healthcare workspaces, on the web. A workspace admin or owner adds the connector once (in Enterprise and Edu, an admin can also let chosen members add connectors):

1. In ChatGPT, go to **Plugins**, select the plus button, then **Add custom MCP server**. (In older workspaces: **Workspace settings → Apps → Create**.)
2. Name it ShortStack. Under **Connection**, enter `https://mcp.shortstack.com/mcp`, and choose OAuth for authentication.
3. Confirm the warning, create it, then sign in to ShortStack when asked and click **Allow**.

After that, each person connects it from their own ChatGPT, signs in to ShortStack and clicks **Allow**. ChatGPT may ask them to confirm before a tool that changes something, such as a real save.

To add the skill on its own, go to **Plugins**, open the **Skills** tab, select **Add**, then **Upload from your computer**.

If the ShortStack plugin is installed, it brings the skill and the connector together; each person still signs in to ShortStack once. Publishing the plugin to the workspace needs a workspace admin.

If a save is refused because the connection can only read campaigns, disconnect the ShortStack connector in ChatGPT, connect again, and choose **Read and change campaigns** on the ShortStack page.

## Microsoft 365 Copilot

Copilot connects to ShortStack only through a connector the organization's IT admin sets up:

1. The IT admin asks ShortStack support for a client ID and a client secret, and gives them Copilot's return (redirect) address: `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect`. ShortStack sets the connector up for one ShortStack account.
2. The admin adds the connector with these details:
   - Server address: `https://mcp.shortstack.com/mcp`
   - Authorization URL: `https://app.shortstack.com/oauth/authorize`
   - Token URL: `https://app.shortstack.com/oauth/token`
   - The client ID and client secret from ShortStack support.
3. Each person then connects it in Copilot, signs in to ShortStack and clicks **Allow** while working in that ShortStack account.

The connector only reaches campaigns in that one ShortStack account. A campaign in another account is refused; the person makes that change in the builder, or asks their admin about a connector for that account.

If a save is refused because the connection can only read campaigns, the person disconnects the ShortStack connector in Copilot, connects again and chooses **Read and change campaigns** on the ShortStack page.
