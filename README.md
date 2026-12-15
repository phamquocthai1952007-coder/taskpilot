# TaskPilot

**A personal work assistant that sorts notifications, tracks tasks, and proposes a schedule.**

TaskPilot is an early-stage project exploring how an agent can turn scattered work messages into a clear, reviewable plan. The first demo is intentionally simulated: it uses sample messages and tasks, not anyone's real email, Zalo account, calendar, or spreadsheet.

## What TaskPilot is intended to do

- Separate actionable work messages from spam and one-time codes.
- Extract the sender, task, deadline, and missing details.
- Prioritize by deadline and impact if delayed.
- Detect schedule conflicts and propose a plan.
- Ask the user to review consequential actions before anything is sent or changed.

## Current status

This repository is a project scaffold and static concept page. It does **not** yet connect to email, Zalo, Google Calendar, or Excel/Google Sheets, and it does not run an Open Agentic Web runtime. Do not use it with real personal or workplace data.

## Project files

- `site/index.html` — static concept page with sample data.
- `docs/PRODUCT.md` — initial product scope and demo plan.

## Run locally

Open `site/index.html` in a modern browser. No build step or dependencies are needed for this static prototype.

## Planned build sequence

1. Build a browser demo with fictional messages, task extraction, priority labels, conflict warnings, and a review screen.
2. Add the Open Agentic Web manifest, published agent-network JSON, and browser runtime required by the challenge specification.
3. Validate the published artifacts and demonstrate user-controlled agent calls and confirmations.
4. Deploy a public HTTPS demo and prepare the Devpost description, screenshots, and a short demonstration video.

## Built with

- HTML and CSS for the current static concept page.
- Hermes Agent for early workflow and behavior exploration.
- ChatGPT assistance for project planning and writing.

The browser agent runtime and real service integrations are future work, not current capabilities.

## Privacy and safety

Never commit OAuth client-secret JSON files, access tokens, API keys, real messages, or personal calendar data. The repository ignores common secret-file patterns, but review every file before publishing.

## Competition

This project is being prepared for the [Open Agentic Web Challenge](https://cognizant-agenticweb.devpost.com/). The submission must meet the official requirements and the published Open Agentic Web specification; this scaffold alone is not a conforming submission.
