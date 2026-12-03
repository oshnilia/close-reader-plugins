# Close Reader for AI assistants

A reading companion in the assistant you already use. Connect your [Close Reader](https://closereader.app) library to Claude, ChatGPT, Grok or another assistant, and it can:

- **talk with you about a book** you are reading, without spoilers: it knows where you stopped;
- **find a passage** or a quote in any of your books;
- **keep track of your reading**: time, days, pages, which book took the week;
- **discuss what you read and help you choose the next book**, from what you finished, marked and asked about;
- **write a post, a review or an essay** with you, from your own highlights and notes;
- **go over the words you translated**, with the sentences from your books.

This repository holds what an assistant needs for that: the address of the Close Reader MCP server and a skill, "reading companion", that teaches the assistant to use it well.

```text
Where did I stop in Anna Karenina? Remind me what happened, no spoilers.
Find where my books talk about a duel.
How much did I read this week compared with the last?
I finished The Cherry Orchard. Help me write a short post about it from my notes.
Which words did I translate this week? Quiz me.
What should I read next?
```

## What you need

- The Close Reader app ([App Store](https://apps.apple.com/app/id6817067048), [Google Play](https://play.google.com/store/apps/details?id=app.closereader)) and an account you are signed in to. The assistant reads what your account holds.
- Energy on your balance. Every request an assistant makes spends a little: see [closereader.app/assistants](https://closereader.app/assistants#energy).

## Install

### Claude

In Claude Code:

```text
/plugin marketplace add oshnilia/close-reader-plugins
/plugin install close-reader@close-reader
```

In Claude on the web or on the desktop: **Customize → Plugins → Add → Add marketplace**, enter `oshnilia/close-reader-plugins` and install Close Reader.

The plugin adds the connector and the skill. To add the connector alone: **Customize → Connectors → Add custom connector** and paste the address below. The first request opens the Close Reader sign-in page: sign in and allow access.

### ChatGPT

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins), select the plus button, then **Add custom MCP server**.
2. Paste the address below, keep OAuth as the sign-in, confirm the warning, select **Create as a plugin** and install it.
3. Sign in to Close Reader and allow access. In a chat, call it with `@`.

OpenAI's help says custom MCP servers are available on Business (admins and owners), Enterprise and Edu, and on Pro for servers that only read, which is all Close Reader needs.

The skill is separate there: **Plugins → Skills → Add → Upload from your computer**, with a zip of the folder `plugins/close-reader/skills/reading-companion`. A workspace admin can instead import this repository (**Admin → Plugins → Add → Import marketplace**) or upload a zip of `plugins/close-reader`, which carries both.

In Codex:

```text
codex plugin marketplace add oshnilia/close-reader-plugins
```

Then install Close Reader from `/plugins`.

### Grok

Open [grok.com/connectors](https://grok.com/connectors), choose **New Connector → Custom** and paste the address below.

### Grok Bot

[grok-bot](grok-bot/README.md) has a message that sets a Bot up as a reading companion: it adds the connector and saves the skill.

### Any other assistant

Any assistant that takes a remote MCP server works. Add a custom connector with the address below, sign in to Close Reader in the window that opens, and allow access.

```text
https://closereader.app/mcp
```

Step-by-step instructions for each assistant: [closereader.app/assistants](https://closereader.app/assistants).

## What the assistant can read

Only on request, and only reading: your library and the details of your books, the text of your books, your reading position, reading sessions and time, highlights, bookmarks, notes and saved AI answers, saved words and the history of translations, your chats about books in the app, your plan and energy balance.

It can't add, change or delete anything, and it can't buy anything.

**Spoilers.** An assistant gets nothing past the place where you stopped in a book. To let it see a whole book, switch that book to “Whole book” in the app, in the book's chat. The setting is per book, and an assistant can't change it.

**Disconnecting.** In the app: Settings → AI assistants → Disconnect.

**Privacy.** What an assistant reads passes to the company that runs the assistant, under its own terms. The rest is in the [Privacy Policy](https://closereader.app/privacy#assistants).

## The tools

| Tool | Energy | Gives |
| --- | --- | --- |
| `get_account` | free | plan, energy balance, prices, how many books are ready for search |
| `get_reading_overview` | 1 | recent books with position, reading time, latest notes and words |
| `list_books` | 1 | the library: title, author, progress |
| `get_book` | 1 | one book: details, position, reading time, counts |
| `search_books` | 3 | the passages that best match a query, by meaning and by wording |
| `get_book_context` | 1 per 1 000 words | a digest of a book: summaries, the latest text, your notes |
| `read_book` | 1 per 1 000 words | the text of a book from a place |
| `get_notes` | 1 | highlights, bookmarks, notes, saved AI answers |
| `get_vocabulary` | 1 | saved words and the history of translations |
| `get_chats` | 1 | your chats about books in the app |
| `get_reading_activity` | 1 | time and pages by day, by book or by session |

The server speaks MCP over Streamable HTTP and signs you in with OAuth 2.1. A search or a text request that returns nothing is not charged; a data call that comes back with an empty list still costs 1 ⚡.

## What is in this repository

```text
plugins/close-reader/              one plugin for every assistant
  .claude-plugin/plugin.json       Claude: the manifest
  .mcp.json                        Claude: the server's address
  plugin.json, mcp.json            the portable Agent Plugins format: ChatGPT, Codex and others that read it
  skills/reading-companion/        the skill, in the open Agent Skills format
  assets/                          the logo
.claude-plugin/marketplace.json    the marketplace file for Claude
.agents/plugins/marketplace.json   the marketplace file for Codex and ChatGPT workspaces
grok-bot/                          Grok Bot: the setup message and the Bot's skill
```

Checked so far: `claude plugin validate` passes, and `plugin.json` and `mcp.json` are valid against the Agent Plugins 1.0.0 schemas.

## License

MIT for the files here. The Close Reader name and logo are not covered. The app and the server are not in this repository.
