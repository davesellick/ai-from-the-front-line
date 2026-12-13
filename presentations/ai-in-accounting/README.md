# AI from the Front Line: AI in accounting

The evolving deck for sessions with firms' teams. Working title, Dave's words.

Live at `/ai-in-accounting`, which redirects to this folder. 50 slides.

On 13 December 2026 the backup section (48 slides) and Your toolkit, Month end and Payroll review were taken out for now. They are all in git at commit `7ffc508`: `git show 7ffc508:presentations/ai-in-accounting/index.html`. Speaker notes are matched to slides by position, so bring a slide back with its note.

Structured around the six areas the firm asked for (24/11/2026), with a plain divider before each one. Agility (31) was added for this firm. The five demo slides and MCP vs API (17) were added on 12 December 2026; every other slide is an existing one.

Built on 23 November 2026 from Auto Bank Wreck (the base, its look and its notes) and AI Native is a Lie. Edit `index.html` directly from here on. Images this deck uses were copied into `images/` (AI Native ones under `images/from-ai-native/`), so the two source decks can change without breaking this one.

## Running order

| Slides | Section |
| --- | --- |
| 1 | Cover |
| 2 to 10 | 01 Where AI is today: the headlines, how it works, deterministic, agentic, the forms of AI |
| 11 to 23 | 02 Everyday work: chat, Cowork, MCP, MCP vs API, just type what you want, spreadsheets, dictation, note takers, with the first four demos |
| 24 to 29 | 03 Workflows and processes: disjointed workflows, vibe coding, the build demo, the good and the bad, the sorting exercise |
| 30 to 32 | 04 What good looks like: agility, know enough to be dangerous |
| 33 to 38 | 05 Risks and guardrails: not intelligent, better than a human, copilot, auto bank rec |
| 39 to 45 | 06 The bigger picture: client dashboards, Sidgrove Intelligence, live walkthrough |
| 46 to 50 | What you told me (form answers), takeaways, after today, one thing this week, thank you |

## Per firm

- Slide 46: fill the three answer boxes from the form.
- The five demos, in order: Chat (13), Cowork and Skills (15), Connectors (18), Agentic (21), Build (27). Each is the same live slide with the run of five along the bottom. The chips on 13 and 21 name what is shown; change them to suit. Demo or anonymised data only.

## Motion

One click moves one slide and each slide builds itself in about a second. `deck-steps.js` in this folder drives the builds and the motion styles are in `<style id="aia-motion">` near the end of `index.html`. Add `?steps=manual` to the address for one click per step, or `?steps=all` to open every slide finished (use that for screenshots and printing).

N opens speaker notes, `?notes` opens a presenter window, `?slide=N` opens a slide. V switches the venue looks, as in Auto Bank Wreck.
