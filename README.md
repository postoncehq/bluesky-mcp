<p align="center"><img src=".github/cover.png" alt="Bluesky MCP server for Claude, ChatGPT, Cursor and Codex" width="100%"></p>

# Bluesky MCP Server

Bluesky MCP server for Claude, ChatGPT, Cursor and Codex. Your AI agent can write, publish and schedule Bluesky posts with images or a video through Bluesky's official API (the AT Protocol). There's no scraping, no browser automation and no Bluesky developer app to set up.

It runs on [PostOnce](https://postonce.to?utm_source=github&utm_campaign=bluesky-mcp)'s hosted MCP server and comes with Bluesky skills, so your agent knows what a good Bluesky post looks like before it posts one.

**[Start free for 7 days, no card →](https://postonce.to?utm_source=github&utm_campaign=bluesky-mcp)** · Used by 3,500+ users

[![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=bluesky-mcp) [![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=bluesky-mcp) [![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=bluesky-mcp) [![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=bluesky-mcp) [![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logoColor=white&logo=cursor)](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=bluesky-mcp) [![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=for-the-badge&logoColor=white&logo=googlegemini)](https://postonce.to/integrations/gemini?utm_source=github&utm_campaign=bluesky-mcp) [![Grok](https://img.shields.io/badge/Grok-000000?style=for-the-badge&logoColor=white&logo=x)](https://postonce.to/integrations/grok?utm_source=github&utm_campaign=bluesky-mcp) [![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logoColor=white&logo=n8n)](https://postonce.to/integrations/n8n?utm_source=github&utm_campaign=bluesky-mcp) [![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logoColor=white&logo=make)](https://postonce.to/integrations/make?utm_source=github&utm_campaign=bluesky-mcp) [![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logoColor=white&logo=zapier)](https://postonce.to/integrations/zapier?utm_source=github&utm_campaign=bluesky-mcp) [![Any MCP client](https://img.shields.io/badge/Any_MCP_client-1D4ED8?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/mcp?utm_source=github&utm_campaign=bluesky-mcp)

```
You:    Write a Bluesky post about our new open-source release, with the
        repo link, and post it now.
Claude: Drafted it with the bluesky-post-writer skill: 262 characters, the
        link and #opensource become clickable when it posts.
        Published on PostOnce to @acme.dev. Here's the live link.
```

Full setup guide with examples: [postonce.to/mcp/bluesky](https://postonce.to/mcp/bluesky?utm_source=github&utm_campaign=bluesky-mcp)

## What hosted PostOnce handles for you

| | |
| --- | --- |
| Approved platform apps | No developer app or platform review on your side. Connect your accounts and post. |
| Official APIs | Every post goes through each platform's official API. No scraping, no browser automation. |
| Retries | Temporary platform errors retry on their own, without posting twice. |
| Status per platform | Each post shows its status and live link on every platform. |

## What you can do

| Ask your agent to | How it works |
| --- | --- |
| Publish a text post now (up to 300 characters) | `create_post` on your connected Bluesky account |
| Schedule a post for later | `create_post` with `publish_at` |
| Post up to 4 images, or 1 video (up to 3 minutes, 100 MB) | `create_upload_url`, upload, then `create_post` with `media` |
| Use links, #hashtags and @mentions | They're turned into clickable rich text when the post is published |
| Save a draft to finish later | `create_draft` |
| Check whether a post went out, and get its URL | `get_post` |
| Change or cancel a scheduled post | `update_post`, `cancel_post` |
| Post the same thing to Bluesky and other platforms | Add more targets to `create_post` (LinkedIn, Instagram, TikTok, YouTube, X, Threads, Facebook, Pinterest) |

Not supported: threads and replies, quote posts, link preview cards, image alt text, reading your feed or notifications, analytics, DMs, and editing or deleting posts that are already published. Text over 300 characters is cut off, not rejected. This server publishes; it doesn't browse Bluesky for you.

## What the server's tools can do

The hosted PostOnce MCP server (`https://postonce.to/mcp`) has tools that change things on your accounts. Your agent uses them only when you ask:

- **Publish and schedule:** `create_post` and `publish_post` publish a post now or at a scheduled time on the social accounts you choose.
- **Change or cancel:** `update_post` changes a scheduled post, `cancel_post` cancels it before it goes out, and `update_draft` edits a saved draft.
- **Automate:** `create_workflow`, `update_workflow` and `delete_workflow` set up, change and delete automatic crossposting rules.
- **Change access:** `delete_account` disconnects a social account from PostOnce and clears its saved sign-in. Posts already published stay on the platform.

The other tools only read: accounts, posts, drafts, media and analytics. The server can't send direct messages, make payments or delete posts that are already live on a platform.

## Setup (about a minute)

You need a [PostOnce account](https://postonce.to?utm_source=github&utm_campaign=bluesky-mcp) (free for 7 days, no card) with your Bluesky account connected. Bluesky connects with an app password, not OAuth: create one in the Bluesky app under **Settings → Privacy and security → App passwords**, then enter your handle and that app password in PostOnce's connect form. An app password isn't your main password, and you can revoke it in Bluesky at any time.

**Claude (claude.ai and desktop) and ChatGPT:** add a custom connector with the URL below and sign in with PostOnce. No API key.

```
https://postonce.to/mcp
```

Step-by-step: [Claude](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=bluesky-mcp) · [ChatGPT](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=bluesky-mcp)

**Claude Code:** install the plugin. It adds the MCP connection and the skills together, and the first time it connects your browser opens to sign in with PostOnce. No API key.

**Cursor:** install the plugin, then click **Connect** next to `postonce` in Cursor's MCP settings and sign in with PostOnce. No API key.

**Codex:** install the plugin, then run `codex mcp login postonce` and sign in with PostOnce in the browser. No API key.

```bash
# Claude Code
claude plugin marketplace add postoncehq/plugins
claude plugin install bluesky-mcp@postoncehq
```

Step-by-step: [Claude Code](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=bluesky-mcp) · [Codex](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=bluesky-mcp) · [Cursor](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=bluesky-mcp)

**Any other MCP client:** point it at `https://postonce.to/mcp` (Streamable HTTP) and sign in with PostOnce when it asks. Clients without OAuth can send the header `Authorization: Bearer <your PostOnce API key>` instead (API keys are in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=bluesky-mcp) and need a paid plan).

## Skills included

| Skill | What it does |
| --- | --- |
| [`bluesky-post-writer`](skills/bluesky-post-writer/SKILL.md) | Writes Bluesky posts that fit in 300 characters and sound like a person, with links, hashtags and mentions that become clickable. |
| [`bluesky-bio-generator`](skills/bluesky-bio-generator/SKILL.md) | Writes a 256-character Bluesky bio, display name and pinned post idea for you to paste into your profile. |
| [`bluesky-custom-domain-handle`](skills/bluesky-custom-domain-handle/SKILL.md) | Walks you through using your own domain as your Bluesky handle, with the DNS TXT record or the /.well-known file. |
| [`bluesky-content-calendar`](skills/bluesky-content-calendar/SKILL.md) | Plans 1–4 weeks of Bluesky posts from your goals or a source you want to repurpose, drafts each one and schedules them on approval. |
| [`postonce`](skills/postonce/SKILL.md) | Publishing workflow: pick the right account, upload media, schedule, and confirm the post actually went live. |

## FAQ

**Is there an official Bluesky MCP server?**
This server uses Bluesky's official API (the AT Protocol) through PostOnce, and adds scheduling, drafts and posting to other platforms from the same request.

**Can Claude post to Bluesky?**
Yes, once it's connected to an MCP server that can publish, like this one. Claude writes the post, then calls `create_post`. It can post now or schedule for later.

**Is it safe for my Bluesky account?**
Yes. PostOnce connects with a Bluesky app password, not your main password. An app password can't change your password or delete your account, and you can revoke one in Bluesky at any time, which cuts off access immediately. Posts go through Bluesky's official API. Many MCP servers on GitHub drive a logged-in browser session or ask for your main password instead; avoid giving any tool your main password.

**Do I need a Bluesky developer account or API key?**
No. You create an app password in Bluesky's settings and enter it in PostOnce. There's no developer app to register.

**Can it post Bluesky threads?**
No. Each post is published on its own; replies and threads aren't supported. For something longer than 300 characters, split it into standalone posts or post the first part and add replies yourself in the Bluesky app.

**Does it show link previews?**
Links become clickable, but this server doesn't attach a link preview card. If the visual matters, add an image to the post.

**Is it free?**
The skills and this repo are free and MIT-licensed. Publishing runs through a PostOnce account, which you can try free for 7 days without entering a card. After that, see [pricing](https://postonce.to/pricing?utm_source=github&utm_campaign=bluesky-mcp).

## Data and privacy

- The posts, captions and media you ask your agent to publish are sent to PostOnce and on to the platforms you choose. Nothing is published without a request from you.
- Media files you upload go straight to PostOnce's file storage through a short-lived signed upload link, then publish from there. Uploaded media is publicly reachable so the platforms can fetch it.
- PostOnce stores your posts, media and connected account names so it can schedule them and show your publishing history. You can disconnect accounts and revoke access at any time in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=bluesky-mcp).
- The skills themselves run in your agent and send nothing anywhere else.

Full details: [privacy policy](https://postonce.to/privacy-policy?utm_source=github&utm_campaign=bluesky-mcp) · [terms](https://postonce.to/tos?utm_source=github&utm_campaign=bluesky-mcp).

## Other platforms

The same connection posts everywhere PostOnce supports. Platform repos with their own skills:
[LinkedIn MCP](https://github.com/postoncehq/linkedin-mcp) · [Instagram MCP](https://github.com/postoncehq/instagram-mcp) · [TikTok MCP](https://github.com/postoncehq/tiktok-mcp) · [YouTube MCP](https://github.com/postoncehq/youtube-mcp) · [Facebook MCP](https://github.com/postoncehq/facebook-mcp) · [X (Twitter) MCP](https://github.com/postoncehq/x-mcp) · [Threads MCP](https://github.com/postoncehq/threads-mcp) · [Pinterest MCP](https://github.com/postoncehq/pinterest-mcp)

## License

MIT. See [LICENSE](LICENSE).
