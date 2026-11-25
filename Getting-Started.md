# Getting Started

This page takes you from a fresh [install](Installation) to a first chat and a first research run.

## Run it from your project folder

**Launch the harness from the directory you want to work in, not from the harness's own.** The directory you launch from is the *project*: workspace trust, the `.venastine/` folder, where `/init` writes, and project-scoped memories all follow it. Launching from the install tree would make the harness its own project, and that is refused at startup with exit code 2.

```bash
cd ~/my-project
venastine --tui
```

| Install | Line-based CLI | Full-screen TUI |
|---|---|---|
| GitHub installer, npm, yarn, bun, pnpm | `venastine` | `venastine --tui` |
| A clone | `python /path/to/clone/main.py` | `python /path/to/clone/main.py --tui` |

To name the project from anywhere instead, set `AGENT_WORKSPACE=~/my-project` for the launch.

The line-based CLI is the default and is not going away. The TUI is a nicer shell over the same code. Most of the TUI's commands also work in the CLI, and the CLI's `/help` says where to find the rest.

On an npm-family install, the very first launch asks before building the harness's Python environment. That happens once.

## Connect a model

Without a model provider key every model call fails, and both shells say so at launch.

**In the TUI, `/connect` sets it up for you:**

| Command | What it does |
|---|---|
| `/connect` | Lists the providers it knows |
| `/connect <name>` | Asks for that provider's API key in a masked prompt and saves it, readable only by you |
| `/connect custom <NAME> <url>` | Adds any OpenAI-compatible endpoint, a local one included |
| `/connect huggingface` | Signs in with your Hugging Face account instead of a key: a code to confirm on huggingface.co |
| `/connect openrouter` | Signs in with OpenRouter, which makes a key you can delete at openrouter.ai/keys |
| `/connect chatgpt` | Signs in to a ChatGPT Plus or Pro plan. Local installs only; then `/model CHATGPT <model>` |
| `/disconnect <name>` | Asks first, then blanks the key and says where to revoke it, or signs you out of the ChatGPT plan |

The next turn uses the new key, with no restart.

**In the CLI, or to do it by hand**, put the key in `providers.json`. A clone starts from `providers.json.example`, which lists fifteen providers, each with every field that applies to it. The npm and GitHub installs read `~/.config/venastine/providers.json`, unless the directory you are in has its own.

**Then choose a model.** The shipped default is Anthropic's `claude-sonnet-5`. To use another, run `/model <PROVIDER> <model>` in the TUI, for example `/model OPENAI gpt-5.1`, and it is remembered for the next launch. For one launch only, pass `--provider` and `--model`. The provider is the entry's name in `providers.json`: `ANTHROPIC`, `OPENAI`, `GOOGLE`, `DEEPSEEK`, `OPENROUTER`, and so on.

**A local model**, such as one served by Ollama, is an OpenAI-compatible entry whose `API_URL` ends in `/v1`, such as `http://localhost:11434/v1`, and it can leave `API_KEY` empty. [Models and Providers](Models-and-Providers) covers every field, effort levels, and what happens when a provider is slow or fails.

## The trust prompt

A repository can carry content the harness would load into the model's instructions: a root `AGENTS.md` and a `.venastine/` folder of agents, skills, settings and MCP servers. The first time you launch in such a directory, you are shown what it contains and asked once. That includes the file list, `settings.json` and `mcp.json` verbatim, the opening of `AGENTS.md`, and every agent's and skill's description.

Until you say yes, that content is **absent**, not loaded and disabled. Trust is tied to the folder's path *and* its contents, so it is asked again when the files change. A folder with neither `AGENTS.md` nor `.venastine/` has nothing to trust and is silent. For scripts and CI, `--trust-project` grants it without asking and prints what it trusts.

## Your first chat

Type a message. A turn prints as it runs: the model's reasoning, what it said, and a line for each tool call as it starts.

- **Waiting on the model:** a thinking model can be silent for a while before its first word. The TUI's prompt border then says `waiting 1m05s`, and the CLI prints `.. waiting 1m00s for the model` after a minute. A call that hears nothing for ten minutes is retried, and the turn fails after three tries.
- **Stopping a turn:** press **Escape** in the TUI. In the CLI, press **Ctrl+C** twice within two seconds; the first press only says so. A tool call that is already running finishes first, and a stopped turn is never retried.
- **Quitting:** `/quit`, or **Ctrl+Q** in the TUI. **Ctrl+C** twice also quits the TUI, and Ctrl+C or Ctrl+D at the CLI prompt exits.
- **Coming back:** **Ctrl+T** or `/threads` in the TUI lists your conversations, and `/resume <thread-id>` opens any one by id. The CLI prints the thread id after the first response, and `--thread <id>` resumes it, with or without `--tui`. Resuming replays the conversation, so you can see what you are picking up.

