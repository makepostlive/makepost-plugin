# makepost for Claude Code

Connects [Claude Code](https://code.claude.com) to [makepost](https://makepost.live): your agent researches your niche, writes and designs TikTok photo carousels in your brand, and sends them to makepost as drafts. You review, leave notes and approve; makepost schedules the posts.

## Install

1. In makepost, open **Settings → Connector** and create a token (you need a paid plan).
2. In Claude Code:

   ```
   /plugin marketplace add makepostlive/makepost-plugin
   /plugin install makepost@makepost
   ```

   Paste the token when Claude Code asks for it. It is stored in your system's secure credential store.
3. In makepost, connect your TikTok account (Settings).
4. Type `/makepost`. It asks a few short questions (your product link, who it's for, the goal, the look, how often), saves the answers to your brand in makepost, then makes your posts. Next week, type `/makepost` again.

The full guide, including Codex and other agents: https://makepost.live/guide

## What's inside

- `plugins/makepost/.claude-plugin/plugin.json`: the makepost connector (an HTTP MCP server) and the token prompt.
- `plugins/makepost/commands/makepost.md`: the `/makepost` command.
- `plugins/makepost/skills/makepost/SKILL.md`: when to use makepost and the rules that matter; the full playbook comes from the connector's `get_playbook` tool, so it stays current without reinstalling.
