# Agent design: the assistant as test technician

*Concept agreed 2026-11-29. Not yet built beyond PR #1.*

## Goal
Make the check-in feel like sitting with a good test technician rather than filling in a form. The technician is warm and responsive, gives the test the same way every time, and comes to know the person over repeated visits.

The guiding rule: **react to how the person is taking the test, never to how well they're doing.**

## What a technician does, and the agent's version
| Technician behavior | Agent version |
|---|---|
| Builds rapport and lowers anxiety, which affects scores | An opening conversation (built in PR #1) and short check-ins between tasks: "That one's done. How was it?" |
| Uses practice items, corrects mistakes on practice only, re-explains when needed | A scripted practice round before each task. If the person fails it, the agent uses fixed re-explanation version 2, then version 3, and logs how many were needed. |
| Gives spoken tests and scores them live | The agent runs voice tasks such as fluency, story recall and digit span. The controller scores them from the transcript. |
| Watches for fatigue, frustration, distress or poor hearing, and offers breaks | Uses process signals between tasks. Can offer a break, slow down, or check that the person can hear. |
| Gives neutral encouragement and never reveals scores mid-session | "Lots of people find this one tricky." Scores appear only at the end. |
| Writes behavioral observations | Logs factual observations, which build a testing-conditions note that can mark a session as not comparable. |
| Knows the person across visits | With consent, recalls summaries of earlier conversations: "Last time you mentioned you weren't sleeping well…" |
| Debriefs at the end | Asks how it felt, answers questions, mentions when the next check-in is due. |

## Example
> *(Trails practice: three wrong taps, then a long pause)*
> **Agent:** Let me explain that one a different way. You go back and forth: a number, then a letter. So 1, then A, then 2, then B. Want to try the practice once more?
> *(Passes practice and completes the task.)*
> **Agent:** Nicely done getting through that. Before the next one, how are you holding up? We can take a short break if you'd like.
>
> Logged: `instructions_repeated: trails, version 2`

## Architecture
- **The test controller stays in charge.** It's a deterministic state machine that owns task order, timing, stimuli and scoring. The agent drives it only through tools, and it can't skip, change or interrupt timed tasks.
- **The agent doesn't see performance scores until the session ends.** It gets process events only, which enforces the "react to process" rule by design.
- **The agent is silent during timed tasks.** Speech recognition is off while they run.

### Proposed tools
| Tool | Purpose | Returns to the agent |
|---|---|---|
| `begin_tasks` | End the opening conversation and record what the person said (exists) | — |
| `pause_for_safety` | Stop the session and show emergency contacts (exists) | — |
| `start_practice(task)` | Run a task's practice round | Passed or not, attempts, help requests |
| `reexplain(task, version)` | Play fixed alternative instructions (version 2 or 3) | — |
| `start_task(task)` | Run the timed task | Completed or not, pauses, early taps, aborts. **No score.** |
| `run_voice_task(task)` | Administer fluency, story recall or digit span | Completed or not, how many times it was repeated. **No score.** |
| `offer_break()` / `resume()` | Pause between tasks | Break length |
| `log_observation(category, note)` | Record a factual observation. Categories: instructions_repeated, hearing, fatigue, distress, interruption, technical, other | — |
| `get_visit_history()` | Summaries of earlier conversations, with consent | Short summaries, no scores |
| `end_session(reason)` | Finish the session and release the scores for the results screen | — |

### Session record additions
- `observations[]`: category, task, note and time for each
- `practiceAttempts{}` and `reexplanations{}` for each task
- `breaks[]`
- `conditionsNote`: generated from observations only, in plain factual language
- `voiceTaskTranscripts{}`
- `assistantVersion`: the prompt and tool version, so sessions run under different agent versions can be told apart

## Voice
- The current setup is browser Web Speech plus streamed Claude replies. There's about 1–3 seconds of delay per turn, which is fine for conversation.
- Spoken tests that depend on timing, such as digit span, need lower latency. Options:
  - A speech-to-speech model
  - Prompts played locally from fixed audio, with the controller handling timing and the agent only listening to results
- Typing must always remain available, for people with hearing or speech difficulties.

## Demo script (target)
1. The opening conversation remembers last month's visit.
2. A practice round fails, and the agent handles it with re-explanation version 2.
3. Animal fluency is given by voice and scored live.
4. Frustration shows, and the agent offers a break.
5. Debrief, with the results screen and "Ask about these results."

## Out of scope (see 02-guardrails)
- An overall AI impression or score of how the person is doing
- Changing tasks based on performance mid-session
- Gamification such as points, streaks or daily testing
