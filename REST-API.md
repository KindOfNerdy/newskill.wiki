With the REST API scripts, Home Assistant, n8n or dashboards can read and control feeds.

| What | Where |
|------|-------|
| Base URL | `https://<your-host>/api/v1` |
| Swagger UI ("Try it out") | `https://<your-host>/api/docs`, also via **API docs** in the profile |
| OpenAPI spec | `https://<your-host>/static/openapi.yaml` |

## Authentication

1. Create a token under **Profile › API access**.
2. Send it with every request: `Authorization: Bearer <token>`. There is deliberately no query parameter or `X-API-Key`, so tokens do not end up in logs.

> The token is shown in full only once. Store it right away.

- A token sees the same feeds as its user: their private feeds and the feeds of all their groups. What it may do depends on the role; a user of a group can fetch group feeds but not pause them (`403`). See [Groups and sharing](Groups-and-sharing).
- Groups are synced at login only. Someone removed from a group still sees its feeds via the API until their next login; reset their token under **Admin › Users**.
- **Reset token** invalidates the old token immediately. Tokens are stored as SHA-256 hashes.

## Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/me` | Your account, OPML URL and counts; also works as a token check |
| GET | `/feeds` | List feeds. `?status=all` (default), `active` or `paused`; `?group=private` or `?group=<group-id>` |
| GET | `/feeds/{id}` | One feed (paused ones too) |
| GET | `/feeds/{id}/articles` | Articles, newest first. `limit` (1–100, default 20), `since` (ISO 8601), `body=true` for the HTML |
| POST | `/feeds/{id}/pause` | Pause (idempotent, resets the error count) |
| POST | `/feeds/{id}/resume` | Activate (idempotent, also after an automatic pause); resets errors and queues a fetch. `409` if the mailbox is missing |
| POST | `/feeds/{id}/fetch` | Queue a fetch: `202`, the worker fetches within about a minute. `409` if the feed is paused |
| POST | `/feeds/fetch` | Queue all active feeds (`202`). Returns `{queued, feed_ids}` |
| POST | `/feeds/reactivate` | Reactivate only feeds paused **because of errors** and fetch them. Returns `{reactivated, feed_ids}` |

`{id}` is the feed UUID (field `id` from `GET /feeds`).

## Feed object

| Field | Meaning |
|-------|---------|
| `id` | Feed UUID |
| `title`, `description`, `category` | Feed metadata |
| `group` | `null` for private feeds, otherwise `{id, name}` |
| `rss_url`, `image_url` | RSS URL (the group URL for group feeds) and image |
| `paused`, `paused_reason` | `paused_reason` is `null`, `manual` or `errors`; feeds without a mailbox count as `manual` |
| `last_fetched`, `last_error`, `error_count` | Fetch status; `last_fetched` is the last **successful** fetch |
| `last_attempt` | Last attempt, success or failure; `null` means queued |
| `article_count`, `last_article_at` | Articles |
| `native_feeds` | The newsletter's own feeds, if found |

Timestamps are ISO 8601 in UTC (`...Z`).

## Article object

| Field | Meaning |
|-------|---------|
| `id` | Article hash |
| `subject`, `sender` | Subject and sender of the mail |
| `received_at` | When it was received (UTC) |
| `url` | Web reader link; only works while the feed is active |
| `body_html` | Sanitized HTML, only with `body=true` |

## Examples

```bash
TOKEN=...; NS=https://<your-host>/api/v1
curl -H "Authorization: Bearer $TOKEN" "$NS/me"
curl -H "Authorization: Bearer $TOKEN" "$NS/feeds?status=paused"
curl -X POST -H "Authorization: Bearer $TOKEN" "$NS/feeds/<id>/fetch"
curl -H "Authorization: Bearer $TOKEN" "$NS/feeds/<id>/articles?since=2026-12-01T00:00:00Z&limit=50"
curl -X POST -H "Authorization: Bearer $TOKEN" "$NS/feeds/reactivate"
```

## Errors and limits

- Errors always look like `{"error": "<message>"}`.
- Codes: `400` invalid parameter, `401` token missing or wrong, `403` feed visible but your role is not enough, `404` feed unknown or not visible to you, `409` conflict (see above), `429` rate limit.
- Rate limit per client IP: 60 requests per minute; `POST /feeds/{id}/fetch` at most 10 and `POST /feeds/fetch` at most 5 per minute.

## Ideas

- **Monitoring:** poll `GET /feeds?status=paused` and alert on `paused_reason = errors`.
- **Holiday mode:** pause feeds from an automation and activate them later.
- **Fetch now:** a button or shortcut for `POST /feeds/fetch`.
- **Process new newsletters:** `GET /feeds/{id}/articles?since=<last run>` in n8n or Home Assistant, e.g. to summarise them.
- **After an IMAP outage:** fix it, then `POST /feeds/reactivate`.
