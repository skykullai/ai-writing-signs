# ai-writing-signs

A Claude skill for spotting and removing the signs of AI-generated writing.
It is based on Wikipedia's field guide,
[Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

It works four ways:

- **Check text.** Paste an essay, article, post or email and ask whether it
  reads as AI-written. Claude lists each sign it finds, quotes it, rates how
  strong it is and gives a verdict (likely AI, mixed, likely human or can't
  tell).
- **Rewrite text.** Ask Claude to make a draft sound less like AI. It swaps
  inflated phrasing for plain facts and won't invent facts to fill the gaps.
- **Write site and app copy.** When Claude writes headings, buttons, feature
  lists or error messages in code, it avoids the usual AI tells (slogans,
  emoji feature grids, made-up social proof).
- **Design sites and apps.** When Claude builds or restyles a page, it checks
  the design against 20 visual signs of AI-made sites (cream backgrounds,
  sparkle icons, three icon cards in a row and so on) and picks button
  behaviours that fit the action, such as a spinner that turns into a check
  only after the server confirms.

The full list of about 90 patterns, with examples, strength ratings and the
years each one was most common, is in
[`patterns.md`](plugins/ai-writing-signs/skills/ai-writing-signs/references/patterns.md).

## Install

### Claude Code (plugin)

```
/plugin marketplace add skykullai/ai-writing-signs
/plugin install ai-writing-signs@ai-writing-signs
```

To get updates later: `/plugin marketplace update ai-writing-signs`.

### Claude Code (copy the skill)

```
git clone https://github.com/skykullai/ai-writing-signs.git
```

Then copy `plugins/ai-writing-signs/skills/ai-writing-signs` into
`~/.claude/skills/` (on Windows, `C:\Users\<you>\.claude\skills\`).

### Claude.ai and the desktop app

Zip the `plugins/ai-writing-signs/skills/ai-writing-signs` folder and upload
it where you manage your skills, if your organisation allows custom skills.

## Using it

The skill loads on its own when you ask things like "does this sound like
AI?" or "make this less robotic". To have it apply whenever Claude writes
website or app copy, tell Claude once: "use the ai-writing-signs skill
whenever you write user-facing text".

The signs are evidence, not proof. People write "crucial" and use em dashes
too, and the Wikipedia page itself warns that AI detectors and human judges
both make mistakes. Don't treat a verdict as proof that someone used AI.

## Credit and licence

The pattern list is adapted and paraphrased from
[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
by Wikipedia contributors, read on 11 December 2026. Wikipedia text is
licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/),
so this repository is shared under the same licence. See [LICENSE](LICENSE).

The design notes in
[`design.md`](plugins/ai-writing-signs/skills/ai-writing-signs/references/design.md)
are based on short videos by jeremiava (20 signs of AI-made design) and
li.on.ai (11 app buttons that feel well made).
