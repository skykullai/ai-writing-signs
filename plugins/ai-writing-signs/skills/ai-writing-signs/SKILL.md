---
name: ai-writing-signs
description: Spot and remove the tell-tale signs of AI-generated writing, based on Wikipedia's "Signs of AI writing" field guide. Use it in two directions. DETECT - when someone asks whether text "sounds like AI", "looks ChatGPT-written", was generated, needs an AI-writing check, or wants a draft reviewed for robotic/LLM phrasing (essays, articles, Wikipedia drafts, cover letters, LinkedIn posts, emails, reviews, comments, commit messages). HUMANIZE/AVOID - when asked to rewrite text so it doesn't read as AI, "de-AI" or humanize a draft, remove AI-isms, or write something that must sound natural and human. Use it even when the user only says "make this sound less robotic" or "does this read like a bot wrote it". ALSO use it whenever you build or edit a website, web app, landing page or any UI and write user-facing text (headings, hero copy, buttons, feature lists, empty states, emails, README/marketing text), so the product doesn't read as AI-generated. ALSO use it for the visual design of websites and apps (layout, type, colour, buttons, animation), so they don't look AI-made and their buttons feel well made.
---

# AI writing signs

A working guide built from Wikipedia's "Signs of AI writing" page. The full
catalogue of patterns, with examples, strength ratings and the era each sign
belongs to, is in `references/patterns.md`. Read it before any detection
report or humanizing rewrite; the quick list below is only a reminder.

## The idea behind all of it

