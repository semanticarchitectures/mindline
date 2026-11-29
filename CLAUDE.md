# Mindline: guide for coding sessions

Mindline is a **demo** of a browser-based cognitive check-in that compares each result with the person's own baseline. It has an optional Claude voice assistant. It isn't public, isn't a medical device and isn't validated.

Read `docs/01-project-brief.md`, `docs/02-guardrails.md`, `docs/03-test-battery.md` and `docs/04-agent-design.md` before making non-trivial changes.

## Layout
- `index.html`: the whole app (views, tasks, scoring, baseline logic, storage), with an inline style and script
- `assistant.js`: the voice assistant (Web Speech, streamed Messages API, prompts, tools, safety path)
- `worker/`: the optional Cloudflare Worker proxy (the key stays server-side; the page sends a passcode)
- `fonts/`: self-hosted fonts and their open-font licenses

## Rules
- Never add diagnostic language, an AI judgment of the person, or a mid-session reaction to scores. The agent reacts to process only (see the guardrails doc).
- Don't change task instructions, timing, stimuli or scoring without recording it in the decision log. Changes break comparability with existing baselines.
- Keep the Content-Security-Policy tight, and update the About page privacy text whenever network behavior changes.
- No analytics or third-party scripts. Never commit API keys.
- Only original task content. No copyrighted instruments.
- Work on a branch and open a pull request. End commit messages with the attribution lines the session provides.

## Checks before a pull request
- Syntax-check the inline script and `assistant.js` with `node --check`.
- Run it locally with `python3 -m http.server` and go through home → check-in → results → trends at about 390 px and at desktop width, in both light and dark themes.
- For assistant changes, mock the streaming endpoint with Playwright (`page.route`) and cover the interview, the tool handoff and the safety pause.
