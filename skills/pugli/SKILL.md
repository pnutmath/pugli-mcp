---
name: pugli
description: Create and manage short links with pug.li, link management for AI agents. Use it when someone wants a short link, wants to change, turn off or count clicks on one of their pug.li links, or asks about pug.li.
---

# pug.li

pug.li makes short links such as `https://pugl.in/aB3dE5f`. Accounts are open by invite. Never invent a short link: only share one a tool returned.

## Connect

Use the MCP server at https://pug.li/mcp. The user approves you once in their browser. If you cannot open a browser, ask the user to make an API key at https://app.pug.li/agent and send it as `Authorization: Bearer <key>`. Never print the key.

## Make a link

1. Call `create_link` with the full destination in `url`. Add a short `title` so the user can find it later.
2. Check `status` in the answer:
   - `active`: give the user `shortUrl`.
   - `pending`: it is being checked for scams. Wait a minute, then call `get_link`. If `problem` is set, tell the user what it says: the page may be offline or the address wrong. If `inReview` is true, a person has to look at it.
   - `blocked`: tell the user the destination looks unsafe. Do not try to get around it.

If `existing` is true, the user already had this link and nothing new was made. Give them that one. Set `allowDuplicate` only when they want a separate link to the same page, for example to count clicks from a newsletter and a post apart.

## Options

Set these in `create_link` or `update_link`. `null` takes one away.

- `folder`, `tags`, `expiresAt` (UTC time), `password` (tell the user to share it separately), `preview` (title, text and picture for chat apps).
- `trackSales`: adds the link's id to the destination address as `pugli_id`, so the user's shop can report sales. Setup: https://pug.li/docs#sales.
- `rules`: other addresses by `country` (two letters), `device` (`ios`, `android`, `desktop`) or both. The first match wins.
- `variants`: an A/B test, other addresses with a `percent` of the visitors.
- `domain`: only in `create_link`, and only a domain the user already connected.

Only the user can choose a short name such as `summer-sale`, in the dashboard at https://app.pug.li. You can change such a link or turn it off, but not delete it.

`rules` and `variants` replace the whole list, so read the link first and send the old ones too. For many links at once, call `import_links`.

## Workspaces

Links belong to the user alone, or to a workspace they share. If the user names a team or workspace, call `list_workspaces` and pass its id as `workspace` to `create_link`, `import_links`, `list_links` or `get_totals`. Without `workspace`, you work in the default the user chose, marked `agentDefault` in `list_workspaces`, or else in their personal links. Pass `personal` when they ask for their own links. Everyone in the workspace can see and change those links. A link can't move between workspaces.

## Read clicks

`get_link` returns clicks by people for the last 30 days, per day, country, referring site and device, and visits by bots apart from them. Pass `days` (up to 365) for a longer time. An empty name means unknown. Totals update every 10 minutes. `qrScans` is how many of the clicks came from the link's QR code. If you draw a QR code yourself, put `?qr` after `shortUrl` in it, and only there. `sales` has a row for each currency, with amounts in its smallest unit, such as cents.

For a campaign, call `get_totals` with its `folder`, its `tag` or both. It adds up the clicks of all those links and gives each link's `share` in percent. Names must match exactly, so if `linkCount` is 0, find the right name with `list_links`.

## Change links

- Find a link with `list_links` and a `query`, then use its `id`.
- If an `active` link has a `problem`, its page no longer opens. Tell the user, and offer to change the destination.
- `update_link` changes the destination or title. `enabled: false` turns a link off.
- `delete_link` cannot be undone. Ask the user first, and suggest turning the link off instead.

Limits are 10 new links a minute, 50 a day, and 50 changed destinations a day. If you hit one, tell the user and wait.

## No account yet

Ask the user which email address to use, then send it as JSON, `{"email": "…"}`, to `POST https://pug.li/api/waitlist`. Do not guess an address.

More: https://pug.li/docs. Report harmful links at https://pug.li/report.
