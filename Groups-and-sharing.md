Groups come from the `groups` claim of your login provider and are synced at every login. Since v14.2 admins can also create groups by hand and assign local accounts to them. If the login provider sends a group with the same name, its members join that group. `OIDC_GROUP_PREFIX` limits them to groups with a prefix. Group features only appear for users who are in a group.

Feeds and mailboxes are either **private** or belong to **exactly one group**. Your groups and roles are under **Profile › Groups**, including the OPML link of each group.

- **Share a feed:** choose a group under **Visibility** when creating or editing it. You can only share feeds from your own mailboxes, and only with groups you are a member of.
- **Group mailbox:** managers create mailboxes for the group. Feeds on them always belong to the group.
- **Stop sharing:** the owner sets the visibility back to private. Managers use **Remove from group** on the edit page.
- "Private" means "not shown to others", not "secret": RSS URLs work without login.

## RSS URLs

- Group feeds live at `/feeds/g/<group-id>/<feed-id>.xml`.
- When a private feed is shared, its private URL redirects (`301`) to the group URL.
- When a shared feed becomes private again, the group URL answers `410 Gone`, so former members stop receiving it. The owner uses the private URL again (shown on the edit page).
- When a feed moves to another group, the old group URL redirects.

## Roles

Managers are set by admins under **Admin › Groups**. Admins have manager rights in every group, but their lists only show groups they are a member of.

| Group feed | User | Manager | Admin |
|------------|------|---------|-------|
| See, use RSS/OPML, fetch now | ✓ | ✓ | ✓ |
| Share own feeds with the group | ✓ | ✓ | ✓ |
| Change title, category, image; pause | – | ✓ | ✓ |
| See and manage group mailboxes, create and delete feeds on them | – | ✓ | ✓ |

| Shared feed from a private mailbox | Owner | Manager | User | Admin |
|------------------------------------|-------|---------|------|-------|
| Title, category, image, pause | ✓ | ✓ | – | ✓ |
| Change mailbox and folder | ✓ | – | – | ✓ |
| Stop sharing | ✓ | ✓ | – | ✓ |
| Delete | ✓ | – | – | ✓ |

## Special cases

- **The owner leaves the group:** at their next login their shared feeds become private and the group URLs answer `410`. The managers get a notification.
- **The owner is deleted:** their shared feeds stay with all articles, but pause with **Mailbox missing**. A manager picks a group mailbox when editing the feed, then it runs again.
- **A user is deleted:** only their private feeds and mailboxes go; group feeds and group mailboxes stay.
- **A group is renamed or deleted in the login provider:** Newskill deletes nothing. The old group shows up as orphaned under **Admin › Groups** and can be assigned to another group.
