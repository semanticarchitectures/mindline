# Mindline project brief

*Last updated 2026-11-29*

## What it is
Mindline is a 10-minute, self-administered cognitive check-in that runs in a web browser. A person repeats it about once a month. Each result is compared only with that person's earlier results, so the app can show whether memory, attention and speed are steady or drifting from their usual range.

An optional voice assistant built on Claude talks with the person before the tasks, answers questions during them, and helps explain the results screen.

## Audience and status
- **Audience:** a **demo** for showing the concept. It is not available to the public. The original idea was public self-screening; this was narrowed on 2026-11-11.
- **Status:** working prototype.
  - `main` holds the five-task check-in.
  - Pull request #1 (`voice-assistant`) adds the voice assistant. As of 2026-11-29 it is open and unmerged. It has been tested against a simulated API stream, but not yet against the live Claude API or with real speech input.
- **Not:** a medical device, a diagnostic tool, or clinically validated.

## Repository: github.com/semanticarchitectures/mindline
| Path | What it is |
|---|---|
| `index.html` | The whole app: views, tasks, scoring, baseline logic, storage, and an inline style and script |
| `assistant.js` | The voice assistant (PR #1): Web Speech input and output, streamed Claude Messages API calls, prompts, tools and the safety path |
| `worker/` | An optional Cloudflare Worker proxy that keeps the API key off the page and uses a passcode instead (PR #1) |
| `fonts/` | Self-hosted Atkinson Hyperlegible and Literata, under the SIL Open Font License |
| `README.md` | Setup, hosting and privacy notes |

## How it works now
- **Tasks:**
  1. Learn 10 words
  2. Simple reaction time (12 trials after 3 practice)
  3. Symbol–digit coding (90 seconds)
  4. Alternating trail: 1-A-2-B through F, 12 circles
  5. Delayed recall
- **Context questions** cover sleep, illness, alcohol or a new medication, and interruptions. With the assistant on, they're asked in conversation instead of on a form. Answers that signal an off day leave that session out of the baseline.
- **Baseline:**
  - The first valid session is practice. The next two form the baseline.
  - A result is flagged "lower than usual" when it falls below the baseline mean by more than max(1.5 SD, a minimum set for each task).
  - One low result gives a "retest another day" message. Several low results, or the same task low twice in a row, suggest talking to a doctor.
- **Storage:** everything is kept in the browser's `localStorage` on the person's device. People can back up and restore by copying and pasting. Nothing is sent to a server unless the assistant is turned on.
- **Assistant (PR #1):**
  - Runs an open-ended conversation before the tasks, then calls a tool, `begin_tasks`, that records what the person said in their own words.
  - Adds "Ask a question" on each task screen and "Ask about these results" on the results screen.
  - Calls a `pause_for_safety` tool when needed, and the page runs its own keyword check as a backstop.
  - Can read instructions aloud and lets the person say their recall words instead of typing.

## Decision log
| Date | Decision |
|---|---|
| 2026-11-07 | Present it as screening and tracking against the person's own baseline, never as detection or diagnosis. |
| 2026-11-07 | Use original tasks based on established methods, not licensed tests such as the MoCA or MMSE. |
| 2026-11-07 | Keep data on the device only, with no accounts. |
| 2026-11-07 | Host on GitHub Pages. Self-host the fonts and set a Content-Security-Policy. |
| 2026-11-07 | Monetization explored and set aside for the demo. Ruled out: ads, selling data, and selling to insurers or employers. Plausible later: grants, licensing to senior-serving organizations, a paid tier. |
| 2026-11-11 | Add an open-ended voice assistant that asks for the person's own view of how they're doing and never diagnoses. Demo only. Cloud AI is acceptable with disclosure. |
| 2026-11-29 | Reviewed the scientific basis of the tasks and settled on the "agent as technician" design (see `04-agent-design`). Created this project to keep Mindline separate from acquisition work. |

## Backlog (proposed priority)
1. **Prove PR #1 works.** Test it against the live API and with real speech in Chrome and Safari, then merge.
2. **Agent as technician** (`04-agent-design`):
   - Practice rounds with scripted re-explanations
   - Check-ins between tasks and offers of a break
   - An observation log and a testing-conditions note
   - Memory across visits, with consent
3. **Category fluency** (name animals for 60 seconds), spoken and scored live from the transcript.
4. **Questions for a family member or friend** about changes they've noticed, written as original items.
5. **A short mood check** using public-domain items. Confirm the licensing first (PHQ-2, GDS-15).
6. **Word task improvements:** three learning trials and a recognition trial.
7. **Trails Part A** (numbers only), so the switching cost can be computed as B minus A.
8. **Replace simple reaction time** with choice reaction time or a Flanker task.
9. **Replace the 1.5 SD rule** with a reliable change index.
10. **Lower-latency voice** (speech-to-speech) for spoken tasks such as digit span.

## Open questions
- Who sees the demo, and in what setting: in person or remote?
- Should cross-session memory of conversations be kept? If so, where, and how does the person consent?
- Which voice stack should it use: browser Web Speech with Claude as now, or a speech-to-speech model?
- Will we ever pursue validation, for example with a university partner? That would decide how much rigor the backlog items need now.
