# Changelog

## 1.1.1

- Fixed: expired messages were never deleted after the retention notice was sent. The notice step ran one check query per conversation and could exceed the free-plan request limit before reaching the delete step, so the whole job died silently.
- Retention notices now use a single query to find conversations that have not been notified yet, are limited to 8 conversations per run, and record every attempt (even if Telegram rejects it) so they are not retried forever.
- A failure while sending notices can no longer prevent deletion: the order is still notice first, then deletion of messages older than 19 days.
- Required Cloudflare cron triggers documented: `* * * * *` (broadcast and unanswered-message reminders) and `0 */2 * * *` (retention notices and cleanup).

## 1.1.0

- Main admin monitor now shows the numeric Telegram IDs of the link owner and the sender, in both the monitor list and the top of each monitored chat. The server only sends these fields to the main admin; owners and senders never receive them, and monitoring still does not mark messages as seen.
- Automatic-deletion (20-day retention) texts are now in Persian: the in-chat retention note, the retention notice and the onboarding line. The retention notice is always sent in Persian.
- Fixed a duplicated word in the English onboarding text.
- Fixed a regex escaping bug inside the Mini App HTML template (pinned message labels).

## 1.0.1

- Previous release.
