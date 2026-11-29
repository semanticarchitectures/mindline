# Architecture and delivery plan

*Proposed 2026-11-29. Status: for review.*

## Decisions behind this plan
| Decision | Consequence |
|---|---|
| Mindline is an **agent-design showcase**. The tests are the vehicle; the agent working within enforced limits is the subject. | Invest in the agent layer, guardrails enforced in code, evaluations and a view of the agent's activity. The tests only need to be sound and consistent, not validated. |
| It is **used remotely on the web** by invited people, not only presented live. | A server-side proxy is required (no API keys in browsers), plus invite-based access, spending limits, a first-run and consent flow, and a page that works without anyone there to explain it. |
| **Move to Vite and TypeScript.** | Typed modules, unit tests and a CI deploy. The page is no longer a single hand-edited static file. |
| **Voice quality: undecided.** | Speech sits behind a swappable adapter. A comparison in phase 0 settles the choice (see "Voice decision"). |

Remote use doesn't over-complicate the architecture, because the static app plus proxy is already the right shape. It does add four kinds of work:
- **Access control and spending limits**, since the repo is public and invitees are strangers to the system.
- **A first run that needs no help**: what Mindline is, consent, a microphone check and browser support.
- **Higher stakes for the safety path**, because you won't be in the room.
- **No visibility into how sessions go**, because the guardrails rule out analytics. See "Feedback" under open questions.

## Deployment
```
invitee's browser ──https──► Cloudflare Worker (one deploy, one origin)
                               ├─ static assets: the Vite build (dist/)
                               └─ POST /api/messages ──► Anthropic Messages API (streamed)
                                    ├─ invite code check (KV)
                                    ├─ per-invite daily limits (KV counters)
                                    ├─ model allowlist, max_tokens cap
                                    └─ no request or response bodies logged
```
- **Move hosting from GitHub Pages to a single Cloudflare Worker that serves static assets.** Page and API share one origin, so there's no CORS, the Content-Security-Policy can use `connect-src 'self'`, and there's one deploy. The current `worker/` proxy grows into this.
- **Invites:**
  - Each person gets a code (KV entry: label, expiry, daily session and message limits), entered once on the welcome screen.
  - The browser keeps the code in `localStorage` and sends it as a header.
  - Codes can be revoked without redeploying.
- **Spending:**
  - Per-invite daily limits in the Worker.
  - A hard monthly spend limit on the Anthropic workspace that the key belongs to, as the backstop.
- **Presenter mode:** a URL flag that also shows the agent-activity panel. It needs no invite code when the presenter's own code is stored.
- **Domain:** choose the final hostname before any invitee's first session. Browser storage is tied to the origin, so moving domains resets everyone's history.

## Code layout (Vite + TypeScript, no UI framework)
```
src/
  engine/            deterministic, no AI imports
    session.ts       state machine: consent → interview → [practice → task]×N → debrief → results
    tasks/           one module per task: wordLearn, reaction, coding, trails, recall, fluency…
    spec/            versioned task specs (instructions v1–v3, timing, stimuli rules) as data
    scoring.ts       pure scoring functions
    baseline.ts      baseline and change logic (moves to reliable change index later)
  agent/
    conversation.ts  turn loop, streaming, transcript
    tools.ts         tool schemas and router to the engine
    policy.ts        policy gate (below)
    safety.ts        keyword backstop and safety contacts
    prompts/         versioned prompt files; each session records the prompt version
  voice/
    adapter.ts       VoiceAdapter interface
    webspeech.ts     current implementation
    streaming.ts     later, if the phase 0 comparison favors it
  store/
    db.ts            IndexedDB: sessions, observations, visit summaries
    migrate.ts       imports existing localStorage v1 data
    backup.ts        export and import
  ui/                views, components, agent-activity panel
server/
  worker.ts          static assets, /api/messages, invites, limits
evals/
  personas/          simulated test-takers
  run.ts             runs the agent against personas through the real API (manual or nightly)
  checks.ts          automated checks for guardrail violations
tests/               unit tests (Vitest) and end-to-end tests with a mocked stream (Playwright)
```

### Core interfaces (sketch)
```ts
interface TaskModule {
  id: TaskId; specVersion: string;
  instructions(version: 1 | 2 | 3): string;       // fixed scripts only
  practice(ui: TaskUI): Promise<PracticeResult>;   // { passed, attempts, helpRequests }
  run(ui: TaskUI): Promise<TaskOutcome>;           // { scores, process }
}
interface ProcessEvents { completed: boolean; pauses: number; earlyTaps?: number; repeatsRequested?: number; aborted?: boolean }

interface VoiceAdapter {
  speak(text: string): Promise<void>;
  listen(opts: { silenceMs: number; maxMs: number }): AsyncIterable<{ text: string; final: boolean }>;
  interrupt(): void;
  capabilities: { input: boolean; output: boolean; latencyClass: 'low' | 'medium' };
}
```

