**OIDC accounts:** admins are members of the group in `OIDC_ADMIN_GROUP` (default `admin`; it must match the name in the `groups` claim exactly) or listed in `ADMIN_EMAILS`. The role is set at every login and cannot be changed in the app.

**Local accounts** (since v14.2): an admin grants or removes admin rights on the user's page.

> Put your own address in `ADMIN_EMAILS`. It keeps you in if the admin group is missing or renamed.

## Management

- **Overview:** users, feeds, articles, recently registered users and orphaned groups.
- **Users:** details per user with role, groups, a note, the Apprise tag, pause or activate all their feeds, **Reset API token**, block or delete. You cannot block yourself. For local accounts see [Local accounts](Local-accounts). Someone removed from a group keeps access until their next login; for the API, reset their token as well.
- **Groups:** all groups with members, managers and feeds. On the detail page change roles (user/manager), hide or show the group, see its feeds and mailboxes. Since v14.2 you can also create groups here, e.g. for local accounts; empty ones can be deleted. Orphaned groups (no members) can be assigned to another group.
- **All feeds:** every feed of every user and group, with owner, visibility, RSS URL and delete.

## Settings

| Setting | Default | Effect |
|---------|---------|--------|
| Site title, footer text | Newskill | Branding |
| Logo, favicon | – | Your own files, stored in `/data/branding`; the trash icon removes them |
| Default language | `DEFAULT_LANGUAGE` (English) | Language when neither profile nor browser decide |
| Default theme | – | Theme for users without their own choice |
| Max. articles per RSS feed | 50 | How many articles the RSS XML contains |
| Max. articles per feed (database) | unlimited | Older articles are deleted after each fetch run |
| Auto-pause after N errors | 5 | Threshold for the automatic pause |
| Inactivity timeout | 8 hours | Users are logged out afterwards |
| Login (since v14.2) | OIDC if set up, otherwise local accounts | Which login methods are on. A method can only be switched off if an admin can still log in afterwards; its users are logged out and their API tokens stop working. `LOCAL_LOGIN` and `OIDC_LOGIN` lock the switches |
| Apprise URL, admin tag | – / `admin` | Target for notifications |
| Mass failure threshold | 3 | From how many feeds paused in one run the admin is told |
| Allowed notifications | all | Each event can be switched off; users choose among the allowed ones |
