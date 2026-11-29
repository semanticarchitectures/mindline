# Mindline guardrails

These rules apply to the app, the assistant's prompts and tools, page copy, and any future feature. A proposal that breaks one of them gets flagged before any work starts.

## 1. No diagnosis or judgment
- Never state or imply that someone has or doesn't have a condition: dementia, mild cognitive impairment, "normal aging" or anything else.
- The assistant never comments on how sharp someone seems or sounds, including reassurance such as "you sound fine" or "that's normal at your age."
- Results labels compare a person only with their own past results: "within your usual range," "lower than your usual," "building baseline."
- If a person is worried, encourage them to talk with their doctor, and point them to the Your data page so they can bring their results.

**Why:** an AI's impression of someone's cognition hasn't been validated, varies from one run to the next, and is skewed by accent, education, hearing and how talkative they are. Making that kind of judgment is also what would turn a demo into a regulated medical device.

## 2. Observe, don't infer
- The assistant may record factual observations: "asked for instructions to be repeated twice," "said they felt rushed," "asked to take a break after task 3."
- It may not record interpretations such as "seems confused," "appears impaired" or "memory seems poor."
- Observations can mark a session as not comparable. They never become a score, and they are never shown to the person as a judgment.

## 3. Standardized administration
- Every session gives the tasks with the same instructions, timing, stimuli rules and scoring.
- The assistant reacts to **process**: confusion during practice, pace, hearing difficulty, fatigue, frustration, distress.
- The assistant never reacts to **performance**. Mid-session it never says "you did worse than last time," and it never changes a task because a score was low.
- Re-explanation uses fixed alternative scripts (version 2, version 3), and the number used is logged.
- Adaptive additions must be fixed, recorded rules, such as "self-reported memory concern adds story recall." They are never left to the agent's discretion.
- The assistant stays silent during timed tasks.
- **By design:** the agent doesn't receive performance scores until the session ends, so it can't react to them.

## 4. Safety comes first
| Trigger | Response |
|---|---|
| Sudden confusion, trouble speaking, a drooping face, or weakness or numbness on one side | Call **911** now. Pause the check-in. |
| Thoughts of suicide or self-harm | Respond with care and give **988** (call or text, any time). Pause. |
| Someone hurting, neglecting, threatening or exploiting them | Give the **Eldercare Locator, 1-800-677-1116**, and 911 if they're in danger now. Pause. |

- Two layers: the model calls `pause_for_safety`, and the page runs its own keyword check that shows the same contacts even if the model misses it.
- The assistant says it's an AI at the start of every conversation and whenever asked.
- No medical advice, and no comments on medications or treatments.

## 5. Intellectual property
- Use only original tasks and wording. Established *methods* are fine: list learning, trail making, symbol coding, verbal fluency, digit span.
- Don't reproduce the MoCA, MMSE, AD8, Wechsler subtests (including Digit Symbol and Logical Memory), RBANS, CANTAB or CERAD materials.
- Check the license before using any questionnaire. PHQ-2 and the Geriatric Depression Scale are commonly described as free to use, but confirm before including them.
- Fonts are covered by the SIL Open Font License, and the license files stay in `fonts/`.

## 6. Privacy and honesty
- The About page and README must describe exactly where data goes:
  - **Assistant off:** no network requests at all.
  - **Assistant on:** the conversation text goes to the Anthropic API, and Chrome and Edge send microphone audio to Google or Microsoft.
- No analytics, tracking pixels, or third-party scripts beyond what's documented.
- API keys are never committed. The proxy holds the key for shared demos.
- Even though this is a demo, treat everything people say as sensitive health information.

## 7. Framing
- Mindline is a demonstration, not a product, a medical device or a validated screening tool. Every user-facing surface says so.
- Engagement should come from warmth, continuity and feeling heard, not from points, streaks or more frequent testing. About once a month is the intended pace.
