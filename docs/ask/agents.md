---
title: Agents
sidebar_position: 5
---

# Agents

An agent is a standing question. You write instructions once, point the agent at
what it should read, and Fanar answers on a schedule or whenever you press
**Run now**, then sends the answer to Slack, email, a webhook or Microsoft Teams.

Think of it as an alert whose check is an AI: the same chat engine that answers
your questions in [chat](./chat.md) runs the instructions as you, under your data
access, and the same destinations alerts use carry the result.

Agents live under **Agents** in the top navigation. Anyone who can view queries can
create one.

## Creating an agent

Click **Create → Agent**, or **Agents → New Agent**. The page has two columns.

The left column is what the agent reads and does:

- **Name**, edited in place in the header.
- **Instructions**: what to look at and what to report back, in plain language.
  For example: *"Compare this week's revenue with last week's for every region and
  flag any drop over 10%."* The instructions are the question the chat engine
  answers, so everything that makes a chat question work well applies here too.
- **Sources**: the dashboards, web pages, documents and notes the agent reads
  before it answers. See [Sources](#sources).
- **Runs**: the history of past runs, once the agent has run.

The right column is when it runs and where the answer goes:

- **Schedule**: the same picker queries use. Leave it empty for an agent that runs
  on demand only.
- **Delivery**: the destinations that receive the answer, and the
  **Only send when something is flagged** option. See [Delivery](#delivery).
- **Settings**: the data source, the AI model and the on/off switch.

Save the agent before adding destinations.

## Sources

Sources are gathered right before each run and handed to the AI together with
your instructions. An agent with no sources still works: it answers from your
data the way chat does. Sources are for the context chat would not have, such as a
dashboard's current numbers or a page on the web.

| Source | What the agent gets |
|---|---|
| **Dashboard** | Every widget's name, description and SQL, plus up to 50 rows of its latest result, stamped with when the result was computed. Dashboard parameters use their defaults. |
| **URL** | The page's text, fetched fresh at each run. HTML is reduced to readable text, JSON is pretty-printed, CSV becomes a table. Public `http` and `https` pages only, up to 2 MB, 15 seconds. |
| **Document** | An AI Hub document from [Business context](./teaching-fanar/business-context.md), included in full. Administrators only. |
| **Note** | Text you type in, such as thresholds or definitions the instructions refer to. |

Each source is cut to a fixed size if it is too long, and the run record says so.
Nothing is dropped silently.

A source the agent cannot resolve fails the run: a deleted dashboard, a URL that
times out or returns something other than text. The owner is emailed and the run
shows the error.

### Dashboards and data access

A dashboard source reads widgets as the agent's owner, with the owner's data
access and AI settings. A widget is listed as restricted, without its SQL or rows,
when the owner cannot see its query or when the owner's groups do not allow the AI
to reuse saved queries on its data source.

Widgets on a data source where the owner has only row-level access are re-run as
the owner instead of read from the shared cache, so the agent sees the owner's rows
and nobody else's.

:::info
Dashboard sources read the widgets' latest results. They do not refresh the
queries first, so an agent is only as current as the queries' own schedules. Put
the queries on a schedule that finishes before the agent runs.
:::

### Web pages

Fetched content is treated as data. The agent reads it to answer your
instructions, but text on the page cannot change what the agent does: it runs
read-only SQL under your access and delivers only to the destinations you chose.

## Running

A scheduled agent runs when its schedule says so. **Run now** in the header runs
it immediately, and the run appears in the history with live progress while it
works. An agent never runs twice at once, so **Run now** while a scheduled run is
in progress is refused.

Switch **Status** to paused to stop both the schedule and manual runs without
deleting the agent.

Each run ends in one of three states:

| Status | Meaning |
|---|---|
| **Completed** | The agent answered. The answer went to the destinations, unless the agent only sends when flagged and nothing was. |
| **Blocked** | The agent needed to run SQL that requires approval, such as a statement the safety check flagged. Nobody is there to approve during a run, so it stops. Rewrite the instructions, or fix the widget's query. |
| **Failed** | A source could not be read or the answer failed. The error is on the run. |

Blocked and failed runs email the owner. Scheduled runs that do not complete back
off, so a broken agent does not retry every interval.

Expanding a run shows what the agent read, with the size and age of each source,
and the answer as it appears in chat, chart included. Fanar keeps the newest 50
runs of each agent.

## Delivery

Destinations are the ones configured for alerts, under **Settings → Alert
Destinations**. Agents can send to email, Slack, webhooks and Microsoft Teams; the
picker hides destination types that cannot carry an agent message.

Each message carries the agent's name as its subject, the answer, the list of
sources the agent read, and a link to the agent's page, where the chart and the
SQL are.

**Only send when something is flagged** turns an agent into a smart alert. After
each run an AI judge reads the instructions and the answer and decides whether the
answer reports something the instructions asked to be told about. Only then is the
message sent. The run is still recorded, marked *Nothing flagged, not sent*.

## Settings

- **Runs as** shows the owner. Every run executes as this user with their data
  access, row-level rules included. Only the owner and administrators can edit the
  agent or add destinations, since recipients receive the owner's unredacted
  answer.
- **Data source** pins the source the agent generates SQL against. **Automatic**
  lets Fanar pick, as chat does.
- **AI model** picks the model for the agent's runs, from the same list as the
  chat's model picker. **Default** uses the server's configured model.

## Who sees what

Everyone who can view queries sees the agents list and can open an agent. Only the
owner and administrators see the answers, the SQL and the real error text of its
runs. Other users see each run's outcome, when it ran and where it was delivered,
with a generic line in place of an error, since an error can quote data.

## Limits

- Agents run through the chat engine's routing, so instructions that need no data
  at all ("summarize this page") still go through it. Give the agent something to
  compute or compare and the answer is more reliable.
- Runs do not remember earlier runs. An agent cannot yet compare this week's
  answer with last week's unless both are in a source.
- Sources are gathered before the run. The agent cannot follow a link on a page or
  open a dashboard it was not given.
- Pages that need a login cannot be read.