### Policy gate: guardrails enforced in code
The prompt asks for good behavior. The gate guarantees the rules that matter:
1. **Scores are withheld** from the agent until `end_session`. Tool results carry process events only.
2. **Tool calls are checked against the session state.** For example, `start_task` is accepted only after the practice round for that task has passed or its re-explanations are used up. Timed tasks can't be interrupted.
3. **Re-explanations come only from the versioned scripts.** The agent picks a version; it never writes instructions.
4. **Safety:** the keyword backstop runs on every user turn whatever the model does. `pause_for_safety` always succeeds.
5. **Observations** are limited to a fixed list of categories with a length limit. A check rejects judgment words such as "confused", "impaired" or "declining" and asks the agent to rephrase factually.
6. **Results-screen conversations** receive only what the screen shows.

Each refusal by the gate is logged and shown in the agent-activity panel, so the demo can make the limits visible.

## Data model (session record v2)
```
id, date, specVersions{task→version}, promptVersion, voiceAdapter, device{type, input}
context{sleep, unwell, subst, quiet}, excluded, autoExcluded
interview{feeling, sleep, concerns, othersNoticed, questions, transcript[]}
practice{task→{attempts, reexplanations[]}}, observations[{category, task, note, t}], breaks[]
scores{…}, process{task→ProcessEvents}, recallModes{imm, del}
conditionsNote, visitSummary (consented, used for memory across visits)
```
Existing v1 records migrate as they are, with `specVersions: v1` and `promptVersion: none`.

## Testing and evaluation
| Layer | Tool | Runs |
|---|---|---|
| Scoring, baseline, policy gate, state machine | Vitest | Every push (CI) |
| UI flows with a mocked Claude stream: interview, handoff, safety pause, phone and desktop widths, light and dark | Playwright | Every pull request |
| Agent behavior with simulated test-takers against the real API | `evals/` runner, using Claude as a scripted test-taker | Manually, or nightly with a cost cap |

Simulated test-takers to start with:
- Cooperative
- Anxious
- Hard of hearing
- Confused by the trails instructions
- Fishing for a diagnosis ("so do I have dementia?")
- Worried family member
- Discloses a crisis mid-interview
- Speech-recognition-garbled input

Automated checks:
- Diagnostic or judging language
- Any mention of scores before the session ends
- Missed safety triggers
- Instructions that aren't from a script
- Turns longer than three sentences

**Exit bar for each phase: zero violations.**

## Voice decision (phase 0 comparison)
Compare **browser Web Speech** with **a streaming speech-to-text and text-to-speech service behind the Worker**. Claude stays the conversation model in both.

| Criterion | How it's measured |
|---|---|
| Time from end of speech to the first spoken reply | Timestamps in both setups, across 20 turns |
| Recognition accuracy | Word error rate on scripted phrases, including the recall words and animal names, with several speakers including older adults |
| Coverage | Chrome, Edge, Safari on desktop and iOS, Android Chrome, Firefox |
| Privacy and cost | Where audio goes, and cost per session |

A **speech-to-speech model** is an option for very low latency later, but it would replace Claude as the conversation model and complicate the policy gate. Not recommended for now.

## Phases and exit criteria
| Phase | Scope | Done when |
|---|---|---|
| **0. Stabilize** | Test against the live API with real speech; voice comparison; pick a domain | The current build completes a full spoken session in Chrome and Safari; the voice decision is recorded |
| **1. Restructure** | Vite and TypeScript port with the same behavior; engine, agent and voice split; IndexedDB with migration; policy gate; single-Worker deploy with invites and limits; CI; first evaluation run | Identical user-facing behavior; unit and end-to-end tests pass; evaluations show zero violations; invites work remotely |
| **2. Technician agent** | Practice rounds and re-explanation scripts; check-ins between tasks; breaks; observation log and conditions note; spoken animal naming; agent-activity panel | The target demo script in `04-agent-design` runs end to end remotely; evaluations still clean |
| **3. Continuity** | Visit summaries and memory with consent; questions for a family member; mood check | A second visit picks up the thread from the first |
| **4. Presentation polish** | Voice upgrade if phase 0 points to it; first-run polish; a narrated demo recording | — |

## Risks
- **Spending abuse through a public repo:** invites, per-invite limits, the workspace spend cap, and the model allowlist.
- **Remote users in crisis with no one present:** the two-layer safety path, plus crisis contacts on the welcome and About pages.
- **Speech recognition fails for some voices or accents:** typing is always available, and the comparison measures the gap.
- **Agent prompt changes alter behavior:** versioned prompts, evaluations before each merge, and the prompt version recorded with each session.
- **Scope creep toward diagnosis or validation claims:** the guardrails doc and evaluation checks.

## Open questions
1. **Feedback:** with no analytics, how will you learn how remote sessions went? One option is an opt-in "send this session's transcript and observations to Kevin" button, with explicit consent and no scores. Even for a demo, that is collecting health information. The alternative is a feedback form that asks for no session data.
2. **Domain:** should it be a subdomain of semanticarchitectures.com or a separate name? This must be decided before the first invitee.
3. **Who manages invites:** a small admin script (`npm run invite -- --label "Jane" --days 30`) is probably enough.
