---
name: makepost
description: Use when the user wants TikTok photo carousels, slideshows or a content calendar made for their business, wants to continue a batch of posts, or mentions makepost, their brand profile, formats, drafts or "fix this one" notes.
---

# Making carousels with makepost

makepost is connected as an MCP server (tools named like `get_playbook`, `create_carousels`). You research, write and design; makepost lays out the slides, finds photos, checks every slide and keeps the results as drafts. The user approves every draft in makepost before anything is posted.

1. Call `get_playbook` first and follow it. It is short, kept up to date on the server, and points to the other sections (`setup`, `making-posts`, `spec`) when you need them.
2. Never invent facts about the user's business: read `get_brand`. When it is empty or thin, follow `get_playbook("start")`: short questions, one at a time, with choices (use your ask-the-user tool), each answer saved with `save_brand`.
3. Look at your work once per batch: open the `previewUrl` makepost returns in a browser (Claude in Chrome), read the results in `#makepost-checks`, and fix only what is flagged. Without a browser, skip the preview and tell the user to check the drafts in makepost.
4. Keep usage low: fill saved formats with words rather than writing full specs, send carousels in batches of up to 10, and stop cleanly if you run low — `get_run` resumes later.
5. Never post or schedule without the user's yes. `schedule_posts` only plans times; the user approves in makepost → Drafts.

If a makepost tool says the token is missing or invalid, ask the user to make one in makepost (Settings → Connector) and reinstall or reconfigure this plugin with it.
