# Design: avoiding AI-made looks, and buttons that feel well made

For Mode 4 in SKILL.md. Two parts: 20 visual signs that make a site look
AI-generated, and 11 button behaviours that make an app feel well made.

Security, leaks, costs and legal (including alt text, colour contrast,
keyboard navigation and the rule against made-up statistics) belong to the
`app-launch-guard` skill. This file only touches them where a design choice
depends on them.

## Start from the client, not from this list

A list of things to avoid is not enough. Start from the client's real brand,
content, photos and users, and let those decide layout, type and colour. Then
check the result against the signs below.

## Part 1: 20 signs a design is AI slop

Source: a video by jeremiava. The notes come from the captions and examples
shown in it.

| # | Sign to avoid | Note |
|---|---|---|
| 1 | Arrows on every button | Such as "Deploy →" and "Explore ↗" side by side |
| 2 | Little dots between words | Called interpuncts: "macOS · Linux · Windows" |
| 3 | Overusing eyebrows | Small labels above headings, such as "THE GAP" |
| 4 | Cream backgrounds | Often #F4F1EA |
| 5 | One italic word in the headline | Usually in an accent colour |
| 6 | Sparkle icons | Even on buttons that have nothing to do with AI |
| 7 | Everything in a card | |
| 8 | The word "quiet" | "Four quiet rules" |
| 9 | Numbered sections | 01, 02, 03 |
| 10 | Pulsing green dots | Every page claims to be "live" |
| 11 | Blurry glows behind the hero | Light with no source |
| 12 | Instrument Serif | AI's go-to serif font |
| 13 | Coloured left borders | The usual AI callout or quote style |
| 14 | Three icon cards in a row | The video calls it the most common tell |
| 15 | Pills above the headline | Says "New" or "v2.4" |
| 16 | The word "real" | "for people who do the real work" |
| 17 | Made-up stats | "99.99%", "12B": never measured |
| 18 | Two-word sentences | "One gateway. Every agent." |
| 19 | Sections fading in on scroll | Slide up, fade in, repeat |
| 20 | Dithering | Pictures made only of dots |

How to apply it:

- These are matters of taste, not errors. One can be right for a brand.
  Several together look generic.
- If the client's brand or design system uses one, follow the client.
- Numbered sections are fine where the order really matters.
- **Made-up stats are never acceptable.** They are false claims, not only a
  style problem. Use a real, sourced number or leave it out.
- The video also gave percentages, such as "on 93% of AI pages". No source
  could be found for them, so don't quote them.

## Part 2: 11 app buttons that feel well made

Source: a video by li.on.ai. Main point: you can tell how good an app is by
tapping one button.

| # | Button | What it does | Example shown |
|---|---|---|---|
| 1 | Spinner, then check | Shrinks into a spinner, then a green check | Booking a restaurant table |
| 2 | Hold to fill | Fills while held, then confirms | Sending $240 to a friend |
| 3 | Slide to confirm | Slide the knob across to confirm | Confirming a train seat |
| 4 | Shake on error | Shakes and turns red when the code is wrong | Entering a 6-digit code |
| 5 | Heart pop | Pops with a small burst and a little buzz | Liking a photo |
| 6 | Grows to screen | The button grows into the next screen | Opening a room |
| 7 | "Copied" | Says "Copied" for a second, then goes back | Copying a referral code |
| 8 | Says why it is grey | A disabled button explains itself: "Pick a time first" | Booking a gym class |
| 9 | Plus menu | Plus opens three actions and becomes a close button | Journal: Write, Voice note, Photo |
| 10 | Bouncy switch | Slides with a little bounce | Turning lights on |
| 11 | Liquid glass | See-through glass button over a picture or video | Play and pause in a media player |

How to apply it (these rules are our own, not from the video):

- Match the button to the action. Don't put all eleven in one app.
- Show the check only after the server confirms. Block double taps while it
  loads.
- Keep hold and slide for things that matter, such as paying, booking or
  deleting. Give a simple alternative, such as a confirm box, for people who
  cannot hold or drag.
- A shake needs a clear written message too.
- Vibration doesn't work in every browser, so never rely on it alone.
- Keep text readable on glass buttons, whatever is behind them.
- Respect the reduced-motion setting, and make every button work by keyboard
  and screen reader.
