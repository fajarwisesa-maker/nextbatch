# NextBatch

**Campus Project Continuity and Cross-Batch Handover Platform**
STACK 2026 (GDGoC ITB) · Case 1: Smarter Campus and Learning
Team **kita kasih know** · President University

## What it is

Every semester, student teams at President University build apps, devices and products for course exhibitions. Most of these projects stop once the course ends. NextBatch makes each finished project a starting point for the next batch:

- **Project Passport**: a handover record whose fields change with the product type (app, IoT device, physical product). It has three visibility levels: public, signed-in students, and approved team only.
- **Discover**: browse past projects by course, batch and type.
- **Idea Check** (AI-assisted): describe an idea in one sentence and see the closest past projects. It can miss projects, so a person always opens the Passport.
- **Request to continue**: two-step approval, first by the founding team and then by the lecturer. Files unlock only after both approve.
- **Contribution History**: a permanent, append-only record of what each batch added, so founders keep their credit.

## Status (semifinal, 30 November 2026)

| Part | Status |
|---|---|
| Clickable prototype (Figma) | Done. All main flows, seven real projects |
| Student survey (n = 42), intake form (n = 8) | Done |
| Application code | Not started. Planned 1 to 19 December 2026 |
| Idea Check | Mocked in the prototype ("Example result" label) |

## Prototype

- **Clickable prototype:** [Open the prototype](https://www.figma.com/proto/YMl0u4iEDUkJJl3HuXO34K/NextBatch-UI-Design?node-id=54-1714&page-id=53%3A147&starting-point-node-id=54%3A1714&scaling=min-zoom&content-scaling=fixed&show-proto-sidebar=1). It starts at Discover; the sidebar lists two flows, **"NextBatch · main flow"** and **"Idea Check · no match"** (the empty-result state).
- Design file: https://www.figma.com/design/YMl0u4iEDUkJJl3HuXO34K (page **FINAL PROTOTIPE**)
- Main path: Discover → Idea Check → Cyber Escape passport → Request to continue → Request sent → Track in Requests → founder approved → lecturer approved (after 2.5 seconds) → View history.

## Planned stack (Final Round)

Next.js on Vercel · Supabase Auth (Google, campus accounts only) · Supabase Postgres with row-level security · pgvector for Idea Check · files stay in each team's own Google Drive folder or repository.

## Team

| Member | Role |
|---|---|
| Fajar Ilham Surya Wisesa (team lead) | Product Lead |
| Samuel Laban Halawa | User Research & Testing |
| Fuaduzzaki | UI/UX & Prototype |
| Aryah Julio Miracle Kaensige | Developer |

## AI Use

We used Claude (Anthropic) to help build the Figma prototype screens, to edit the demo video (layout, captions, timing) and to draft and edit the language of the proposal. Project covers marked "Team image" are the teams' own; covers marked "Illustration" were generated with AI. One sentence in the demo video was re-voiced with an AI clone of the speaker's own voice (ElevenLabs, with his consent) to report updated survey numbers. Audio was cleaned with DeepFilterNet and transcribed with Whisper. The problem, the surveys and their data, the product decisions and the final content are the team's own.

## Third-party resources

- President University logo, used with permission from the head of the study program.
- Fonts from Google Fonts (Plus Jakarta Sans, Instrument Serif and others). Icons based on the Lucide open-source set.
- Video: exhibition footage by setsail.bizaccel and President University. Music "Technology Trailer" from Pixabay.
- Cover images of Lido Flow and Cyber Escape are the teams' own posters.

## Data and privacy

Project data comes only from teams who gave consent through the intake form. Survey results are reported as collected (n = 42, 3 to 29 November 2026). We store only name, campus email, batch and team, in line with Indonesia's Personal Data Protection Law (Law No. 27 of 2022).
