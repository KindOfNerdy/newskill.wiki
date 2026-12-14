Newskill sends notifications via [Apprise](https://github.com/caronc/apprise). The admin sets the Apprise URL under **Admin › Notifications**; every user sets their own Apprise tag under **Profile › Notifications** and can send a test message.

| Event | Goes to |
|-------|---------|
| Feeds paused automatically | The owner; for group feeds the group managers and the mailbox owner |
| First fetch error of a feed (off by default) | Same as above; only the first error until the next successful fetch |
| The newsletter's own feed found (off by default) | Same as above, with a link to the feed page |
| Owner leaves a group / owner deleted | The group managers |
| Many feeds paused at once (default: 3 in one run) | The admin tag |

The admin decides which events are allowed (all by default). Every user picks which allowed events they want; group events are only offered to managers.

Notifications are sent in the recipient's language.
