<p align="center">
  <a href="https://smidu.dev"><img src="favicon.svg" alt="Smidu" width="88" height="88"></a>
</p>

<h1 align="center">From idea to working software.</h1>

<p align="center">
  <strong>Smidu</strong> · <a href="https://smidu.dev">smidu.dev</a> · smida /ˈsmiːda/ — Swedish, to forge
</p>

<p align="center">
  <a href="https://smidu.dev"><img src="readme-screenshot.png" alt="smidu.dev: From idea to working software." width="640"></a>
</p>

Describe what you want. Smidu plans it in milestones, writes the code, reviews it, runs the tests and merges it. You approve. Nothing else.

| 279 | 14 | 4 |
| :-: | :-: | :-: |
| pull requests merged by Smidu | stories built in one evening, 15 Nov | apps in the queue right now |

<sub>Read from Supervisor and GitHub at 4 Dec 2026, 14:30 Stockholm time, when this page was last published.</sub>

## Eight steps, two of them yours

Every story takes the same path. The machine does six steps. You approve the plan and decide when a milestone is done.

1. **Plan** · machine — The planner writes the stories for one milestone against the code as it is.
2. **Approve** · you — One decision approves the whole milestone.
3. **Develop** · machine — Claude Code writes the story in a sandbox with no network, on a local model or on Claude.
4. **Test** · machine — The app's own tests must pass before anyone looks at the code.
5. **Review** · machine — An independent reviewer that cannot write reads the code and the screenshots, and sends findings back.
6. **CI** · machine — The pull request waits for every required check on GitHub.
7. **Merge** · machine — Supervisor merges and marks the story Done.
8. **Check** · you — The finished milestone is tried in the running app.

## How we got here

Four months. Two systems that never shipped. One that does.

- **Hermes Autonomous Work System** · Jul 2026 — 23,539 lines, never connected to a real board.
- **AI Engineering Supervisor** · Aug–Sep 2026 — 130,678 lines, never left the lab.
- **Smidu** · Oct 2026 – now — Start over, small. One loop: a story becomes a pull request, a reviewer checks it, CI passes, it merges.

154,000 lines that never shipped · 41,000 that do. Smidu is built by Smidu, and its first app is smidu.dev: from idea to live in 27 hours.

## This repository

It holds only the published page, this README included, and every publish replaces it with a fresh build. Smidu itself is not open source: it runs privately on one machine for one owner. It is not a service you can sign up for — yet.
