---
name: deslop-text
description: Remove AI slop from written and UI copy and keep it out. Use when drafting, editing, or reviewing posts, threads, announcements, tips, landing copy, or interface text (buttons, cards, windows, modals, labels, and prompts).
---

# Deslop Text

Apply these rules to every draft or piece of interface text you write or edit. Check each draft against every section below, fix every violation, then cut more before showing or staging it.

If the project's own editorial or style rules conflict with these, follow the project.

## Clarity & Conciseness

- **Delete anything the reader doesn't need in order to understand or act.** Cut throat-clearing, setup fluff, and over-explanation.
- **Lead with the summary.** Put the main takeaway, update, or result in the first line before adding details.
- **State each fact once per piece.** Do not repeat the same claim in the opening, body, and closing line.
- **Move secondary context out of the main text.** Put supporting caveats, edge cases, or extra source details in a follow-up reply, footnote, or secondary section instead of packing walls of text into the main copy.
- **Cut low-value details.** Omit unnecessary counts, timestamps, or trivia unless they help the reader evaluate the claim or take action.

## Voice, Wording & Precision

- **Write plain, literal copy.** No marketing slogans, cutesy headings/hooks, or cliché `"X, not Y"` phrasing (e.g., avoid *"It's not about X, it's about Y"* or *"Signal, not noise"*).
- **Use plain language and one term per concept.** Keep naming consistent across a piece and across related pieces. Only use technical jargon when it is essential to the topic being explained.
- **Name exact actions and destinations.** When linking or suggesting a next step, state specifically what the reader will get (e.g., *"Read the release notes"*, *"Run this prompt"*), not vague filler (*"Check this out"*, *"Learn more"*).
- **Never invent or exaggerate metrics.** No vague or placeholder claims like *"10x faster"*, *"saves hours"*, or *"massive boost"*. Use verified numbers from primary sources with their exact context, or show the concrete example, command, or output directly.

## Formatting & Typography

- **No eyebrow prefixes, zero-padded numbering, or ALL CAPS.**
  - Avoid kickers like `BREAKING:`, `TIP:`, or `THREAD:`.
  - Use `1/`, `2/` (or plain bullets) instead of `01`, `02`.
  - Avoid ALL CAPS for emphasis.
- **Never join words with separator characters.** Avoid `word · word` or `a | b` chains (e.g., `Tips · News · Benchmarks`). Write normal sentences or separate lines instead.
- **No decorative or unusual symbols.** Avoid characters like `¶`, `§`, `▸`, `✦`, or ornamental dividers in headings, posts, or lists.
- **No decorative emojis.** Do not use emojis (e.g., 🔥, 🚀, 🚨, 🧵, 👇, ⚙️) as bullet points, section markers, or hype.
- **Reserve monospace for literal machine text.** Use inline code/monospace only for exact code, CLI commands, flags, model IDs, API fields, and literal syntax—never for regular emphasis.

## UI Copy

Apply these additional rules when writing or reviewing interface text (windows, panels, cards, buttons, modals, banners, labels, and prompts):

- **Never repeat what the screen already says.** Window titles, card headings, icons, and nearby labels all count as context—every remaining word and unit must add something new.
  - Storage panel: `"Sell All"`, not `"Sell all items"`
  - Build queue panel: `"In progress"`, not `"In progress here"`
  - Add Slot card: `"2 → 3"`, not `"2 → 3 slots"`
- **Keep a unit only when the number is unclear without it.** Example: `"100 → 150 per slot"`.
- **State effects plainly.** Use short, literal descriptions of what changes: `"Higher storage capacity"`, `"Faster processing"`.
- **Describe the object, not the user.** Never address the user with `"your"`.
  - `"Higher storage capacity"`, not `"Your storage holds more items"`
- **Use an icon and a number on buttons that show a price or amount.** Do not wrap them in a phrase.
  - Upgrade: up-arrow icon + cost, not `"Buy for 400 credits"`
  - Paid purchase: currency icon + price, not `"Buy for $4.99"`
  - Sell: currency icon + payout, not `"Sell for 48 credits"`
  - Resource action: item icon + cost, not `"Build for 75 credits"`
- **Put words on a button only when one of these applies:**
  - The action needs caution (`"Sell All"`, `"Delete All"`).
  - The button navigates somewhere (`"Go to Shop"`, `"Open Settings"`).
  - There is no number to show (`"Close"`, `"Cancel"`).
- **Use plain text when nothing is clickable.** Replace disabled status buttons with static text, such as `"Fully upgraded"`.
- **Fix wording mistakes everywhere.** Whenever you catch a wording mistake in one place, audit every other surface for the same issue: windows, panels, cards, buttons, modals, banners, labels, and prompts.

## Attribution

Text and copy rules adapted from [`deslop-ui`](https://github.com/gwevans/skills) by Grant Evans (MIT License).
