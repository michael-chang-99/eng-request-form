# Engineering Request Form

A simple web page for non-technical team members to submit requests to engineering. Submissions post directly to a Slack channel.

## Setup

### 1. Create a Slack Incoming Webhook

1. Go to https://api.slack.com/apps → **Create New App** → **From scratch**
2. Name it `Engineering Request Form`, pick your workspace
3. Under **Incoming Webhooks** → toggle **Activate Incoming Webhooks** on
4. Click **Add New Webhook to Workspace** → select channel `C03Q1N9SN84`
5. Copy the webhook URL (looks like `https://hooks.slack.com/services/T.../B.../...`)

### 2. Add the webhook URL to index.html

Open `index.html` and replace line:
```js
const WEBHOOK_URL = 'YOUR_SLACK_WEBHOOK_URL';
```
with:
```js
const WEBHOOK_URL = 'https://hooks.slack.com/services/YOUR/ACTUAL/WEBHOOK';
```

### 3. Deploy

**Option A — GitHub Pages (free, easiest)**
```bash
gh repo create eng-request-form --public --source=. --push
# Then go to repo Settings → Pages → Source: main branch → Save
# Page will be live at: https://michael-chang-99.github.io/eng-request-form
```

**Option B — just open the file locally** for testing:
```bash
open index.html
```

## Request Categories

| Category | When to use |
|---|---|
| 🐛 Bug / Something broken | A feature isn't working as expected |
| ✨ New Feature | Build something that doesn't exist yet |
| 📊 Data / Reporting | Dashboard, metric, or data export needed |
| 🔑 Access / Permissions | Someone needs access to a tool or system |
| ✏️ Content / Copy Change | Update text, images, or static content |
| 🔗 Integration / API | Connect a tool or third-party service |
| ⚡ Performance / Speed | Something is slow or resource-heavy |
| 💬 Other / Not sure | Anything that doesn't fit above |
