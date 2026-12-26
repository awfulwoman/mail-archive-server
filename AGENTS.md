# mail-archive-server

A small multi-account service that syncs one or more IMAP mailboxes to a
local Maildir (via isync/mbsync, orchestrated as a subprocess) and serves
fast search over the result — full-text, sender, date range and attachment
presence, none of which plain IMAP SEARCH can express. Sync and search are
one service on purpose: one deployable unit, one set of failure semantics.

## Key facts
- Python with uv; code in `mail_archive_server/`, tests in `tests/`.
- It owns the Maildir it syncs into and the index; nothing else should
  write to either.
- Each configured account gets its own mbsync channel and sync state; one
  account's failure never blocks the others.
- Search accounts are discovered from the Maildir directory listing; only
  accounts with credentials under `MAIL_ARCHIVE_IMAP_ACCOUNTS__<name>__*`
  are actively synced.
- Configuration is environment variables — `.env.example` lists them all.
- CI builds the Docker image (`docker.yml`), which bundles isync.

## Commands
```bash
uv sync
uv run pytest
uv run mail-archive-server       # with real IMAP credentials and a token in .env
docker build -t mail-archive-server .
```
