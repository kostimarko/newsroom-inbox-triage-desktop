# Newsroom Inbox Triage — Claude Desktop Cowork

Hourly inbox triage for newsrooms using Claude Desktop's Cowork scheduling + Gmail MCP. Classifies incoming emails as urgent / monitor / noise, applies a Gmail label, and posts a Slack digest.

**Requirement:** Claude Desktop with a paid plan (Pro, Max, Team, or Enterprise).

---

## Setup

### 1. Connect Gmail MCP in Claude Desktop

1. Open Claude Desktop → Settings → Integrations
2. Add the Gmail MCP and authorize access to your newsroom's Gmail account
3. Confirm the integration is active before proceeding

### 2. Create a Slack incoming webhook

1. Go to your Slack workspace → Settings → Apps → Incoming Webhooks
2. Create a new webhook pointing to your triage channel (e.g. `#inbox-triage`)
3. Copy the webhook URL — it looks like `https://hooks.slack.com/services/T.../B.../...`

### 3. Set up the Cowork scheduled task

1. Open Claude Desktop → Cowork → Scheduled Tasks → New Task
2. Set frequency: **Hourly**
3. Paste the contents of `prompt.md` into the task's prompt field
4. Replace `YOUR_SLACK_WEBHOOK_URL` with the webhook URL from Step 2
5. Save the task

### 4. Verify the setup

Trigger the task manually once to confirm:
- Claude reads your inbox without errors
- The Slack digest appears in your triage channel
- A test urgent email (if you have one) gets the "Urgent" Gmail label

---

## Limitations

- **Requires the computer to be awake and Claude Desktop to be open.** If your machine sleeps or the app closes, the task will skip and run when it next wakes.
- For 24/7 coverage without a machine dependency, see the follow-up article using Claude Code remote triggers.

---

## Files

| File | Purpose |
|---|---|
| `prompt.md` | The full triage prompt — paste into your Cowork scheduled task |
| `README.md` | This file |
