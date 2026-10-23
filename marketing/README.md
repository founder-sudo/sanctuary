# Sanctuary Marketing Agents

Three AI agents live in `.claude/agents/`, each one trained on the Sanctuary story and sharing one brand voice.

| Agent | What it does | Saves to |
|---|---|---|
| `copywriter` | Landing pages, taglines, app store listing, ads, onboarding screens, partner pitch pages | `drafts/copy/` |
| `social-media` | Posts, captions, video scripts, hooks, content calendars, launch campaigns | `drafts/social/` |
| `email-marketer` | Welcome sequences, newsletters, receipts and recaps, Big News emails, partner and sponsor outreach | `drafts/email/` |

## How to use them

Open Claude Code in this repo and just ask, naming the agent if you like:

- "Use the copywriter to write the landing page hero section."
- "Have the social-media agent plan our first two weeks of Instagram and TikTok for launch."
- "Ask the email-marketer for a 4 email welcome sequence for new players."
- "Launch week: have all three agents create a matching campaign."

You can also type `/agents` in Claude Code to see and edit them.

## Make them sound like you

1. Drop your own writing into `voice-samples/` (emails, posts, notes, anything).
2. Tweak `BRAND_VOICE.md` whenever the voice evolves. All three agents read it before every draft.

## The shared rules

Every agent follows the ethics guardrails from `DESIGN.md`: real horses, real costs, real photos, no guilt, no fake urgency, no gambling language, and no em dashes.
