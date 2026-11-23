# Research Runs

Research mode answers one question with a ten-pass pipeline: it writes an answer, breaks it into claims, checks each claim against sources, critiques it, looks for what the answer assumed or left out, scores every claim by a fixed formula, and revises only the claims that came back flagged. This page covers running one, reading what it produces, and picking up one that stopped.

## Running one

```bash
venastine --mode research "does the claim about X hold up?"
```

In the TUI, type `/research <query>`. A run takes minutes. Flags go before the query, in either shell:

| Flag | Effect |
|---|---|
| `--attended` | Ask about every gated tool call as it happens. An unanswered prompt denies that one call after 600 seconds and the run continues |
| `--grant`, `--grant-tools <names>` | Pre-approve chosen tools for this run only. See [Tool Permissions](Tool-Permissions#pre-granting-tools-for-an-unattended-research-run) |
| `--review`, `--no-review` | Turn the [review](#having-it-review-itself) at the end on or off for this run |

In the TUI the flags are written `/research --attended --grant=a,b <query>`. Without flags, `research.approval_mode` and `research.subagent_review` in `settings.json` apply. A run has no one at the keyboard for minutes at a time, so tools that need approval are hidden from it unless you attend it or grant them. `remember` and `spawn_subagent` can never be granted.

## The passes

Each pass runs in a fresh conversation and hands the next one a distilled result, never its raw history, so a later pass cannot be talked into agreeing with an earlier one by reading how it argued.

| Pass | What it does |
|---|---|
| 0, Plan | Works out what needs establishing |
| 1, Generate | Writes the first full answer |
| 2, Extract | Breaks the answer into claims that can each be checked |
| 3a, Ground | Checks each factual claim against real sources |
| 3b, Critique | Attacks each factual claim on its merits |
| 3c, Completeness | Finds what the answer never addressed |
| 4, Assumptions | Finds what the answer takes for granted without saying |
| 5, Tier | Scores and tiers every claim. **Code, no model** |
| 6a and 6b, Revise and re-validate | Rewrites only the flagged claims, then checks them again, at most twice |
| 6c, Annotate | Attaches each claim's tier label. **Code, no model** |
| Final, Synthesise | Writes the report from the tiered claims |

Six stages make no model call at all, including the scoring. The step that decides how confident to be is a formula you can read, not the model's opinion of its own work.

A pass whose answer is the wrong shape is sent back with the problem named, up to `max_json_retries` times (2), and if it is still wrong the run stops, saying which pass and which field. An empty answer from Pass 1 or the final synthesis is asked for again the same way.

## Tiers and scores

| Tier | Meaning |
|---|---|
| **HIGH** | score at least 0.8 |
| **MEDIUM** | score at least 0.55 |
| **LOW** | score at least 0.3 |
| **UNVERIFIED** | below 0.3, or any factual claim that could not be grounded, whatever its score |
| **UNVERIFIED_COVERAGE** | not a claim: something the answer never addressed |

For a factual claim the score is `0.5 × grounding + 0.35 × (1 − critic severity) − 0.15 per assumption flag`. A claim that is opinion, projection or definition has nothing to ground against, so it is capped at 0.65 and never reaches HIGH.

**A grounding is worth what its sources are worth.** Each source's authority comes from its domain, from government and university registries at the top down to social media and content farms, and the model may move that by at most 0.15 with a stated reason. Its relevance to the claim is the model's estimate, or a measured similarity when you set an [embedder](#different-models-checking-each-other). A claim whose only support is a weak source lands LOW and goes back for revision. The quote the model relied on is looked for in the page the run actually fetched, so a fabricated citation shows as `quote_verified: false`.

Every weight and threshold can be changed under `confidence` and `source_scoring` in `settings.json`; the README's [table of them](https://github.com/YahyaHammad/Venastine-Research-Harness/blob/main/README.md#what-a-source-is-worth-and-how-close-it-actually-is) gives each default.

### Claims that ran out of rounds

A claim still flagged after two rounds of revision stops there. It keeps the tier its last check gave it, so a partly supported claim stays LOW, and its tag says the rounds ran out and what held it back most:

```text
[LOW] Did not clear after 2 rounds of revision; limited by an assumption it rests on ("rests on one preprint").
```

The report then ends with a **Where the evidence is thin** section, built in code from every LOW and UNVERIFIED claim, grouped by that reason, with a revised claim's first wording beside it.

## Watching a run

Both shells report as the run goes: pass boundaries, the tools each pass calls, the code-only stages, tiers as they land, retry rounds and warnings.

**In the TUI**, the research panel lists the passes with a running tally of tiers. A running pass says how long it has run, what it is doing now (`waiting 1m05s` for the model's first byte, `fetch_url 12s`, `last byte 2s`), how much it has written and thought, and the tokens it has spent. **Click any pass, running or finished, to read it**: a running one streams its text and reasoning into the view as they arrive. Subagents work the same way, and the five most recent finished ones stay in the agent panel marked ☑ or ☒. Escape goes back to the conversation. `/claims` or **Ctrl+L** opens every claim with its tier, grounding, assumption flags and score breakdown, during the run as well as after.

**In the CLI**, a pass that has heard nothing from the model for a minute prints `.. waiting 1m00s for the model`.

**What each pass used** is a trace line when it ends, and the run's total follows the last one, in both shells and in `trace.md`:

```text
Pass 2 used 1 call, 12s; ANTHROPIC model-a: 12,000 in (4,000 cache read), 800 out.
```

The foot of the TUI's research panel shows the run's time, calls and tokens so far, one model at a time when it used several.

## What you get out

Every run writes `output/<run_id>/` in your project:

| File | Holds |
|---|---|
| `report.md` | The final report. `report.pdf` too when the `pdf` extra is installed |
| `00_plan.md`, `01_raw_response.md` | The plan and the first answer. In ensemble mode, `01_candidate_1.md`, `01_candidate_2.md` and so on |
| `02_claims.json` to `06_revisions.json` | Each pass's own output: claims, grounding, critique, completeness, assumptions, scores, revisions |
| `07_review.json` | The review's findings, when one ran |
| `trace.md` | What happened, in order, with what each pass used |
| `granted_calls.json` | Every call a grant approved |
| `pass_threads.json` | The id of each pass's conversation, which `--thread` can open |
| `sources/` | What each cited page actually served, so a score can be checked after the fact |
| `confidence_chart.svg` | The tiers as a chart |

Set `persist_source_text: false` in `config.yaml` to keep the index of sources and drop their text. The report may quote the pages it fetched, which stay subject to their sites' terms, so quote, paraphrase and cite rather than republishing long passages.

## Different models checking each other

A model checking its own output brings its own blind spots to the inspection, so a run can spread the work across models. [Models and Providers](Models-and-Providers#different-models-for-different-jobs) says how to set each.

- **A critic model** (`/critic`, or `critic_model` in `config.yaml`) runs the grounding, critique and re-validation passes (3a, 3b and 6b) on a different model from the one that wrote the answer.
- **An ensemble** (`ensemble_models` in `config.yaml`, with `ensemble_mode` on) writes Pass 1 once per listed model and pools the claims. Fewer than two different models is refused. A factual claim no more than half the candidates made is marked contested and goes through revision to be checked.
- **An embedder** (`/embedder`) measures how closely each source matches its claim. Without one, the grounding model estimates it, and every run says so in its first trace line.
- **Scholarly lookup** (`scholar_lookup: true` in `config.yaml`) scores a cited arXiv or DOI paper on its venue, its citations within its own field and year, and its authors, using OpenAlex. It is off by default, because it is the one network call the harness makes outside its tools.

## Having it review itself

```bash
venastine --mode research --review "some query"
```

A reviewer agent reads the finished run and proposes corrections, and **each one is offered to you on its own**: accept, reject, refine, or reject everything. There is deliberately no "accept all". With nothing to ask you, as in a piped run, the review still records its findings but applies none.

## Picking up a run that stopped

A run that fails, or that you quit, keeps every pass it finished, and its last line says how to pick it up:

```bash
venastine --resume 1a2b3c4d        # the run's id, or its first eight characters
venastine --resume                 # list the runs that can be resumed
```

In the TUI, `/research --resume <id>`, or bare `/research --resume` for a picker.

- **Completed passes are not run again.** The pass that stopped carries on in its own conversation with its research kept: an answer it had already written is checked first, with no model call, and a request it stopped on is sent again.
- **Fetched pages are read back** from the stored tool results, so sources are scored as they would have been.
- **It runs on the session's current model**, and takes `--attended`, `--review` and `--grant` again, because a grant is never stored.

In the CLI, **Ctrl+C** stops a run. In the TUI, Escape stops a chat turn but not a research run; quitting the TUI ends it, and it can be resumed.

## What a run costs

There is no default spend ceiling. `max_token_budget` in `settings.json` caps each pass, not the whole run, so ten passes can bill up to ten times that figure. `/usage --run <id>` shows a stored run's figures pass by pass, and bare `/usage --run` lists the runs. See [Usage and Limits](Usage-and-Limits).

*Checked against release 0.3.27 (commit `e642b22`). The README's [How the research pipeline works](https://github.com/YahyaHammad/Venastine-Research-Harness/blob/main/README.md#how-the-research-pipeline-works) section is the reference.*
