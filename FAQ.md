# FAQ

## Starting up

### It refuses to start and says the project is the harness (exit code 2)

You launched it from the harness's own folder. The directory you launch from is the project, and the harness may not be its own project. `cd` to the folder you want to work in and launch from there, or name it with `AGENT_WORKSPACE=~/my-project`. See [Getting Started](Getting-Started#run-it-from-your-project-folder).

### Which Python do I need?

Python 3.11 or newer, with its `venv` module, for every install. The npm, yarn, bun and pnpm routes also need Node.js 18 or newer for the launcher. An older Python is refused at install time.

### It stops at startup naming a key in `settings.json`

An unknown key in `settings.json` stops the harness on purpose, naming the file and the key, so a typo never reads as a setting. Fix the spelling, or check the [list of every key](https://github.com/YahyaHammad/Venastine-Research-Harness/blob/main/README.md#every-settingsjson-key).

Five well-formed keys are refused by name, with a reason, because a project's `settings.json` outranks yours and a cloned repository must not be able to set them: `shell_approval_mode`, `ensemble_models`, `critic_model`, `embedder_model` and `research.granted_tools`. Set the first four in `config.yaml` (or with `/critic` and `/embedder`). Grants exist only as per-run flags.

### Every model call fails

No provider key is set up yet, and both shells say so at launch. In the TUI, run `/connect`; otherwise add the key to `providers.json`. See [Getting Started](Getting-Started#connect-a-model).

### My local server answers `404 page not found`

The entry's `API_URL` is missing its `/v1`. The harness adds `/chat/completions` and `/models` to that address, so a local Ollama is `http://localhost:11434/v1`. The error says it is the address and not the model. A local server that needs no key can leave `API_KEY` empty. See [Models and Providers](Models-and-Providers#a-local-server).

### A turn says `waiting` and nothing arrives

The model has not sent its first byte. A thinking model on a busy server can be silent for minutes, so each call waits up to `model_call_read_timeout_s` (600 seconds) for its next byte, then is tried again, three tries in all. Each retry is a warning on screen. Press **Escape** in the TUI, or **Ctrl+C** twice in the CLI, to stop; a stopped turn is not retried. Lower the timeout in `config.yaml` if your provider is never that slow. See [Models and Providers](Models-and-Providers#when-a-provider-is-slow-or-fails).

### A local model refuses the reasoning effort

A model that cannot reason may refuse the effort level the harness sends. On an OpenAI-compatible endpoint, when it refuses with a 400 error that mentions reasoning or thinking, the same request is sent once more without it, and that model gets no effort for the rest of the session. The warning names the `model_effort_levels` entry in `config.yaml` that makes it permanent. `--effort auto` sends no effort at all.

## Tools

### The model says it cannot read my files or run commands

`read`, `view_image`, `write`, `edit`, `shell` and the shell session tools are off in a fresh install, and only you can turn them on, in `config.yaml` or with `/config` in the TUI. [Tool Permissions](Tool-Permissions) explains each one first.

### I turned a tool on and nothing changed

- **Relaunch.** `config.yaml` is read once, at startup.
- **`view_image`** is offered only when the provider is marked `accepts_images` in `providers.json`, and never in a research pass.
- **`shell`** refuses any command that may run code until Docker or Podman is running, unless you enable the weaker fallback. See [Shell and Sandbox](Shell-and-Sandbox#turning-it-on).
- **An active agent** may leave the tool out of its `allowed_tools`. `/agent default` goes back to no agent.
- **A piped CLI run** cannot ask you anything, so tools that need approval are hidden from it entirely.

### The file tools ask about every file in my project

They run without asking only inside the *workspace*, which by default is the `workspace` folder in the directory you launched from. Everything else asks, including the rest of your project. To let them work across the project without a prompt per file, launch with `AGENT_WORKSPACE` set to the project folder, knowing that the model can then change any file there without asking. A path through a `.venastine` folder is always refused.

### A shell command with a Windows path fails

Use forward slashes. A backslash counts as an escape character, so `cat sub\dir\notes.txt` is sent to the container, where that path does not exist. `cat sub/dir/notes.txt` works.

### Can I keep typing while a background command runs?

Yes. Once the model has finished its reply and is waiting on a background session, a message you send gets a turn of its own, and the session's result wakes the model after it. A few commands, such as switching threads or models, are held until the sessions finish. See [Shell and Sandbox](Shell-and-Sandbox#background-sessions).

### Why did this command ask me? It only reads

Under the shipped `tiered` mode, only a read-only command whose arguments all stay inside the workspace runs without asking. An argument that looks like a path outside it, a quoted or escaped argument, or a program not on the `inert_commands` list each makes it ask. [Shell and Sandbox](Shell-and-Sandbox#what-a-command-is-classified-as) explains why the check is that strict.

## Projects, agents and skills

### My project's agents, skills or `AGENTS.md` are being ignored

They load only after you trust the project, and trust is tied to the files' contents, so it is asked again after they change. If you answered no, or the run had no terminal to ask in, they stay absent. In a script, `--trust-project` grants it and prints what it trusts.

### My own agent or skill does not show up

Work through the [checklist](Writing-Agents-and-Skills#checklist-when-a-file-does-not-load). The usual causes are an agent in a subfolder of `agents/`, frontmatter that does not start on the first line, a name that a built-in already uses, or no relaunch after the edit. Every file the loader skips is logged with the reason.

## Updates and data

### My `config.yaml` edits disappeared after an update

- **pnpm** puts every install in a new directory, so `config.yaml` edits do not survive an update. Use npm, yarn or bun if you rely on them.
- **npm** merges your values back after an update, except an edit made after your last session that you never launched before updating.
- **The GitHub installer** carries them forward on every rerun.

`settings.json` and everything else in `~/.config/venastine` survive every update.

### Where is my data, and how do I delete it?

[PRIVACY.md](https://github.com/YahyaHammad/Venastine-Research-Harness/blob/main/docs/PRIVACY.md) lists everything stored on your machine, what leaves it and when, and how to delete each part. There is no telemetry. `venastine --venastine-doctor` prints where this install keeps its database, log and keys.

### Where is the log?

`venastine --venastine-doctor` prints its location. In a clone it is `logs/app.log` in the directory you launched from. Set `AGENT_LOG_LEVEL=DEBUG` for more detail. Secret-shaped strings are redacted on the way into the file.

## Research runs

### Can I cap what a research run costs?

There is no default spend ceiling. `max_token_budget` in `settings.json` caps the tokens billed by each chat turn, each research pass and each `/init`, so a ten-pass run can bill up to ten times that figure. Spending limits set at your provider are the stronger control: they see the same bill and cannot be skipped by a code path.

### How much did a run, or this conversation, use?

`/usage` shows the tokens everything in this conversation used, by model: its own turns, its subagents, the research runs started from it, and the harness's own work such as compaction. `/usage --run <id>` shows one stored research run, pass by pass. Each research pass also ends with a line saying what it used. See [Usage and Limits](Usage-and-Limits).

### How do I stop a run, and is the work lost?

In the CLI, press **Ctrl+C**. In the TUI, Escape stops a chat turn but not a research run; quitting the TUI ends the run. Either way, a run is saved pass by pass, so one you stop, or one that fails, keeps everything up to the last pass it finished. Its last line says how to pick it up: `venastine --resume <id>`, or `/research --resume` in the TUI. Passes that completed are not run again. See [Research Runs](Research-Runs#picking-up-a-run-that-stopped).

### A run stopped to ask about sources it could not read. What now?

Save the ones you can get, as PDF, HTML or text, in the run's `supplied/` folder, which the question names, and pick "I've put them in the run's supplied/ folder". If you were missing access, such as a VPN, connect it and pick "try them again". Otherwise pick "Proceed without those sources". A file named after the address's last part, or carrying its DOI or arXiv id, is matched to that address, so a claim citing it is checked against your copy. To stop a run asking, launch it with `--unattended`; to get the list before the rest of the run, launch it with `--scout` and resume it later. See [Research Runs](Research-Runs#sources-it-could-not-read).

### Why does a claim say UNVERIFIED when it looks right?

UNVERIFIED covers a claim scoring below 0.3, and any factual claim the run could not ground against a source, whatever its score. It means "not checked", not "false". Open the claim with `/claims` (or **Ctrl+L**) to see its score breakdown and sources.

A claim still flagged after two rounds of revision keeps the tier its last check gave it, so a partly supported claim stays LOW, and its tag says the rounds ran out and what held it back most. The report's **Where the evidence is thin** section lists every LOW and UNVERIFIED claim, grouped by that reason.

## Copying and the TUI

### How do I copy text out of the TUI?

Drag over the transcript to select, then press **Ctrl+C**: it copies the rows as they are drawn, and does not quit while text is selected. To copy a whole answer as the Markdown the model wrote, use `/copy`: the last answer by default, or `report`, `claims`, `conversation` or `all`. Some terminal multiplexers drop clipboard writes silently, so `/copy --file <path>` is the route that always works. Shift+drag still lets your terminal select text itself.

### The transcript stopped scrolling while output arrives

You scrolled up, so it stays where you put it. Its bottom border counts the new lines below you. Scroll back to the bottom, or send anything, and it follows the output again.

## Reporting a problem

- **A bug, a missing feature, or a doc that is wrong:** [open an issue](https://github.com/YahyaHammad/Venastine-Research-Harness/issues/new/choose).
- **A security vulnerability:** never in a public issue. Report it privately, as [SECURITY.md](https://github.com/YahyaHammad/Venastine-Research-Harness/blob/main/docs/SECURITY.md) describes.

*Checked against release 0.3.29 (commit `87ecbe1`). Where this page and the README disagree, the README is the reference.*
