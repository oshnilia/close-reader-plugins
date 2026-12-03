# A reading companion in Grok Bot

Grok Bot has no template file. A Bot template is a link published from a live Bot, and it carries the Bot's skills and routines but not a custom connector. So this folder holds the two things a Bot needs:

- [setup-message.md](setup-message.md): a message you send to your Bot. It adds the Close Reader connector, saves the skill and checks that both work.
- [skill.md](skill.md): the skill itself, how to use the Close Reader tools: no spoilers, careful with energy, only what the tools returned.

## Set up your Bot

1. Send your Bot the text of [setup-message.md](setup-message.md). This link puts the same text into the Bot's message box, and you send it:

   ```text
   grokbot://app/v1/prompt?text=Set%20yourself%20up%20as%20my%20reading%20companion.%0A%0A1.%20Add%20a%20custom%20connector%3A%20name%20%22Close%20Reader%22%2C%20type%20Remote%20HTTPS%2C%20server%20URL%20https%3A%2F%2Fclosereader.app%2Fmcp.%20I%27ll%20sign%20in%20to%20Close%20Reader%20when%20the%20window%20opens.%0A2.%20Read%20https%3A%2F%2Fraw.githubusercontent.com%2Foshnilia%2Fclose-reader-plugins%2Fmain%2Fgrok-bot%2Fskill.md%20and%20save%20it%20as%20a%20skill%20named%20%22reading-companion%22.%20Use%20it%20whenever%20I%20talk%20about%20books%2C%20reading%2C%20my%20notes%20or%20the%20words%20I%20translated.%0A3.%20Then%20call%20get_reading_overview%20and%20tell%20me%20what%20I%27m%20reading%20and%20where%20I%20stopped.
   ```

2. Sign in to Close Reader in the window that opens and allow access.
3. Ask it: “Where did I stop in my book?”

If the Bot can't add the connector itself, add it by hand: **Connect apps → Add a custom connector**, name `Close Reader`, type **Remote HTTPS**, server URL `https://closereader.app/mcp`, then **Add plugin**.

## A weekly reading report

A Bot can run things on a schedule. Ask it, for example:

```text
Every Sunday at 18:00 tell me how much I read this week, in which books, and how it compares with the week before.
```

Each run spends a little of your energy, like any other request.

## Publishing a template

For whoever maintains a shared reading companion Bot. From a Bot set up as above: **Bot details → Share → Create a copy → Publish → Copy link**. The template carries the skill and the routines. The connector doesn't travel with it: whoever imports the template adds it, and the skill's Setup paragraph tells the Bot how. A published template is public, so remove anything personal from the copy first.

Template link: not published yet.
