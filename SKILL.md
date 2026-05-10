---
name: discord-announcement-creator
description: >
  Generate polished, on-brand Discord announcements in a consistent community-friendly format.
  Use this skill whenever the user wants to write a Discord announcement, server post, community
  update, campaign post, or @everyone message — especially for events, referral campaigns, giveaways,
  launches, rule reminders, maintenance notices, or any other server communication. Trigger even
  when the user says things like "write a discord post", "make an announcement", "draft something
  for my server", or pastes a reference announcement and says "make one like this".
---

# Discord Announcement Creator

Generates structured, engaging Discord announcements that feel human, community-first, and
on-brand — not robotic or corporate. Follows a consistent format with emoji rhythm, a clear
hook, scannable body, and a warm close.

---

## Anatomy of a Good Discord Announcement

Every announcement should follow this structure:

```
[EMOJI] [Hook headline — punchy, 1 line]

[Friendly opener — 1–2 sentences, conversational]

[Body — the actual info. Use short paragraphs or emoji-led bullet points]

[Fine print or edge cases — 1–2 lines, still friendly in tone]

[Warm close — appreciation, hype, or both]
[Optional: @everyone or @role tag]
```

---

## Format Rules

- **Emoji rhythm**: Use 1 emoji per key point. Don't overload every line. Let some lines breathe.
- **Sentence length**: Short. Punchy. No walls of text.
- **Tone**: Warm, genuine, slightly casual — like a founder or community manager who actually
  likes their community. Not a PR bot.
- **Links**: Put them on their own line with a label. Never bury a link mid-paragraph.
- **Lists**: Use emoji bullets (🔗, 📅, ✅, ⚠️, etc.) for scannable multi-point info.
- **Call to action**: Make it clear and singular. Don't give three different things to do.
- **Fine print**: Acknowledge edge cases briefly. Use a 😄 or similar to keep it light.
- **Close**: Always end with a thank-you, hype line, or community shoutout.

---

## Branding Inputs

When creating an announcement, gather (or infer from context) the following:

| Field | Description |
|---|---|
| `brand_name` | The server/product/community name |
| `brand_emoji` | A signature emoji for the brand (e.g. 🟠, 💙, 🔥) |
| `tone` | Casual / Professional / Hype / Friendly — default: Friendly |
| `campaign_type` | Referral / Giveaway / Launch / Maintenance / Rule reminder / Custom |
| `key_details` | Dates, rewards, links, conditions, limits |
| `cta_link` | The primary action URL (if any) |
| `ping` | @everyone / @here / specific role / none |

If the user pastes a reference announcement (like a competitor's or a previous post), extract
the structure and replicate the format with the new brand and details.

---

## Campaign Type Templates

### Referral Campaign

```
🎉 [Reward headline — e.g. "Invite Friends, Get [Reward]!"]

Hey everyone! 👋

[1 sentence on what the campaign is and why it's exciting.]

Here's the deal:
[Core mechanic — what they do → what they get. Keep it to 1–2 lines.]

🔗 [CTA label]:
[link on its own line]

⚠️ [Edge case / fair use reminder — friendly, not legal-speak]

[Confirmation of what counts / doesn't count — 1 line, reassuring]

[Warm close — thank the community, express genuine appreciation] 🚀
[ping]
```

### Giveaway

```
🎁 [Prize] Giveaway — [Deadline or "Ending Soon"]!

Hey [community name]! 👋

[What's being given away and why you're doing it — 1–2 sentences]

**To enter:**
✅ [Step 1]
✅ [Step 2]
✅ [Step 3]

📅 Ends: [Date/Time + Timezone]
🏆 Winners: [How many + how chosen]

[Any eligibility notes — brief, friendly]

Good luck to everyone! 🍀
[ping]
```

### Launch / Feature Announcement

```
🚀 [Feature/Product] is [live / here / now available]!

[1-sentence description of what it does and why it matters]

**What's new:**
🔹 [Feature 1]
🔹 [Feature 2]
🔹 [Feature 3]

🔗 [Try it / Read more]:
[link]

[Any caveats — beta, region-limited, etc.]

Let us know what you think — we're all ears! 💬
[ping]
```

### Maintenance / Downtime Notice

```
⚠️ Scheduled Maintenance — [Date & Time + Timezone]

Hey everyone,

[Service name] will be offline for approximately [duration] for maintenance.

📅 Start: [Date + Time + Timezone]
⏱️ Expected duration: [X hours]
🔧 What's affected: [Services/features]

[What they should do beforehand if anything — save work, log out, etc.]

We'll post an update here once everything's back up. Thanks for your patience! 🙏
[ping]
```

### Rule Reminder

```
📋 A quick reminder about [topic]

Hey [community]! 👋

[1 sentence on why this is being brought up — recent issues, new members, etc.]

[Rule or expectation — stated plainly, not aggressively]

[Why the rule exists — brief human rationale]

If you've got questions, drop them in [channel]. We're always happy to chat. 😊
```

---

## Localisation & Edge Cases

- **No link?** Remove the CTA line entirely — don't write "coming soon" as a placeholder.
- **Unknown end date?** Use "for a limited time" rather than a fake date.
- **B2B/professional tone?** Drop the casual opener ("Hey everyone! 👋") and start directly
  with the headline. Still use emoji, just more sparingly.
- **Long campaigns?** If there are many steps or conditions, consider a "TL;DR" line at the
  top before the full breakdown.

---

## Output Format

Return the announcement as plain text formatted for Discord (no markdown code block unless
asked). Use `**bold**` sparingly for labels only. Do not use headers (`# H1`) — they don't
render properly in Discord.

If the user asks for variations, produce 2–3 versions with notes on tone differences.
