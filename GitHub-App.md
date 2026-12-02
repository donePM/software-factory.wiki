# GitHub App

The factory can write to GitHub as its own bot, a GitHub App.
Without the app, the factory writes everything with your gh login.
Go back to [Home](Home).

## Why use the app

GitHub does not let you approve your own PR.
When the bot opens the factory PR, the bot is the PR author.
Then your approval counts as a real review.
The factory comments and labels also show the bot as their author, not you.

## Create the app

1. Run `/factory:setup bot`. The `app_create` tool opens a page in the browser.
2. Click "Create GitHub App". GitHub then opens the repo page.
3. Copy the URL from the address bar and paste it into the session.
4. `app_create` with `code` gets the app and its private key from GitHub.
   It keeps the key only in the macOS keychain, service `factory-github-app`. The key is never in a file.
5. Open the `installUrl` from the result, and install the app on the repo.

The app is private. It gets these permissions: contents, issues, pull requests, and workflows (write), and metadata, checks, and statuses (read).
It has no webhook and no events. The factory still polls GitHub.

## Which login writes what

| Writer | Writes |
|---|---|
| The app bot | The factory PRs, the factory comments, and the labels. |
| Your gh login | Your own comments (`/factory:feedback`, `/factory:answer`, `/factory:choose`), the assignment, the project board, the approval, and the merge. |

GitHub does not let a bot be an assignee, so the assignment stays with your gh login.
The merge approves the PR with your gh login, because the bot is the PR author.

## How the token works

`appSource` reads the key from the keychain and signs a JWT with RS256.
It gets an installation token for the repo through `curl`. The token is good for 1 hour.
`curl` reads the headers from stdin, so the JWT is not in the process list.
Each `gh` and `git` call gets the token as `GH_TOKEN`. The token never goes into the git config.

When there is no key, no installation, or no network, the factory uses your gh login for all writes.
Old factory comments of your gh login stay readable. The bot posts a new comment next to them and edits only its own comments.

A write of the bot that a rate limit stopped goes out again with the app token.
The [GitHub log](GitHub-Log) page has the details.

## Limits

- The key is kept only in the macOS keychain. On another system, `app_create` stops with the error `no-keychain`.
- When the keychain refuses the key, the error `keychain` names the page where you delete the app. Then run `/factory:setup bot` again.

## Changes
- #201: get the gh and git tokens through one token source.
- #202: create a GitHub App with the manifest flow, and keep its key in the keychain.
- #203: make short-lived installation tokens from an app JWT.
- #289: open the factory PRs with the app token when the app is installed.
- #292: split the factory login from the operator login.
- #293: replay pending bot writes with the app token.
