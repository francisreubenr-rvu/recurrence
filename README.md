<p align="center">
  <img src="docs/images/banner.webp" alt="Recurrence, the on-call agent that remembers every outage and what made it worse. A page about payments-api matches an incident from 25 days ago. It warns against restarting pods and scaling out, and names the fix that worked." width="100%">
</p>

<p align="center">
  <a href="https://github.com/francisreubenr-rvu/recurrence/actions/workflows/tests.yml"><img src="https://github.com/francisreubenr-rvu/recurrence/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-d9480f?labelColor=1b1d21" alt="MIT licence"></a>
</p>

It's 7:47 PM and payments are failing. The engineer on call joined in September. A general assistant says what every runbook says: restart the pods, add more of them. Both of those made this exact outage worse three weeks ago.

Recurrence knows that. It keeps the team's incident history in long-term memory and brings back the outages that look like this one, the fix that worked, the fixes that didn't, and how this engineer likes to be helped. When the page is closed, the outcome goes back into memory.

> [!IMPORTANT]
> This is a prototype. Tamarind Pay, its people and its 12 incidents are invented. All the tests run offline, and **no live call to Hindsight or Groq has been checked yet**.

<p align="center">
  <img src="docs/images/console.webp" alt="The console in offline mode: a payments page on the left, and the past incidents it recalled on the right." width="100%">
</p>

## Try it without any keys

You need Python 3.11 or newer.

```bash
git clone https://github.com/francisreubenr-rvu/recurrence.git
cd recurrence
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
./run.sh offline              # opens on http://localhost:8000
```

This uses a stand-in memory and template answers, so it shows how the parts connect, not how good the advice is. Offline answers are labelled `[offline template, no LLM]`.

In the console:

1. Pick **DEMO-1** and turn memory **off**. You get the standard advice: check deploys, restart, scale out.
2. Turn memory **on** and ask again. It finds INC-2087 and INC-2041, points to the database lock, and says not to restart or scale.
3. Save a preference as Arjun Mehta, such as "step by step, with a check after each step". The next answer follows it.
4. Switch to Priya Raman. The same page now leads with the rollback, because that's how she likes it.
5. Fill in what fixed it. The next page starts with that knowledge.

## How it works

```mermaid
flowchart LR
  P["A page comes in"] --> A["Recurrence"]
  A -->|"1. similar incidents"| M[("Team memory<br/>Hindsight")]
  A -->|"2. how you like help"| M
  A -->|"3. ask, with memory"| L["Groq model"]
  L -.->|"can look up more"| M
  A -->|"4. save the advice"| M
  R["What really fixed it"] -->|"5. save the outcome"| M
```

Each past incident is stored twice: once as the story, and once as a "dead end", so what *not* to do can be found on its own. If memory is down, the page still gets an answer. If the model is down, you still get the memories.

<details>
<summary><b>How it uses Hindsight</b></summary>

All calls are in [`recurrence/memory.py`](recurrence/memory.py), through the official `hindsight-client`.

| Call | What it's for |
|---|---|
| `create_bank` | One memory for the team, set to be sceptical and literal |
| `retain_batch` | Past incidents, dead ends, preferences and service facts |
| `retain` | The advice Recurrence just gave, marked as not yet confirmed |
| `recall` | First incidents like this one, then this engineer's preferences |
| `reflect` | Patterns across the whole history, such as deploys that keep causing the same errors |

Tags such as `service:payments-api`, `engineer:arjun-mehta` and `kind:dead-end` keep each search narrow. Dates go in with each search, so "three weeks ago" means three weeks before the page.

- [Hindsight on GitHub](https://github.com/vectorize-io/hindsight)
- [Hindsight docs](https://hindsight.vectorize.io/)
- [What agent memory is](https://vectorize.io/what-is-agent-memory)

</details>

## Run it for real

Copy the settings file with `cp .env.example .env`, then pick where memory lives.

**Hindsight Cloud**

```
HINDSIGHT_API_URL=https://api.hindsight.vectorize.io
HINDSIGHT_API_KEY=<your Hindsight key>
GROQ_API_KEY=<your Groq key>
```

**Your own machine**, with Docker. Hindsight needs a model too, and this points it at Groq.

```
GROQ_API_KEY=<your Groq key>
HINDSIGHT_API_URL=http://localhost:8888
HINDSIGHT_API_LLM_PROVIDER=groq
HINDSIGHT_API_LLM_API_KEY=<your Groq key>
HINDSIGHT_API_LLM_MODEL=openai/gpt-oss-120b
```

```bash
docker compose up -d          # only if memory runs on your machine
./run.sh seed                 # loads 31 memories
./run.sh serve                # opens on http://localhost:8000
```

Give Hindsight a short while after seeding before the first question.

| Command | What it does |
|---|---|
| `./run.sh test` | Runs the 35 tests, with no keys or network |
| `./run.sh eval` | Answers five pages with memory off, then on |
| `./run.sh curve` | Starts with an empty memory and learns over five pages |

## What to know before you trust it

- **The offline scores mean nothing.** The template copies incident numbers from whatever it was given, so it always looks right. Only quote a live run. [The offline log](docs/offline_run.txt) says the same.
- **Old advice can crowd out old incidents,** because every answer is saved. This may need a filter.
- **There's no sign-in and no pager link.** You paste alerts in.
- **Speed and reliability haven't been measured** with the real models.

## Files

```text
recurrence/   the agent, memory, model and seeding
app/          the server and console
data/         the invented incident history
evals/        memory off against memory on
scripts/      the learning curve
tests/        35 tests
docs/         the offline log, and notes from the hackathon submission
```

## Team

Aryan Dubey, Francis Reuben R, Gopreeth Saharsh and Rohith AD.

[MIT licence](LICENSE)