LLMs regress to the mean. They replace the specific (a date, a number, who
did what) with the generic and flattering (a "pivotal role", a "lasting
legacy"). Almost every sign is a symptom of that: words that announce
importance instead of facts that show it, vague attribution instead of a named
source, a tidy formula instead of what the material actually supports. Keep
this in mind and you can recognise new variants the list doesn't name yet.

The signs are evidence, not proof. Humans write "crucial" and use em dashes.
The page itself warns that AI detectors have real error rates and that people
are near chance at spotting AI text by feel. So weigh signs, count clusters,
and say how confident you are.

## Mode 1: Detect

Use when asked "is this AI?", "does this sound generated?", or to review a
draft for AI tells.

1. Read `references/patterns.md`.
2. Go through the text and note every hit: the pattern ID, the exact phrase,
   and where it is.
3. Weigh them:
   - Very strong signs settle it almost alone: leftover chat replies ("I hope
     this helps"), placeholders ("[Your Name]", "2025-XX-XX"), leaked tokens
     ("oaicite"), knowledge-cutoff talk, refusals, fake citations.
   - Medium signs matter in clusters: three or four different patterns in one
     paragraph is a much stronger signal than one pattern repeated.
   - Ignore section K ("signs that do NOT work alone") as evidence. Note the
     human signs in section J if present.
   - Consider era: em dashes and brochure words are dated signs; "associated
     with", record-listing and "should be treated as… rather than…" hedges
     are the current ones (2026).
4. Report in this shape:

```
## Verdict
Likely AI / Mixed or AI-edited / Likely human / Can't tell — and one line why.

## Signs found
| # | Pattern | Quote | Strength |
|---|---------|-------|----------|
| 1 | A6 Shallow "-ing" analysis | "…, highlighting its enduring appeal" | medium |

## Signs of human writing
(anything from section J, or "none noted")

## Caveats
What can't be judged from this text alone (no edit history, no sources to check, short sample).
```

Keep the verdict honest. If there are only weak signs, say "can't tell" rather
than guessing. Never present the verdict as proof that a specific person
cheated; describe the text, not the person.

If the user also wants it fixed, follow Mode 2 after the report.

## Mode 2: Humanize / avoid

Use when rewriting a draft so it doesn't read as AI, or when writing anything
that should sound like a person wrote it. The goal is better writing, not
camouflage: specific, plain, and true to the source. Don't invent facts to
replace vague claims. If a vague claim has no fact behind it, cut it or ask.

Rewrite rules, each tied to the patterns it removes:

- **Say the fact, not its importance** (A1, A2, A6). Replace "played a
  pivotal role in shaping the regional economy" with what happened: "employed
  1,200 people at its peak". If there's no fact, delete the sentence.
- **Name the source or drop the claim** (A3, A8). "Critics praised it"
  becomes "The Guardian's reviewer called it…", or goes.
- **State roles directly** (A7). Not "associated with the company's
  leadership" but "was chief financial officer from 2019 to 2022".
- **Use "is" and "has"** (B2). "The museum is…", not "serves as" / "stands
  as" / "boasts".
- **Drop the straw-man contrast** (B3). Say what the thing is; skip "not
  just X, but Y" and "rather than X".
- **Break the rule of three** (B5). Use the number of items you actually have.
  One good adjective beats three.
- **Cut AI vocabulary** (B1, L1). delve, tapestry, testament, intricate,
  showcase, underscore, pivotal, crucial, vibrant, nestled, landscape, foster,
  leverage, multifaceted, robust, seamless. Use the plain word.
- **No wrap-up formula** (A9, L3). No "Despite challenges… future looks
  bright", no "In conclusion", no closing summary paragraph.
- **No hedging filler** (D2). Drop "It's important to note", "based on
  available information", "should be treated as… rather than…". If something
  is uncertain, say exactly what is unknown.
- **Format for the destination** (C, E). Sentence-case headings, bold only
  where truly needed, no emoji in formal text, no Markdown in places that
  don't render it, no bullet list where a paragraph reads better.
- **Punctuation** (L5). Use em dashes sparingly; commas, colons, full stops
  and brackets do most of the work. Don't overcorrect into choppy sentences.
- **Repeat the word** (L8). Call the city "the city" again rather than
  rotating through synonyms.
- **Remove chat residue** (D1, D3). No "Certainly!", "I hope this helps",
  placeholders or bracketed blanks in the deliverable.

After rewriting, scan the new text against the quick list below once more,
since rewrites tend to slip some patterns back in. When the user asked for a
humanized version, briefly list what you changed and anything you cut because
no fact supported it.

## Mode 3: Coding websites and apps

When you write or change user-facing text in code (JSX/HTML strings, i18n
files, meta tags, emails, toasts, empty states, README), apply Mode 2 as you
write, not as a later pass. Then do one scan of the copy you added before
finishing. The Wikipedia patterns carry over directly; on websites they show up
as these (this part is our own extension, not from the Wikipedia page):

- **Hero copy that announces instead of says:** "Unlock the power of…",
  "Elevate your…", "Revolutionize the way you…", "Seamless, scalable, secure",
  "Your all-in-one solution". Say what the product does for whom, in one plain
  sentence ("Book a doctor's appointment in two taps").
- **Rule-of-three feature grids** with emoji or generic icons and
  "-ing" filler ("Empowering teams, fostering collaboration"). Use the real
  number of features and concrete descriptions.
- **Vague social proof:** "Trusted by thousands", "Loved by teams worldwide"
  with no source. Use real numbers or leave it out; never invent testimonials,
  counts or logos.
- **Chat residue in the UI:** "Certainly!", "Here's your…", "I hope this
  helps", leftover "Lorem ipsum", "[Company Name]", "example.com".
- **Title Case Everywhere and Emoji Headings.** Use sentence case for
  headings and buttons unless the project's style says otherwise.
- **Over-friendly microcopy:** "Oops! Something went wrong 😅". Prefer
  "Couldn't save the file. Check your connection and try again."
- **Em-dash-heavy taglines** and "Not just X — it's Y".
- **Matching the existing voice:** if the project already has copy, follow
  its tone and terms rather than imposing a new one.

Don't rewrite existing copy the user didn't ask you to touch; mention it
instead if it's full of AI tells.

## Mode 4: Visual design of websites and apps

Use when building or restyling a page, screen or component: layout, type,
colour, icons, animation and buttons. Read `references/design.md` first. It
holds 20 visual signs that make a design look AI-made and 11 button
behaviours that make an app feel well made.

1. Start from the client's real brand, content, photos and users. Let those
   decide layout, type and colour. The list of signs is a check, not a
   starting point.
2. Avoid clusters of the 20 signs. One can suit a brand; several together look
   generic. If the client's brand or design system uses one, follow the client.
3. Never show made-up stats. That one is a false claim, not a matter of taste.
4. Pick buttons that fit the action, not all eleven. Follow the rules under
   Part 2 of `references/design.md`: confirm only after the server does, give
   alternatives to hold and slide, respect reduced motion, work by keyboard
   and screen reader.
5. Before finishing, scan the page against both lists and Mode 3.

Security, costs and legal checks belong to the `app-launch-guard` skill, not
this one.

## Quick list (full detail in references/patterns.md)

- **Content:** inflated significance; "shaped the conversation"; listing
  coverage instead of content; leaning on records and databases; "digital
  presence"; "-ing" analysis tails; vague "associated with"; vague
  attribution; "despite challenges" formula; "Awards and recognition"
  sections.
- **Language:** AI-vocabulary clusters; "serves as" for "is"; negative
  parallelisms; titles treated as things; rule of three.
- **Style:** Title Case headings; heavy bold; bold-label bullets; wrong
  heading levels; emoji; curly quotes.
- **Chat residue:** "I hope this helps"; source-availability hedges;
  placeholders.
- **Markup:** stray Markdown; "oaicite" tokens; nonexistent templates.
- **Citations:** dead or invalid links, ISBNs and DOIs; DOIs to the wrong
  paper; no page numbers; `utm_source=chatgpt.com`; search links; unused
  references.
- **Comments and edit notes:** pasted chatbot replies; invented policies;
  "preserved/ensured/adheres to" summaries; customer-service tone.
- **Dated:** brochure words; knowledge-cutoff talk; "In conclusion"; refusals;
  em-dash overuse; abrupt cut-offs; elegant variation.
- **Not evidence alone:** perfect grammar, bland or fancy prose, single
  transition words, unsourced content.
