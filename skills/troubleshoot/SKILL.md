---
name: troubleshoot
description: "When something did not work: read the error code, call get_help, then retry or reconnect, or report it to the team."
---

# Troubleshoot

Use this when a call fails, a post is stuck, an automation did not react, a DM did not arrive, or the person asks why something happened.

## Procedure

1. Read the error code from the response (`error.code`), or the target's reason from `get_post`.
2. Call `get_help` with that `code` (or a short `query` in any language, and `platform` when it is one channel). Use `locale` for the person's language. Give them the answer's steps and its link.
3. Act on it with the table below. Never repeat the same failing call more than once without changing something.
4. If that does not solve it and the person wants the Uplika team to look, ask them first ("Should I send this to the Uplika team?"). Show what you will send: their own words (`personSaid`, in their language, not rewritten) and your account of what you tried (`summary`). On their OK call `report_problem` once, with the `code`, `requestId`, `tool`, `post` and `helpId` you have. Do not paste logs, tokens or keys; Uplika attaches its own request records. Tell them the reply goes to the email on their Uplika account, without promising when. A repeat of the same problem within a day is recorded but not emailed again, so do not send it twice. If it answers `support_daily_limit`, point them to Contact at the bottom right of the dashboard (`faq:report-to-team`).

## By code

| Code | What it means | What to do |
|---|---|---|
| `reconsent_required` | The connected account is missing a permission this action needs: the DM permissions, or the own permission of liking on Instagram or of Threads mentions (`faq:dm-reconnect`) | Send the person to https://uplika.com/dashboard/connections to reconnect that account and approve every permission (when connecting through Facebook, Edit settings rather than Continue with previous settings), then try again |
| `feature_in_review` | The permission is still in the platform's review (`faq:feature-in-review`) | Reconnecting does not help until the review passes. Say so and stop |
| `account_disconnected` | The post's account was disconnected (`faq:disconnected-posts`) | Reconnect the same account; the post comes back with it |
| `workspace_required` | The account has more than one workspace (`faq:workspace-required`) | Show the listed workspaces, ask which, send `workspaceId` |
| `research_tool_disabled` | A research tool still in beta is turned off for agents (released tools never answer this) | Ask the person once to turn it on at the link in the error, and do not retry until they say it is on |
| `window_closed` | A DM outside the messaging window (`faq:dm-24h-window`) | Nothing can be sent until the person writes again |
| `rate_limited` | A limit was reached and nothing was run. "per-minute request limit" in the message is Uplika's limit for the workspace, which every tool and key shares (`faq:per-minute-limit`); otherwise it is a limit of one account or of the channel | Make no call to Uplika until `retryAfterSeconds` has passed (`retryAfter` is the same number); calls sent sooner are refused too. When the error gives no wait, stop and tell the person rather than calling again in a loop |
| `youtube_quota_exhausted` · `youtube_daily_cap` | Uplika's daily YouTube limit, which everyone on Uplika shares, ran out. It is not the person's account (`faq:youtube-daily-limit`) | Wait until `resetsAt` (midnight Pacific time), then try again or `retry_post`. A scheduled YouTube-only post keeps its schedule; `publish_now` answers 429 until `resetsAt`. Do not ask them to reconnect |
| a target still publishing | The post is still going out (`faq:publish-still-publishing`) | Check `get_post` later; do not publish again |
| a failed target | The channel refused it | Fix the cause the reason names, then `retry_post` |

## Tools

- `get_help`: the answer, steps and link for a code or question
- `report_problem`: send the problem to the Uplika team when `get_help` did not solve it and the person agreed
- `get_post`: per-channel status and the reason a target failed
- `retry_post`: retry failed targets after the cause is fixed
- `publish_now`: send a scheduled or draft post now (a YouTube-only post answers 429 on a YouTube-limit day and keeps its schedule)
- `list_accounts`: confirm the categories (and accounts) after a refresh
