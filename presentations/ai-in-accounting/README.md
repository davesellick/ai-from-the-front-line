# AI from the Front Line: AI in accounting

The evolving deck for sessions with firms' teams. Working title, Dave's words.

Live at `/ai-in-accounting`, which redirects to this folder. 100 slides: 52 for the session, then a Backup divider and 47 backup slides (the narrative, the science in depth, the app screens).

Structured around the six areas the firm asked for (24/11/2026), with a plain divider before each one. Agility (34) was added for this firm. The five demo slides and MCP vs API (18) were added on 12 December 2026; every other slide is an existing one.

Built on 23 November 2026 from Auto Bank Wreck (the base, its look and its notes) and AI Native is a Lie. Edit `index.html` directly from here on. Images this deck uses were copied into `images/` (AI Native ones under `images/from-ai-native/`), so the two source decks can change without breaking this one.

## Running order

| Slides | Section |
| --- | --- |
| 1 to 2 | Cover, What you told me (form answers) |
| 3 to 11 | 01 Where AI is today: the headlines, how it works, deterministic, agentic, the forms of AI |
| 12 to 23 | 02 Everyday work: chat, Cowork, MCP, MCP vs API, spreadsheets, dictation, note takers, with a demo after each of the first four |
| 24 to 32 | 03 Workflows and processes: disjointed workflows, vibe coding, the build demo, your toolkit, month end, payroll, the good and the bad, the sorting exercise |
| 33 to 35 | 04 What good looks like: agility, know enough to be dangerous |
| 36 to 41 | 05 Risks and guardrails: not intelligent, better than a human, copilot, auto bank rec |
| 42 to 48 | 06 The bigger picture: client dashboards, Sidgrove Intelligence, live walkthrough |
| 49 to 52 | Takeaways, after today, one thing this week, thank you |
| 53 to 100 | Backup |

## Per firm

- Slide 2: fill the three answer boxes from the form.
- Slide 28, Your toolkit: swap the tiles for the firm's own tools.
- The five demos, in order: Chat (14), Cowork and Skills (16), Connectors (19), Agentic (21), Build (27). Each is the same live slide with the run of five along the bottom. The chips on 14 and 21 name what is shown; change them to suit. Demo or anonymised data only.

## Motion

One click moves one slide and each slide builds itself in about a second. `deck-steps.js` in this folder drives the builds and the motion styles are in `<style id="aia-motion">` near the end of `index.html`. Add `?steps=manual` to the address for one click per step, or `?steps=all` to open every slide finished (use that for screenshots and printing).

N opens speaker notes, `?notes` opens a presenter window, `?slide=N` opens a slide. V switches the venue looks, as in Auto Bank Wreck.
