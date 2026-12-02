# GitHub log and rate limits

The factory sends its GitHub writes through one queue.
It keeps a local log of each write, so that a write that a rate limit stopped can go out later.
The issue on GitHub stays the truth.
Go back to [Home](Home).

## One write at a time

All GitHub writes of one process go through one queue.
They go out one at a time, at least 1 s apart.

## Rate limits

- On a secondary rate limit or an abuse detection, the factory tries the write 2 more times.
  It waits 60 s, then 120 s. When GitHub sends `Retry-After` or `x-ratelimit-reset`, it waits for that time.
  When this time is more than 5 minutes, the error comes at once.
- Another rate limit gives the error `rate-limited` with this `Fix:` line:
  "Wait at least 5 minutes. Then call the tool again. Do not retry at once."
  `gh api rate_limit` does not show a secondary rate limit.

## The log file

`.factory/github-log.jsonl` has one line for each write and each status change.
The file is in `.gitignore`.
Each line has a status: `pending`, `done`, `failed`, `superseded`, or `dropped`.
The file is append-only. For each write, the last line wins.

Each append holds the lock folder `.factory/github-log.lock`. The factory makes the folder with an atomic `mkdir`.
- The factory waits 50 ms for the lock, then twice as long, up to 500 ms. It waits at most 10 s.
- A lock older than 30 s is stale. The factory removes it.
- After 10 s, the factory writes the line without the lock and adds a `lock-timeout` line.

When the file is larger than 1 MB, the factory compacts it under the same lock.
It keeps all `pending` entries and the last 200 other entries.

## Replay of pending writes

A write that a rate limit stopped stays `pending`.
At the start of each tool call, the factory sends the pending writes again, in their order.
- It drops a write that is older than 24 hours, or a write that is not safe to send twice.
- A later write to the same place supersedes an earlier one.
- A comment that GitHub already has with the same body is not posted again.
- A rate limit during the replay stops it. The rest waits for the next tool call.
- A write of the [GitHub App](GitHub-App) bot goes out again with the app token.

Only these writes are replayed: a new comment, a comment edit, an assignee change, a label add, an issue edit, a ref delete, and a project board change.
Status labels, new issues, PRs, reviews, and merges are not replayed. For these, the tool returns the error.

## Status snapshot

The factory refreshes the status snapshot `.factory/status.json` after `job_create`, `job_advance`, `job_sync`, `merge`, and `cleanup`.
It does this at most one time in 60 s. A `refresh` line in the log records each refresh.
The `status` tool always writes the snapshot.

## Changes
- #273: refresh the status snapshot at most one time in 60 s, not after each tool call.
- #274: remove repeated GitHub reads in `cleanup` and `job_advance`.
- #275: send GitHub writes one at a time, back off on a secondary rate limit, keep an append-only log with a lock, and replay pending writes.
- #293: replay pending bot writes with the app token.
