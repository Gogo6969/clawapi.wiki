# Activity & Logs

## Activity Tab

The Activity tab gives you a real-time overview of what's happening:

- **Status Cards** — Provider count, pending requests, approved count, denied count
- **Recent Activity** — The last 5 audit log entries
- **Pending Requests** — If any requests are waiting for approval, they appear here with Approve/Deny buttons

Click any status card to jump to the relevant tab or filter.

## Logs Tab

The Logs tab shows the full audit history of every API request ClawAPI has processed.

### Features

- **Search** — Filter by provider name, domain, or reason
- **Result Filter** — Show All, Approved only, Denied only, or Errors only
- **Details** — Each entry shows the scope, requesting host, reason, timestamp, and result
- **Clickable Cards** — The status cards at the top act as quick filters

### What Gets Logged

Every request that passes through ClawAPI is logged with:
- **Provider** — Which API provider was used
- **Host** — Which domain made the request
- **Result** — Approved, Denied, or Error
- **Timestamp** — When the request occurred
- **Reason** — Why it was approved or denied

### Data Storage

Audit logs are stored locally in `~/Library/Application Support/ClawAPI/audit.json`. They are never sent anywhere.
