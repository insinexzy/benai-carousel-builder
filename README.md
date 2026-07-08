# benai-carousel-builder

Ben AI image-first carousel builder + the daily cloud routine that runs it.

- **`skill/`** — the `carousel-builder` skill. Given source content (a newsletter, YouTube transcript, or LinkedIn post), it builds a Type B image-first carousel and exports a PDF. Renders with Higgsfield GPT Image 2 and composites the real-logo brand footer in code. This is the portable copy of `~/.claude/skills/carousel-builder`.
- **`ROUTINE.md`** — the prompt for the daily 22:00 IST cloud routine: scan Ben's inbox, pick the useful (non-promo) newsletter, invoke the skill, post the PDF draft to Slack `#yt-production`.

The routine clones this repo, reads `skill/SKILL.md`, and follows it. Rendering in the cloud uses the Higgsfield MCP **connector** (`generate_image`); locally the skill can use the Higgsfield CLI instead.
