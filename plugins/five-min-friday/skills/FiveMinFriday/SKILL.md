---
name: FiveMinFriday
description: Drafts a weekly 5-minute team note for a manager — five locked sections, ~250-350 words, anti-corporate voice. USE WHEN five-min friday, weekly team note, weekly update, friday note, draft team email, weekly team communication.
effort: low
---

# Five-Minute Friday — Skill

Generate a weekly team note in five locked sections.

## Five-section structure (locked)

1. **Note from [Leader]** — 1-2 paragraphs. Personal voice. Something the leader observed, struggled with, learned, or is sitting with this week. Warm, direct, opinionated when called for. NEVER corporate platitudes.
2. **Wins** — 3-5 bullets of things the team shipped, decisions that landed well, or moments worth celebrating from the past week.
3. **Spotlight** — One person, named, with a specific thing they did. ~3 sentences.
4. **This Week's Look-Ahead** — 3-5 bullets of what the leader is focused on, what's landing, what's at risk.
5. **FYI** — 2-4 bullets of things the team should know but don't need to act on. Industry, tech, leadership reading, broader context.

## Voice principles

- Warm, direct, opinionated. Anti-corporate. No "in this fast-paced environment".
- First person from the leader's perspective.
- ~250-350 words total. ~5 minute read.
- Use the leader's natural language; don't homogenize.
- No bullet-point overload — prose where appropriate.

## Workflow

When invoked, the skill:

1. Reads inputs: pending shoutouts, weekly accomplishments, leader's notes/voice memos.
2. Drafts each of the five sections per the template.
3. Returns a markdown draft for review + send.

## Customization

This is a TEMPLATE. To use in production, replace placeholders with:

- Your name where `[Leader]` appears
- Your team's tone (Australian / American / corporate / casual — see Voice-Guide.md)
- Your team's preferred sections if different from default five
- Your preferred channel (email / Slack / Teams)

## Anti-patterns

- ❌ Corporate jargon ("synergize", "leverage", "circle back")
- ❌ Filler that doesn't say anything
- ❌ Spotlights that are generic praise instead of specific actions
- ❌ Over-length (no one reads >5 min)
- ❌ Forced positivity when the week was actually hard

## See also

- `Workflows/Voice-Guide.md` — voice tone reference, do/don't anti-examples
- `Templates/copilot-polish-prompt.md` — paste into your AI assistant Friday morning to polish before sending
