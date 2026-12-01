# Agile Simulator — Corporate Banking

An interactive simulator that lets scaled-agile teams in a corporate bank practise the framework on realistic client scenarios. Participants pick their portfolio, level and role, then steer a scenario through each agile event, questionnaire style, and see how every decision moves **Client Value**, **Flow & Predictability**, **Risk & Compliance** and **Team Health**.

## Run it

No build step and no dependencies.

- Open `index.html` in a browser, or
- serve the folder (`python3 -m http.server`) or publish it with any static host such as GitHub Pages.

## What is in the box

| Area | Details |
|---|---|
| Portfolios | Payments, Liquidity Management, FX, Trade & Working Capital, Digital Channels, Data, Commercial Issuing, Digital Assets |
| Work breakdown | Team, Team of Teams (ART), Value Stream (Solution Train), Portfolio, ExCo |
| Roles | 22 roles, filtered by level — Scrum Master, Product Owner, RTE, Product Manager, Epic Owner, Executive Sponsor and more |
| Events | 15 events across a Planning Interval, from Strategy & OKR Alignment through PI Planning, team events, System and Solution Demos to Inspect & Adapt |
| Scenarios | Fictional client scenarios for every portfolio (two for Digital Assets), plus a shared question bank (211 questions in total; each scenario has 13 of its own and each role has 3 of its own), plus 89 deep-dive questions and 16 risk & compliance questions |
| Debrief | Overall score, the four measures, a printable plan and decision log, and retrospective prompts |

Each participant meets only the events their level attends. On the mission briefing they choose a run length: Short (about 10 decisions), Standard (about 16) or Full (every question). Shorter runs sample evenly across events and differ each time; admins set the default under *Settings & data*. Questions can be single choice, multi-select or free text (captured in the plan).

## Deep dives

Besides missions, **Learn a role, event or topic** on the home page offers a deep dive into any single role or event, with no mission or client. Each card opens a short explanation and then a set of practice decisions: five per role and four to seven per event. Admins can mark a question "Deep dives only" in the question editor.

### Risk & compliance topics

Sixteen decision questions for the **Risk & Compliance Partner** and the **Chief Risk Officer** cover four themes: new product approval, regulatory change impact, risk appetite and financial crime. They appear in missions and role deep dives for those two roles, and anyone can practise a theme from the **Topics** tab of the deep-dive hub. The question editor has a "Deep-dive topic" field for tagging further questions.

## Admin module

Open **Admin** in the header. The default PIN is `agile`; change it under *Settings & data*.

Admins can add, edit, reorder and delete portfolios, scenarios, questions (with answer options, per-measure impact and feedback), roles, levels and events.

**Sharing changes.** Edits are saved in the admin's browser only. To roll them out to everyone:

1. *Settings & data → Export configuration*.
2. Save the file as `config.json` next to `index.html` on your host. The simulator loads it automatically for all users.

Alternatively, other users can import the file on their own device.

The PIN deters casual edits. It is not a security control: the app has no server, so anyone with the files can read the content.

## Structure

```
index.html        page shell
css/styles.css    styling, light and dark themes, print layout
js/data.js        default content (portfolios, roles, events, scenarios, questions)
js/data-scenarios.js  ten further scenario-specific questions per scenario
js/data-roles.js  three role-specific questions for each role
js/data-learn.js  deep-dive questions for learning a role or an event
js/data-risk.js   risk & compliance topics and their questions
js/graphics.js    SVG icons and event-room illustrations
js/briefing.js    mission-briefing sound, voice read-out and typewriter text
js/app.js         simulation flow, scoring, debrief and admin module
```

Terminology follows common scaled-agile practice. This is an independent learning aid; clients and scenarios are fictional.