Out of the box the model can search the web, fetch pages, search arXiv and use six maths tools. It cannot read your files or run commands until you turn those on; [Tool Permissions](Tool-Permissions) says how and what each one does.

## Your first research run

The research mode runs a ten-pass pipeline that writes an answer, fact-checks it against sources, critiques it, and scores each claim.

```bash
venastine --mode research "does the claim about X hold up?"
```

In the TUI, type `/research <query>`. A ten-pass run takes minutes. It reports as it goes, and in the TUI a sidebar tracks the passes and a running tally of the tiers; click a pass to read what it is writing. `/claims` or **Ctrl+L** shows every claim with its tier and score breakdown, during the run as well as after it.

**A run may stop to ask you something.** When it could not read some of the sources it wanted, it asks after Pass 1, and again after Pass 3a, whether you can supply them, and it waits until you answer. Save what you can get in the folder the question names, or connect the access you use and have it try again, or tell it to go on without them. [Research Runs](Research-Runs#sources-it-could-not-read) says what each answer does. Launch with `--unattended` for a run that asks nothing.

A run that fails, or that you quit, keeps every pass it finished. `venastine --resume` lists the runs that can be picked up, and `venastine --resume <id>` carries one on from where it stopped; in the TUI it is `/research --resume`.

Every run writes a folder, `output/<run_id>/`, in your project. `report.md` is the final report, and the numbered files beside it are each pass's own output, so you can check how a score was reached. `01_annotated_draft.md` is the first answer with each claim's id and tier marked where it was made, for reading the argument in its own order.

| Tier | Meaning |
|---|---|
| **HIGH** | score at least 0.8 |
| **MEDIUM** | score at least 0.55 |
| **LOW** | score at least 0.3 |
| **UNVERIFIED** | below 0.3, or any factual claim that could not be grounded, whatever its score |
| **UNVERIFIED_COVERAGE** | not a claim: something the answer never addressed |

A claim that is still flagged after two rounds of revision keeps the tier it earned and says why it stopped, and the report ends with a **Where the evidence is thin** section listing every LOW and UNVERIFIED claim. [Research Runs](Research-Runs) covers the passes, watching a run, the output files, and having a different model check the first one's work.

There is **no default spend ceiling**. `/usage` shows the tokens this conversation has used, by model, and `max_token_budget` in `settings.json` caps what each chat turn and each research pass may bill. Limits set at your provider are the stronger control. See [Usage and Limits](Usage-and-Limits).

## Commands to know

These are the TUI's. The CLI has most of them (`/connect`, `/disconnect`, `/research`, `/config` and `/copy` are TUI-only, and `--mode research` is the CLI's way to run research), and its `/help` lists its own.

| Command | What it does |
|---|---|
| `/help` | Lists every command |
| `/model [[PROVIDER] name]` | Switches provider and model; remembered for the next launch |
| `/connect`, `/disconnect` | Adds or removes a provider key or sign-in |
| `/agent [name\|default]` | Runs the next turns as an agent, such as `plan` or `build`. **Shift+Tab** cycles through a few |
| `/skill [name]` | Pins a skill's instructions into every following turn |
| `/threads`, `/resume`, `/new` | Lists, reopens or starts conversations |
| `/memories`, `/forget` | Lists or deletes durable memories |
| `/research <query>` | Runs the research pipeline; `--scout` stops after the first draft on the sources it could not read, and `--resume` picks up a run that stopped |
| `/usage` | Shows the tokens this conversation has used, by model |
| `/config [key] [value]` | Browses and changes the harness's own settings in `config.yaml` |
| `/copy` | Copies the last answer, the report or the conversation; `--file <path>` writes it to a file |
| `/quit` | Leaves |

[Using the TUI](Using-the-TUI) has the keys and the rest of the commands. The README has the [full TUI command list](https://github.com/YahyaHammad/Venastine-Research-Harness/blob/main/README.md#the-tui) and the [CLI flag reference](https://github.com/YahyaHammad/Venastine-Research-Harness/blob/main/README.md#cli-flag-reference).

## Next steps

- [Using the TUI](Using-the-TUI): the keys, reading and copying, and what the sidebar shows.
- [Tool Permissions](Tool-Permissions): turn on file access or the shell, and see what each tool can do.
- [Research Runs](Research-Runs): what the pipeline does with your question, and how to read its report.
- [Writing Agents and Skills](Writing-Agents-and-Skills): add your own agents and skills.
- [MCP Servers](MCP-Servers): connect third-party tools.

*Checked against release 0.3.29 (commit `87ecbe1`). The README's [Running it](https://github.com/YahyaHammad/Venastine-Research-Harness/blob/main/README.md#running-it) section is the reference.*
