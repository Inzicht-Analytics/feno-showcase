# Feno — season records, forecasts and export planning for fig and pomegranate growers

**Product owner:** Belinda Kennedy · [Portfolio](https://inzicht-analytics.github.io/) · [LinkedIn](https://www.linkedin.com/in/belinda-kennedy-analyst/)

Feno helps fig and pomegranate growers in the Western Cape record their season, see what is coming, and plan the harvest with their exporter. It has three modules:

| Module | Who it is for | What it does |
| --- | --- | --- |
| **Feno Diary** | Growers and farm workers | Log growth stages, sprays, fertiliser, irrigation, pruning, orchard work, pollination, pest counts, lab results and harvests per block, offline in the orchard, in English and Afrikaans |
| **Feno Forecasting** | Growers | Turns the diary and each farm's weather into heat units and a harvest forecast per block: how much, when, and which weeks, with the reasons in plain words |
| **Feno Ops** | Export companies | Shows the farms that chose to share, with the forecast, totals per variety and week, so buyers and shipping are ready before picking |

I found the problem, wrote the requirements, own the backlog and ship it, with Claude as my daily build partner. The code is private because it runs a live pilot with real farms; this page shows how the product is run.

| | |
| --- | --- |
| Status | Pilot with growers and a first exporter, Western Cape |
| Backlog | 171 issues closed, 82 open, with dated milestones (29 December 2026) |
| Delivery | 261 pull requests merged, 126 database migrations (29 December 2026) |
| Quality | 1,772 unit tests, 1,407 browser tests and 95 database rule suites, run on every change |
| Design | A brand library with design tokens, 21 growth-stage drawings and a Figma mirror: [Feno Design](https://github.com/Inzicht-Analytics/feno-design) |

<p>
  <img src="screenshots/phone-light-home.png" width="200" alt="Home: weather, heat units and things to watch">
  <img src="screenshots/phone-light-log-stage.png" width="200" alt="Logging a growth stage, with drawings of each stage">
  <img src="screenshots/phone-light-timeline.png" width="200" alt="Timeline of a season's entries">
  <img src="screenshots/phone-light-history.png" width="200" alt="Change history with restore">
</p>

<sub>Screenshots use made-up test data.</sub>

## The three modules

```mermaid
flowchart LR
  D["Feno Diary<br/>what growers log"] --> F["Feno Forecasting<br/>what is coming"]
  W["Weather for every farm<br/>automatic"] --> F
  F -- "only what the owner shares" --> O["Feno Ops<br/>exporter planning"]
```

### Feno Diary

The record growers own. Every entry saves on the phone first and sends exactly once when signal returns. Entries can be corrected, every change is kept in a history owners can restore from, and the whole record downloads as Excel or CSV.

Beside the diary, **Feno Facts** is a shared library of fig and pomegranate know-how: growers and exporter staff post facts, questions and answers, with photos and sources.

### Feno Forecasting

Growers never type weather. Feno fetches it for every farm and adds up **heat units** (growing degree days) from 1 July, shown beside each stage and against last season on the same day.

From that, Feno forecasts each block's harvest:

- **How much:** last season's kilograms, adjusted by the latest quick *harvest check* (much less to much more), or fruit per tree × trees × fruit weight when counted.
- **When:** last season's first pick, moved by how far ahead or behind this season is, by matching stages or heat units.
- **Which weeks:** last season's harvest curve from that first pick.

The grower sees a likely range, the reasons in plain words and what changed since last week, and confirms the forecast as their own estimate in one tap. *Things to watch* on Home turns the weather forecast and the diary into reminders, never spray advice.

**Next:** stage forecasts from heat units, and a first pest alert from degree-day models.

### Feno Ops

The exporter's side, laptop first. Staff see only farms whose owners share with them, only the shared crop, and never personal details. They get the season forecast as a chart and table, totals per variety, week-by-week volumes against what was picked, a per-farm view with the forecast's reasons, and a CSV for the freight forwarder. Feno's forecast shows straight away, labelled, until the grower's own estimate replaces it.

## The problem

Figs and pomegranates are "lesser-known" crops in South Africa. There is no shared recipe for feeding, irrigating, pruning or spraying them, so growers rely on chemical sales reps for advice. I interviewed fig growers in Porterville and Piket-Bo-Berg. They lacked season data for their own location, wanted to capture it stage by stage, and several said they would pay for a tool that did it.

## What I own

- **Discovery:** grower interviews, sponsor meetings, and the problem statement above.
- **Requirements:** user stories with acceptance criteria, the data model, and the growth-stage list (BBCH scale).
- **Backlog and roadmap:** GitHub Issues and Projects, labelled as feature, enhancement, defect, tech debt, security and stability, with dated milestones.
- **Privacy and governance:** POPIA consent, the privacy policy in English and Afrikaans, and a data agreement for each exporter before any grower shares.
- **Adoption:** a pilot welcome guide in both languages and a guided install step, after growers told me they did not know apps could be installed from a browser.

## Feedback in, decisions out

Pilot feedback goes into the backlog as a problem statement, and comes back to growers as a decision with a reason.

| What growers or the exporter said | What I decided |
| --- | --- |
| They didn't know an app could be installed from Chrome | A guided install step on first run, per phone and browser |
| They wanted to know who can see their farm | Farm → People lists everyone who can see the records; other growers only ever see area averages from 3+ farms with 3+ owners |
| Pollination doesn't fit a growth stage | Logged as an activity with phases, not a stage |
| The exporter needs volumes before harvest | Feno Forecasting: a harvest forecast from the diary, labelled as Feno's until the grower confirms it |
| Growers must stay in control of what is shared | Each kind of record is its own tick, all off until the owner ticks it |
| The Log menu was hard to scan in the orchard | Two drawers, *Pre-harvest* and *Harvest*, the right one opens first for the time of year |

## How it looks

Feno got its own look in November 2026, before the first picks: a brand library I specified and chose from three directions, in one line *a field notebook with Headspace polish*. Every colour, type size, spacing step and motion lives in one tokens file that the app, the tests and a Figma file all read; the build fails when a text pair drops below its contrast floor in either theme. The 21 growth-stage drawings are drawn in code, so they work in light and dark and in both languages. The brand book, tokens, spec and screens are public at [Feno Design](https://github.com/Inzicht-Analytics/feno-design).

<p>
  <img src="screenshots/design-stages-light.png" width="200" alt="The 21 growth-stage drawings in light mode">
  <img src="screenshots/design-home-dark.png" width="200" alt="Home in dark mode">
  <img src="screenshots/design-colours-light.png" width="200" alt="The palette with its contrast ratios">
</p>

## How it is built

```mermaid
flowchart LR
  subgraph Phone["Grower's phone or exporter's laptop"]
    PWA["Feno app<br/>React + TypeScript"]
    Outbox[("Offline outbox<br/>entries and photos")]
    PWA --- Outbox
  end
  subgraph Supabase["Supabase"]
    Auth["Sign-in<br/>invite-only pilot"]
    DB[("Postgres<br/>row-level security")]
    Files[("Photo and file storage")]
  end
  Vercel["Vercel hosting"]
  Weather["Open-Meteo weather"]
  Sentry["Sentry errors<br/>no personal data"]
  Amp["Amplitude usage<br/>after consent"]
  CI["GitHub Actions<br/>tests, backups"]

  Vercel --> PWA
  PWA --> Auth
  PWA --> DB
  PWA --> Files
  PWA --> Weather
  DB --> Weather
  PWA --> Sentry
  PWA --> Amp
  CI --> DB
```

Three rules shape every change:

1. **The grower owns the record.** They can export everything as Excel or CSV, and delete a farm or account at any time.
2. **The diary works offline first.** Entries save on the phone and send exactly once when signal returns.
3. **Feno shows evidence, never advice.** It reminds and compares; it never recommends a spray.

Privacy lives in the database, not only the screens: every table has row-level security, exporters only read what the owner shares, and every change is kept in a history that owners can restore from.

## How I work with AI

- **Claude as build partner.** I write the requirements, rules and acceptance criteria; Claude writes code against them; the tests decide what ships.
- **Written rules for the AI.** A project rulebook sets the standards every change must meet: plain language, privacy and tests.
- **Connected tools.** Through MCP connectors I check deploys, errors, data and usage in Vercel, Supabase, Sentry and Amplitude from one conversation.
- **Custom skills.** I designed 10 Claude skills, including a product-manager partner and a full-stack developer, that I use every week.

## Roadmap

| Milestone | Due |
| --- | --- |
| Ready for pilot | 13 Nov 2026 |
| Feno Ops | 30 Nov 2026 |
| Pilot | 18 Dec 2026 |
| Passport v1 | 4 Jan 2027 |
| Launch | 26 Jan 2027 |
| 2027 harvest | 28 May 2027 |
| 2027/28 season ready | 31 Aug 2027 |
| Beyond 2027/28 | 30 Jun 2028 |

Next up in Feno Forecasting: stage forecasts and a first pest alert.

---

Happy to walk through the product, backlog or code in an interview: belinda.innovate@gmail.com
