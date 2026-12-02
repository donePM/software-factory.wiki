# Prober

The prober tests the service of an API job with load and abuse requests.
Its result counts as a review.
Go back to [Home](Home).

## When it runs

The intake gives the surfaces of the change.
A job with the `api` surface always gets the reviewer `probe`. The default model is `sonnet`.
The `surfaces.api` key of `.factory/config.json` sets the other reviewers of an API job. The default is `security: opus`.

## How it works

The `prober` agent runs in each round, in parallel with the other reviewers.
1. It starts the service from the job worktree, with `PORT` set to the job port.
   It waits at most 60 seconds for an answer.
2. It writes a plan file `round-N/probe-plan.json` with one request for each new or changed endpoint, and the paths for the abuse requests.
3. It runs `node scripts/probe.ts <plan>`. The runner sends the requests in parallel and repeats them.
   It prints the status counts, the failures, and the response times as JSON.
   The abuse requests send large bodies, wrong types, and injection patterns.
4. It sends single `curl` requests for these cases:
   - a new endpoint without auth, when the spec asks for auth,
   - an id of another user (IDOR),
   - many fast requests, when the spec asks for a rate limit.
5. It stops the service and writes `round-N/probe.md` with `VERDICT: PASS` or `VERDICT: CHANGES`.

The factory waits for `probe.md` as for each other routed review file.
A service that does not start gives `VERDICT: CHANGES` with one `blocker` finding.

## Limits

- The prober and the runner test only `127.0.0.1` on the job port. The runner refuses another host (`probe-host`) or another port (`probe-port`).
- The prober installs nothing and changes no file in the worktree.
- The job port can be in use by another process. The factory does not check this.

## Changes
- #196: add a load and abuse runner that tests only `127.0.0.1`.
- #197: add the prober agent, whose `probe.md` counts as a routed review for API jobs.
