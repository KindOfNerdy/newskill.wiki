Since v14.2 Newskill works without an OIDC provider: users log in with a username and password. OIDC and local accounts also run side by side. An OIDC account and a local account with the same email address stay two separate accounts.

## First start without OIDC

1. Leave the `OIDC_*` variables out of the `.env` and start the container.
2. Get the setup token from the log: `docker logs newskill 2>&1 | grep "Setup token"`
3. Open Newskill, enter the token and create the admin account.

Every restart replaces the token until there is an admin. After that the setup page is gone.

## Turn on local accounts next to OIDC

Existing installations keep OIDC only. Switch on **Local accounts** under **Admin › Security**. The login page then offers both.

## Invite users

There is no open registration. Under **Admin › Users › Invite user** enter a name, choose groups and, if needed, admin rights. Newskill shows a link that works once and is valid for 1, 7 or 30 days. Send it yourself; Newskill does not send emails. The person chooses username and password. If the link has expired, create a new one in the user list.

The username cannot be changed later. Passwords need at least 12 characters.

## Forgotten password

An admin sets a one-time password with the key icon in the user list. It is valid for 24 hours, ends all sessions of the user, and has to be replaced at the next login. The API token keeps working; reset it on the user's page if needed.

If no admin can log in any more:

```bash
docker exec newskill flask reset-password <username>
```

## Variables

| Variable | Effect |
|----------|--------|
| `LOCAL_LOGIN` | `1` or `0` switches local accounts on or off and locks the switch in the admin area |
| `OIDC_LOGIN` | The same for OIDC login |
| `HTTPS` | Secure cookies are on unless `BASE_URL` starts with `http://`; `1` or `0` overrides it |
