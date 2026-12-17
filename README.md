<p align="center">
  <img src="images/logo.png" width="120" alt="TODO-ish logo">
</p>

<h1 align="center">TODO-ish: Tasks &amp; Reminders</h1>

<p align="center">
  A to-do list and day planner for iPhone, Android and the web.<br>
  Write the task down, get a reminder at the time you chose, and plan the day at your own pace.
</p>

<p align="center">
  <a href="https://apps.apple.com/app/apple-store/id6771116377?pt=128877204&ct=github&mt=8">App Store</a> ·
  <a href="https://play.google.com/store/apps/details?id=com.it4music.todoish&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dai-discovery">Google Play</a> ·
  <a href="https://todoish-4ab1b.web.app">Web app</a> ·
  <a href="https://it4music.com/projects/todo-ish/">Website</a>
</p>

This repository describes TODO-ish and its MCP server for AI assistants. It holds documentation only: the app's source code is not public.

<p align="center">
  <img src="images/all-ish.jpg" width="200" alt="All tasks in one list: overdue, today and done">
  <img src="images/plan-your-day.jpg" width="200" alt="Today-ish with time blocks on a timeline">
  <img src="images/hand-tasks.jpg" width="200" alt="Adding a person to hand tasks to">
  <img src="images/time-report.jpg" width="200" alt="Time report by task">
</p>

## What TODO-ish does

- **Tasks with steps and notes**, due dates, reminders and flexible repeats, tags and attachments.
- **Today-ish:** your list for today. Drag tasks onto a 48-hour timeline to plan the day, late evening included.
- **Zones** for different parts of life (home, work, a project), ready to use without setup.
- **Hand a task to another person**, see whether they accepted it, and get a notification when it is done. Shared zones for family or a small team.
- **Built-in timer** with a time report you can print or save as a PDF, for example to send to a client.
- **Add tasks from anywhere:** Share from any app, voice input, or the Telegram bot [@todoish_bot](https://t.me/todoish_bot), which turns messages, photos and files into tasks and sends reminders to the chat.
- **Calendars:** Google Calendar and the device calendar next to your tasks; a private link shows dated tasks in Google Calendar, Outlook or Apple Calendar.
- **Toggl:** every stopped timer session goes to Toggl Track.
- **Import and export** in CSV. Face ID, Touch ID or fingerprint lock.
- No streaks, no ads, and no built-in AI that decides for you.

One account works on iPhone, Android and in the browser. On a phone you can start in Guest Mode without an account. Languages: English and Ukrainian.

## Connect your AI assistant (MCP)

TODO-ish has a remote MCP server. Your assistant can add tasks with dates and reminders, list what is on your plate, change tasks and mark them done.

| | |
|---|---|
| MCP address | `https://todoish-4ab1b.web.app/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth: Claude, ChatGPT and Codex ask you to allow access in a TODO-ish window, no key needed. Claude Code, Cursor and VS Code can also use a personal key (Settings → Integrations → API keys). |
| Price | Free, with a TODO-ish account (Guest Mode has no integrations) |

**What the assistant can do:** see your zones and tasks, add a task, change it, mark it done or open again.
**What it can't do:** delete anything. Shared zones are not included yet. Up to 60 requests a minute.

**Claude (claude.ai or the Claude app):** Settings → Connectors → Add custom connector. Name: TODO-ish, URL: the MCP address above. Then Connect and allow access.

**ChatGPT:** Plugins → Add → Add custom MCP server. URL: the MCP address above, authentication OAuth, leave Client ID and secret empty. Some ChatGPT plans don't allow custom servers.

**Claude Code:**

```bash
claude mcp add --transport http todoish https://todoish-4ab1b.web.app/mcp
```

Claude Code opens a TODO-ish window to allow access. With a key instead: add `--header "Authorization: Bearer tdi_…"`.

**Cursor** (`~/.cursor/mcp.json`), with a key from the app. VS Code and other clients take the same address and header:

```json
{
  "mcpServers": {
    "todoish": {
      "url": "https://todoish-4ab1b.web.app/mcp",
      "headers": { "Authorization": "Bearer tdi_…" }
    }
  }
}
```

**Try asking:**

- Add a task to TODO-ish for tomorrow at 10:00 with a reminder: call the dentist.
- What's on my list for today in TODO-ish?
- Turn these meeting notes into tasks in TODO-ish, in the Work zone, each with a due date.
- Move my overdue TODO-ish tasks to Friday.

The reminder for a task your assistant added comes from the TODO-ish app and, if you connect it, from the Telegram bot. Step-by-step guide with screenshots: [it4music.com/projects/todo-ish/assistants](https://it4music.com/projects/todo-ish/assistants/).

## Free and Premium

Everything used day to day is free, including reminders, repeats, time blocks, the timer with its PDF report, the web app and all integrations.

Premium (monthly or yearly, 7-day free trial) adds room: unlimited attachments (up to 600 MB per file, 5 GB per account), image previews, several timers at once, named timer sessions, shared zones of your own and custom zone icons. Prices are shown in the App Store and Google Play.

## FAQ

**Is TODO-ish free?**
Yes. The app is free to download, and everything used daily is free, including integrations with AI assistants. Premium is optional.

**Does TODO-ish work with ChatGPT and Claude?**
Yes, through its MCP server. Paste `https://todoish-4ab1b.web.app/mcp` into the assistant's connector settings and allow access. The assistant can add, change and complete tasks but never delete them.

**Which devices does it run on?**
iPhone (iOS 15 or later), Android 7 or later, and any modern browser. One account keeps the same tasks everywhere.

**Can I use it without an account?**
Yes, on the phone in Guest Mode. An account is needed for the web app, syncing and integrations.

**Can I share tasks with my family or a colleague?**
Yes. Hand a single task to another TODO-ish user and see when it is done, or share a whole zone. A shared zone of your own needs Premium; the people you invite take part for free.

**Does TODO-ish have built-in AI?**
No. If you want AI help, connect your own assistant (Claude, ChatGPT, Codex and others) through MCP. You decide what it does.

**Can I get reminders in Telegram?**
Yes. Connect [@todoish_bot](https://t.me/todoish_bot) in Settings → Integrations → Telegram. Forward a message to the bot and it becomes a task.

**Can I move my tasks in or out?**
Yes, import and export in CSV.

## Links

- Website: [it4music.com/projects/todo-ish](https://it4music.com/projects/todo-ish/) ([Українською](https://it4music.com/projects/todo-ish/ua/))
- What's coming next: [roadmap](https://it4music.com/projects/todo-ish/roadmap/)
- Support: support.todoish@it4music.com
- [Privacy Policy](https://it4music.com/privacy-policy/) · [Terms of Use](https://it4music.com/projects/todo-ish/terms/)

TODO-ish is made by [IT for Music](https://it4music.com/), operated by Sound Zone Trade LLC.

(Version 1.3.1, December 2026)
