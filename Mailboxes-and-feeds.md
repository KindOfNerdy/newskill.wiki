## Mailboxes

| Field | Meaning |
|-------|---------|
| Name | Display name of the mailbox |
| IMAP host / port | Port `993` by default, always encrypted (IMAPS) |
| User / password | The password is stored encrypted with `FERNET_KEY`. Changing the host, port or user asks for the password again (since v14.1) |
| Fetch interval | How often the feeds of this mailbox are fetched (default 15 minutes, `FETCH_INTERVAL`) |
| Default mailbox | Preselected when you create a feed (private mailboxes only) |
| Visibility | **Private** or a **group**; only shown if you manage a group |

A private mailbox can be handed over to a group you manage. The mailbox and all its feeds then belong to the group. This cannot be undone.

## Feeds

A feed is exactly one IMAP folder. Fields: title, description, mailbox, folder, category, visibility and an optional image. Without an image of its own, Newskill picks one from the mails.

- **Filters:** all, active, paused, errors; with groups also all groups, private or a single group.
- **Feed card:** mailbox, folder, number of articles, newest article, last fetch, and a line with articles per week over the last 12 weeks. Click the title or the card to open the feed page.
- **Feed page:** the RSS link with a copy button, the latest articles, and the actions your role allows: fetch now, pause or activate, edit, delete.
- **Fetching:** each run checks the last 200 mails of the folder. Only unknown mails are downloaded; known ones are recognised by their message ID, so there are no duplicates. **Fetch now** only queues the feed; the worker picks it up within a minute.
- **Web reader:** every article has its own page with previous/next navigation. It works without login, but only while the feed is active.

## Clean articles

Newskill removes scripts, event handlers and the newsletter's own styles, so articles look the same in the web reader and in your feed reader. Tracking pixels (images up to 3 px, hidden images, typical open-tracking addresses) are removed too. Lazy-loaded images are shown, relative links become absolute when the mail provides a base address.

## The newsletter's own feed

Some newsletters announce their own RSS, Atom or JSON feed in their mails. Newskill finds it and shows a notice on the feed page: subscribe in your reader, copy the address, delete the Newskill feed or hide the notice. A hidden notice comes back only when a new feed address shows up. Only newly fetched mails are checked.

## Categories and OPML

- Feeds can have a category; the OPML file is grouped by it.
- **OPML export** downloads the file. **Copy OPML link** gives a public URL your reader can subscribe to. It contains your private feeds and the feeds of all your groups.
- Every group has its own OPML URL (feed list with a group filter, or **Profile › Groups**).
- Add `?category=<name>` to an OPML URL to get only one category.
- RSS and OPML send an `ETag`. If nothing changed, a reader that asks again gets an empty `304` response.

## Automatic pause and reactivation

- After a failed fetch, the worker waits for the fetch interval of the mailbox before it tries again. A broken mailbox does not get a new login every minute.
- After several failures in a row (default 5, Admin › Feeds & RSS) the feed pauses and shows **Paused (errors)** with the last error. A feed that still runs but had an error shows **Error**.
- Paused feeds lead to a notice on the start page and the feed list with **Reactivate**. It turns all automatically paused feeds back on and fetches them within a minute. Manually paused feeds stay paused.
- The play button on a feed card reactivates a single feed.
- Many pauses at once usually mean a changed IMAP password or a mail server outage.
