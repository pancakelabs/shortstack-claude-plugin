# ShortStack for Claude

Build and edit your ShortStack campaigns by telling Claude what you want.

Describe the campaign, or share a design mock, and Claude builds it in ShortStack's campaign builder: the page sections, the form, the entry rules and the look. Claude shows you every change before saving it and checks how the page looks on a computer and on a phone. It never publishes: you publish from the ShortStack builder when you're happy.

It works for giveaways, sweepstakes, contests, refer-a-friend, voting and photo contests, countdowns and landing pages.

## What you need

A ShortStack account with ShortStack's new campaign builder. If your account doesn't have it yet, the ShortStack sign-in page tells you so and nothing is connected.

## What's in this plugin

- **The `build-campaign` skill:** written instructions that teach Claude how to build and edit a ShortStack campaign safely.
- **The ShortStack connector,** at `https://mcp.shortstack.com/mcp`. The connector is how Claude reads and changes your campaigns. The first time you use it, a ShortStack page opens: sign in, choose whether Claude may only read your campaigns or also change them, and click **Allow**.

## Install

- **Claude (web, desktop and mobile):** add ShortStack from Claude's directory, then sign in to ShortStack when asked.
- **Claude Code:** type these two lines, then start a new session:

  ```
  /plugin marketplace add pancakelabs/shortstack-claude-plugin
  /plugin install shortstack@shortstack
  ```

## Try it

Name your campaign, or paste its builder link, and say what you want. For example:

> On my Spring Giveaway campaign, add name and email fields, allow one entry per person, and add a line saying "No purchase necessary."

Claude finds the campaign, tells you what it will change, and saves only after you agree. If you don't like a change, ask Claude to undo it.

## What it can't do

Claude can't publish a campaign, set up instant win prizes, build quizzes, or change settings only ShortStack staff can change. When you ask for one of these, it tells you what to do in the builder.

## Your data

This plugin contains only instructions and the connector's address. It runs no code on your computer. When Claude uses the connector, your requests and campaign content go between Claude and ShortStack's server at `mcp.shortstack.com`, signed in as you, and reach only campaigns in the ShortStack account you connected. Where Claude can run commands on your computer (such as Claude Code), it can upload an image file you give it to your ShortStack media library: it sends the file with `curl` to a one-time upload address the connector gives it. Elsewhere, you upload images yourself through a ShortStack link. See ShortStack's [privacy policy](https://www.shortstack.com/privacy-policy/) and [terms](https://www.shortstack.com/terms-and-conditions/).

You can disconnect ShortStack at any time in Claude's settings, under **Connectors**.

## Help

Contact ShortStack support: https://www.shortstack.com/help/contact/

## Licence

MIT. See [LICENSE](LICENSE).
