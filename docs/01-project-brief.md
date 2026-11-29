# Mindline project brief

*Last updated 2026-11-29*

## What it is
Mindline is a 10-minute, self-administered cognitive check-in that runs in a web browser. A person repeats it about once a month. Each result is compared only with that person's earlier results, so the app can show whether memory, attention and speed are steady or drifting from their usual range.

An optional voice assistant built on Claude talks with the person before the tasks, answers questions during them, and helps explain the results screen.

## Audience and status
- **Purpose:** an **agent-design showcase**. It shows that an AI agent can make cognitive testing warmer and more human while staying within limits enforced in code: no diagnosis, no judgment, and tests given the same way every time. The tests are the vehicle; the agent is the subject (decided 2026-11-29).
- **Audience:** invited people using it remotely on the web, plus live presentations. It is not open to the public.
- **Status:** working prototype. `main` has the five-task check-in and the voice assistant (#1), plus the project docs (#2). The assistant has been tested only against a simulated API stream, not yet against the live API or with real speech.
- **Next:** the plan in `05-architecture.md`: stabilize, then restructure to Vite and TypeScript, then the technician agent.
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
| 2026-11-29 | The main purpose is an agent-design showcase. Success means the limits are visibly enforced and evaluations show zero guardrail violations, not clinical validity. |
| 2026-11-29 | Remote web use by invited people. This requires the server-side proxy, invite codes, spending limits and a first run that needs no help. |
| 2026-11-29 | Move to Vite and TypeScript (no UI framework) with CI. Proposed: host app and proxy as one Cloudflare Worker (see `05-architecture`). |
| 2026-11-29 | Voice quality undecided. Speech goes behind a swappable adapter, and a phase 0 comparison decides. |

## Backlog (proposed priority; phases in `05-architecture.md`)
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
- Feedback from remote sessions without analytics: an opt-in transcript share, or a plain feedback form? (See `05-architecture`.)
- Final domain, which must be chosen before the first invitee because browser storage is tied to it.
- Should cross-session memory of conversations be kept? If so, where, and how does the person consent?
- Which voice stack should it use: browser Web Speech with Claude as now, or a speech-to-speech model?
- Will we ever pursue validation, for example with a university partner? That would decide how much rigor the backlog items need now.
