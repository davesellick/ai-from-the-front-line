# AI from the Front Line: AI in accounting

The evolving deck for sessions with firms' teams. Working title, Dave's words.

Live at `/ai-in-accounting`, which redirects to this folder. 47 slides.

On 13 December 2026 the backup section (48 slides) and Your toolkit, Month end and Payroll review were taken out for now. They are all in git at commit `7ffc508`: `git show 7ffc508:presentations/ai-in-accounting/index.html`. Speaker notes are matched to slides by position, so bring a slide back with its note.

Structured around the areas the firm asked for (24/11/2026), with a plain divider before each one. There were six; on 14 December 2026 the sixth, The bigger picture, was folded into Workflows and processes so that everything Dave has built sits with vibe coding: Sidgrove Intelligence now follows Disjointed workflows, because those spreadsheets are why it was built. Agility (36) was added for this firm. The demo slides and MCP vs API (18) were added on 12 December 2026, and the separate Agentic demo was taken out on 14 December because Cowork is the agentic one; every other slide is an existing one.

Built on 23 November 2026 from Auto Bank Wreck (the base, its look and its notes) and AI Native is a Lie. Edit `index.html` directly from here on. Images this deck uses were copied into `images/` (AI Native ones under `images/from-ai-native/`), so the two source decks can change without breaking this one.

## Running order

| Slides | Section |
| --- | --- |
| 1 | Cover |
| 2 | What you want from today: the three questionnaire questions and the answers that came back |
| 3 to 11 | 01 Where AI is today: the headlines, how it works, deterministic, agentic, the forms of GenAI |
| 12 to 23 | 02 Everyday work: chat, Cowork, MCP, MCP vs API, just type what you want, spreadsheets, dictation, note takers, with the first three demos |
| 24 to 34 | 03 Workflows and processes: disjointed workflows, Sidgrove Intelligence with its live walkthrough, vibe coding, the build demo, client dashboards, the good and the bad |
| 35 to 37 | 04 What good looks like: agility, know enough to be dangerous |
| 38 to 43 | 05 Risks and guardrails: not intelligent, better than a human, copilot, auto bank rec |
| 44 to 47 | Takeaways, after today, one thing this week (with chat, Cowork, build or buy as the thing to weigh up; the separate sorting slide was taken out on 14 December 2026), thank you |

## Per firm

- Slides 1 and 2 carry the firm's logo, currently Barnes & Scott (added 14 December 2026, taken from barnesandscott.com). The cover says "With the team at" beside it. For another firm, put their logo in `images/firms/` and change the two `firm-chip` images and the chip colour, which is their navy because the logo is white.
- Slide 2: fill the three answer boxes from the questionnaire. It was moved up from the end on 14 December 2026 so the session opens by checking in on what the team wants.
- The four demos, in order: Chat (14), Cowork and Skills (16), Connectors (19), Build (31). Each is the same live slide with the run of four along the bottom. The chips on 14 name what is shown; change them to suit. Demo or anonymised data only.

## Favicon and link previews

Added 14 December 2026. `favicon.svg` is the Sidgrove mark in green on ink, with `apple-touch-icon.png` made from it. The description and the link preview tags are in the head of `index.html`. `images/share.png` is the preview image, a 1200 by 675 capture of the cover, so retake it if the cover changes.

## Motion

One click moves one slide and each slide builds itself in about a second. The big serif titles come into focus like any other headline; the gradient wash on them was taken out on 14 December 2026. `deck-steps.js` in this folder drives the builds and the motion styles are in `<style id="aia-motion">` near the end of `index.html`. Add `?steps=manual` to the address for one click per step, or `?steps=all` to open every slide finished (use that for screenshots and printing).

N opens speaker notes, `?notes` opens a presenter window, `?slide=N` opens a slide. V switches the venue looks, as in Auto Bank Wreck.
