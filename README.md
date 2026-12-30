# pug.li: URL shortener and link management for AI agents

Connect Claude or another AI agent to [pug.li](https://pug.li). It can make short links, change where they go after you share them, and tell you how many people clicked. You see the same links in the [dashboard](https://app.pug.li) and can change or turn off any of them.

You need a pug.li account. Accounts are open by invite, so [join the waitlist](https://pug.li) if you do not have one. pug.li is free while in beta.

## Install

### Claude Code

```
/plugin marketplace add pnutmath/pugli-mcp
/plugin install pugli@pugli
```

This adds the server and a [skill](skills/pugli/SKILL.md) that tells Claude how to use it. If you only want the server:

```bash
claude mcp add --transport http pugli https://pug.li/mcp
```

Then run `/mcp`, choose pugli and sign in. You do this once.

### Gemini CLI

```bash
gemini extensions install https://github.com/pnutmath/pugli-mcp
```

### Other clients

Add this address as a remote MCP server (Streamable HTTP, OAuth sign-in):

```
https://pug.li/mcp
```

If your client cannot open a browser, make an API key under [Agent](https://app.pug.li/agent) in the dashboard and send it as `Authorization: Bearer <key>`.

## What to ask

- Make a short link for our pricing page and tag it for LinkedIn.
- The pricing page moved. Update the short link.
- How many people clicked the newsletter link this week?
- How did the links in the Spring sale folder do this month?
- Send iPhone visitors to the App Store and everyone else to our website.
- Turn off the link to last month's sale.

## Tools

| Tool | What it does |
|---|---|
| `create_link` | Makes a short link. Options: folder, tags, end date, password, preview, rules by country or device, A/B test. |
| `import_links` | Makes up to 50 links at once. |
| `list_links` | Lists and searches your links. |
| `get_link` | Shows where a link goes, its status and its clicks. Bots are counted apart from people. |
| `get_totals` | Adds up the clicks of a folder or tag, with each link's share. |
| `update_link` | Changes the destination, title or options. Turns a link on or off. |
| `delete_link` | Deletes a link for good. This cannot be undone. |
| `list_workspaces` | Lists the workspaces you share links in. |

## Good to know

- **New links are checked for scams first.** This usually takes a few seconds. Share a link once its status is `active`. The page must be online, or the link stays `pending`.
- **Limits:** 10 new links a minute, 50 a day, and 50 changed destinations a day.
- **Click counts** update every 10 minutes.
- **Short names** such as `pugl.in/summer-sale` can only be chosen by you, in the dashboard. Agents get a random name.
- **To disconnect an agent,** remove it under [Agent](https://app.pug.li/agent). The links it made keep working.

The [docs](https://pug.li/docs) cover every option, the HTTP API, webhooks and sales tracking.

## About this repository

It has the Claude plugin, the Gemini CLI extension and [install steps for agents](llms-install.md). The server is hosted by pug.li and its code is not in this repository. Nothing here runs on your computer.

What we store is in the [privacy policy](https://pug.li/privacy).

## Help

Something not working? Open an issue or email [hey@pug.li](mailto:hey@pug.li). To report a harmful short link, use [this form](https://pug.li/report).

[MIT license](LICENSE) for the files here. The service has its own [terms](https://pug.li/terms).
