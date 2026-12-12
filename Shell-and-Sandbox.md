# Shell and Sandbox

The `shell` tool lets the model run commands. It ships **off**, and none of this page applies until you turn it on. This page explains how to turn it on, which commands ask you first, and where each command actually runs.

## Turning it on

In `config.yaml` (or with `/config` in the TUI), set:

```yaml
tool_permissions:
  shell: true
```

That gives the model `shell`, which runs one command and returns its output. Four more tools let it keep a command running; turn on the ones you want beside it:

| Tool | What it adds |
|---|---|
| `shell_background` | Start a long command (a test suite, a build, a server) and be woken when it finishes |
| `shell_monitor` | The same, and be woken each time a line of output matches a pattern |
| `shell_interactive` and `shell_input` | Open a shell in the container and type into it, for a REPL or a database client |

`shell_sessions`, `shell_output` and `shell_kill`, which list, read and stop this conversation's sessions, are already on. The change applies at the next launch.

**Or use a preset.** `--preset permissive` turns on `shell` and all four session tools, with `read`, `write`, `edit` and `view_image`, and sets `shell_approval_mode: contained`; the insecure fallback stays off. `--preset hardened` leaves the shell off but, once you turn it on, makes every command ask and tightens the container. See [Presets](Presets).

**Install Docker or Podman as well.** Commands that may run code go to a container, and without a container runtime they are refused, with a message saying how to fix it. Only read-only commands run without one, on your machine.

## Approval modes

`shell_approval_mode` in `config.yaml` decides which commands ask you first. There is no second switch: `tool_approvals` has no `shell` key, so nothing can disagree with the mode.

| Mode | Behaviour |
|---|---|
| `always` | Every command asks, whatever it does |
| `tiered` | **Shipped.** Only a read-only command whose arguments all stay in the workspace runs without asking. Anything that could run code asks, even inside the container |
| `classified` | `tiered`, plus a decision model you configure, asked about a single command that would run in the container and that `tiered` would ask about. It runs unasked only if the model's verdict passes your four thresholds. See [below](#a-decision-model-classified). Shown on the startup banner and the TUI's badge |
| `contained` | Anything the container confines runs without asking unless it needs the network, code included. Reads outside the workspace and network commands still ask. Shown on the startup banner and the TUI's badge |
| `never` | Nothing ever asks |

**`never` is the old unbounded behaviour, kept on purpose.** In that mode `cat ~/.aws/credentials` runs on your machine, unprompted, and its output goes into the model's context. You reach it only by writing the word `never`.

`shell_approval_mode` is **refused in a project's `.venastine/settings.json`**, by name: a project's settings outrank your own, and a cloned repository must not be able to set this. An agent can still *add* approval to commands the mode would run unasked, but it can never wave one past the mode. An unknown mode stops the harness at startup rather than guessing, because one guess asks about everything and the other about nothing.

These settings are read once, at startup. If any is set weaker than the shipped default, the harness says so at launch, in the log, and as a badge in the TUI for the whole session. The `hardened` preset sets `always`, and `permissive` sets `contained`.

### A decision model: `classified`

**`classified` widens what runs without asking you, and that is its purpose.** It is opt-in and ships unconfigured: with no model named, every command asks exactly as under `tiered`. You configure it with the `shell_classifier_*` keys in `config.yaml`:

| Key | What it sets |
|---|---|
| `shell_classifier_style` | `systemone` for a decision model (TypeSafe's Jev at `https://api.typesafe.ai/v1`, or one under Ollama 0.35 or later at `http://localhost:11434/v1`), or `openai_json` for any OpenAI-compatible model asked for a strict JSON answer |
| `shell_classifier_url`, `shell_classifier_model` | Where to ask, ending at `/v1`, and which model. Name a version rather than an alias that moves, once you have tuned the thresholds against it |
| `shell_classifier_credential` | The provider entry whose key is sent. The key itself never goes in `config.yaml`. Empty sends none, for a local model |
| `shell_classifier_timeout_s` | How long to wait for a verdict (10 seconds). No verdict in time means the command asks |
| `shell_classifier_on_fail` | `ask` (shipped) shows the normal prompt with the verdict in it; `reject` refuses the command without asking |
| `shell_classifier_min_containedness` and the three `shell_classifier_max_*` keys | The four thresholds, each from 0 to 1: how contained the command's effects are (at least 0.75), how risky it is (at most 0.25), how much it changes your project (at most 0.5), and how likely it is to use the network (at most 0.5) |

All ten are authority keys, so `/config` asks before changing one.

What it sees and what it decides:

- **The model is shown the command and the project path**, never the agent's stated reason.
- **Only a single command bound for the container is sent.** A compound command (anything with `;`, `|`, `&`, `$`, a quote, a redirect and the like), a read outside the workspace, the host fallback, WSL and SSH ask exactly as under `tiered`.
- **A failure always asks.** An error, a timeout or a malformed answer is never read as a pass.

The command it judges is text the agent wrote, and the agent may have read something written to steer it. A decision model guarantees that its answer has the right shape, not that its judgement is right. So start with `shell_classifier_on_fail: ask` and read its verdicts in the approval prompts before you trust it.

`/classifier` shows the settings, the credential entry, the thresholds and the verdicts held this session. `/classifier test <command>` asks the model about a command without running anything, under any mode, and `/classifier clear` drops the held verdicts so it is asked again. Both shells have it.

## What a command is classified as

Under `tiered` and `contained`, each command is classified **once**, and that same answer decides both whether it asks and where it runs, so what you approved is what runs.

| Tier | What it is | Where it runs | Asks under `tiered` | Asks under `contained` |
|---|---|---|---|---|
| `INERT` | A read-only command, every argument inside the workspace | Container (your machine when there is no container runtime) | no | no |
| `HOST_READ` | Read-only, but an argument reaches outside the workspace | Your machine | **yes** | **yes** |
| `SANDBOXED` | Anything else without network; it may run code | Container | **yes** | no, once Docker or Podman is confirmed up |
| `SANDBOXED_NET` | Any word is on the network list (`curl`, `pip`, `git`, ...) | Container, with network | **yes** | **yes** |
| `UNKNOWN` | Could not be classified | none | **yes** | **yes** |

The read-only commands are `inert_commands` in `config.yaml` (`ls`, `cat`, `grep`, `wc` and others), and the network list is `network_allowed_commands`. Every word of a command is checked against the network list, so `cd x && pip install .` is recognised, except for a read-only command, where only the first word counts: `grep pip notes.txt` still runs unasked. The model can also declare `requires_network: true` for something the list cannot see, such as a script that opens a socket. That only ever adds network access, and the command then asks wherever your mode allows a prompt.

Rules worth knowing, because they explain prompts that might surprise you:

- **There is no list of interpreters.** `python -c`, `pytest` (which runs `conftest.py`) and `make` (which runs a Makefile) all run code, so every command that is not `INERT` is treated as able to.
- **The argument check does not parse shell syntax, deliberately.** Every word after the first is read as a path that must stay inside the workspace. A parser that got it wrong would auto-approve something dangerous. The cost is an occasional extra prompt: `grep /etc/passwd notes.txt` searches for a string that looks like a path, and asks.
- **A line break means it is not read-only.** A command with a line break in it, or any whitespace other than a space or a tab, is never `INERT`.
- **A command that names `.venastine` or `.git` asks**, in every mode but `never`. The file tools refuse a write there outright; the shell can only ask, because it cannot tell reading one of those folders from writing it in a command's text.
- **Quoted or escaped arguments are never `INERT`.** The executor strips quotes and backslashes, so `cat "/etc/passwd"` would otherwise be checked as one thing and run as another. Such commands go to the container instead.
- **On Windows, use forward slashes.** `cat sub\dir\notes.txt` counts as escaped, moves to the container, and fails there.
- **An approved host read still reads your machine.** If you say yes to `cat /etc/shadow`, it runs on the host, because that is what you approved.

## Where commands run

**The container comes from Docker, or from Podman when Docker cannot run one.** Podman is used only when it can enforce the limits below; a rootless Podman that silently ignores them is refused, and the reason is shown. Inside the container:

- your workspace is mounted at `/workspace`;
- a `.venastine/` folder in the workspace is **hidden**, covered by an empty read-only folder, so a command can neither read nor rewrite the definitions that feed later sessions;
- the workspace's `.git`, and each nested repository's, is mounted **read-only** unless `allow_git_writes` is on, because git runs hooks from it on your machine at your next commit;
- the limits are 120 seconds, 2048 MB of memory, one CPU core and 200 processes, with no network unless the command is `SANDBOXED_NET`;
- output comes back cut at 50,000 characters.

The image is `docker.io/library/python:3.13-slim`. Change it with `sandbox_docker_image` in `config.yaml` or the `AGENT_SANDBOX_IMAGE` variable, and the limits with the `sandbox_*` keys.

### Hardening the container

Five more settings tighten what a command can do inside the container. Each ships **off** because it was measured to break something ordinary, and the [`hardened` preset](Presets) turns all five on:

| Setting | On, it means | What breaks |
|---|---|---|
| `sandbox_run_as_user` | Commands run as you, not root (Podman keeps your user id) | Changing a file an earlier root command made; writing the home folder or the image's site-packages |
| `sandbox_drop_capabilities` | Root in the container has no capabilities | `chown`; on a Linux host, changing your files in the workspace as root |
| `sandbox_read_only_root` | The container's own files are read-only; `/tmp` stays writable | `pip install` into the image. A virtual environment in the workspace or `/tmp` works |
| `sandbox_max_disk_growth_mb` | A command is stopped once it has used this much disk (`hardened`: 4,096) | A large download or install, part way |
| `sandbox_max_file_mb` | No file a command writes may grow past this (`hardened`: 1,024) | The same, for one large file |

Two more ship **on** and stay on in every preset: `sandbox_no_new_privileges` (a setuid program cannot raise what runs it) and `sandbox_drop_mknod_setfcap` (no device nodes or file capabilities left in your workspace). The badge says so while either is off. And `sandbox_min_free_disk_mb: 1024` stops a command, on any route on this machine and not only in the container, once a disk it writes to has less than 1,024 MB (or 1% of its inodes) free. When a command fails the way one of the five above makes commands fail, its result ends with a line naming the setting and how to turn it off.

**The workspace may not be the harness itself.** A workspace that is, or sits inside, the harness's install folder or `~/.config/venastine/` is refused at startup, because a sandboxed command would then have unattended write access to the code about to run next. So are your home folder, a folder that contains it or `~/.config/venastine`, and a drive root.

### Without a container: the weak fallback

With no container runtime, `allow_insecure_sandbox_fallback: true` lets non-read-only commands run as an ordinary process on your machine instead. That process has **no filesystem isolation and no network restriction**. Each run asks first unless you also set `auto_approve_sandbox_fallback: true`. On Linux and macOS it is held to 30 CPU-seconds and 2048 MB; on Windows only the 120-second clock applies.

## Background sessions

`shell_background` and `shell_monitor` return at once with a session id (`s1`, `s2`, ...), and wake the model when the command finishes (or, for a monitor, when a line matches its pattern). A [background subagent](Writing-Agents-and-Skills#how-spawning-works) is a session as well, numbered `a1`, `a2`, .... At most four sessions run at once, shells and subagents together. Each is capped at one hour, and only the first 10,000 and the last 190,000 characters of a command's output are kept, in memory. After ten wakes in a row with nothing from you, the model stops being woken, and what arrives after that waits for your next message.

**You can keep typing while sessions run.** When the model has finished its reply and is waiting on a session, a message you send gets a turn of its own, and whatever lands meanwhile wakes the model after it, never two turns at once. A message sent while the model is still replying is refused (`Still working`) and left in the box. The commands that would change what the wait is waiting for are held until the sessions finish, and say so: another thread (`/threads`, `/resume`, `/new`), another model (`/model`, `/submodel`), `/compact`, and in the TUI a research run or a provider change. Both shells work this way; in the CLI the wait shows a `You:` prompt.

In the TUI, **Ctrl+B** stops a session and always asks which one; `/kill <id>` stops that one, and bare `/kill` asks. In the CLI, Ctrl+C during the wait stops the sessions. An interactive shell from `shell_interactive` holds nothing back, and nothing wakes the model when it closes, so the model is told to close it when done.

In the TUI, the sidebar lists the running sessions, then the five that finished most recently, each marked with how it ended: `☑` for exit 0, `☒` with its exit code, `killed`, `timed out` or `failed`. Click a row, or ctrl+click a session's name in the transcript, to read its command, why it was started, what it printed and what became of it. In the CLI, `/call` lists the conversation's tool calls and `/call <n>` shows one in full, a session's output included.

## Other backends: WSL and SSH

Two more places a command can run both ship **off**. Each is named on the startup banner and the TUI's badge while it is on.

- **WSL** (`allow_wsl_backend: true`, optionally `wsl_distro`): the model can ask for a command to run in a WSL distribution instead of the container, for work that needs your machine or a Linux toolchain the image lacks. **WSL is not a sandbox.** It sees your own files, always has the network, has no memory or process limits, and can start Windows programs. So only a read-only command inside the workspace runs there without asking, and a command naming a protected path is refused outright.
- **SSH** (`allow_ssh_backend: true`, and a target saved with `/ssh`): the model can run commands on the machine your active target names. **Nothing runs there without asking, not even a read-only command**, because the workspace check would be answering about the wrong filesystem. A host key that changes is refused. [Setting up an SSH target](#setting-up-an-ssh-target) below walks through it.

## Setting up an SSH target

An SSH target is one machine the model may reach: its address, the account, the folder commands start in, the server's host key, and any passwords it needs. You can save several and switch between them. The model only ever reaches the active one, and never picks a machine itself.

1. **Turn the backend on.** Set `allow_ssh_backend: true` in `config.yaml`, or in `/config`. It is part of the frozen security posture, so it applies from the next launch. No preset turns it on.
2. **Open `/ssh`** and choose **+ New target**. Outside the TUI, `venastine --ssh add` asks the same questions one at a time.
3. **Fill in the address.** Press **Import from ~/.ssh/config** and pick an alias to copy its `HostName`, `User`, `Port` and `IdentityFile` into the form for you to check, or type them:
   - **Name**: what you will call it, such as `build-box`.
   - **Host**, **User** and **Port** (22 unless your server uses another).
   - **Key file**: the private key to log in with. Leave it empty to offer ssh's default keys (`~/.ssh/id_ed25519`, `id_rsa` and the rest) and whatever your `ssh-agent` holds.
   - **Remote folder**: the absolute path on the server where every command starts. It is required.
4. **Pin the host key.** **Fetch host key** asks the server for its keys and shows each one's SHA256 fingerprint, with the command that prints the same fingerprint on the server so you can compare. Pick one. **Copy from ~/.ssh/known_hosts** takes the key you already trust for that host, and you can also paste a line from `ssh-keyscan`. Nothing is pinned until you save, and a command bound for a target with no pinned key is refused.
5. **Add the passwords it needs, if any**, from the table below. Each field is masked.
6. **Save and use.** The target becomes the active one. `/ssh use NAME` (or `venastine --ssh use NAME`) switches later, and `venastine --ssh-target NAME` sends one launch to another target without changing which one is remembered.

When the model asks for `backend: "ssh"`, you are asked every time, and the question names the target and its address. `venastine --ssh list` shows your targets and what each holds, never a value; `venastine --ssh edit NAME` and `--ssh delete NAME` do the rest outside the TUI.

### Which secret goes where

| You have | Put this in the target |
|---|---|
| A key with no passphrase, or one your `ssh-agent` already holds | Nothing: set the key file, or leave it empty for the default keys and the agent |
| A key protected by a passphrase | The key file, and the passphrase in **Key passphrase** |
| A server that asks for a password | **Login password** |
| Commands that need root | **sudo password**, or tick **sudo uses the login password** when they are the same |

**The secrets are encrypted.** They are kept in `~/.config/venastine/secrets.json`, sealed under a master passphrase you choose the first time you save one. `ssh_targets.json` beside it holds the rest of each target and no secret. When the secrets store is not yet open, the first command bound for a target with a stored secret asks for the master passphrase before it asks you to approve the command. A stored value never reaches the model: it is stripped from tool output whatever your redaction setting.

**`~/.ssh/config` is not read when a command runs.** The backend runs `ssh -F none`, so an alias's key file, user and other options apply only once the import has copied them into the target. An alias that needs `ProxyJump` or `ProxyCommand` cannot be imported.

**A refused password is not tried again.** When the server refuses a stored passphrase or password, the harness stops offering it for the rest of the run, so a model retrying cannot lock the account. Replace it in `/ssh` and the next command tries the new one. After `venastine --ssh edit NAME`, launch again.

## Root on WSL and SSH

On WSL and SSH only, a command can run as root. The harness supplies the stored sudo password on the command's input and nowhere else, and **asks you every time**, in every approval mode except `never`. With no stored password for that machine, the command is refused, and the refusal says where to store one: the target's sudo password in `/ssh`, or for WSL `/secrets set wsl.<distro>.sudo` in the TUI (`--secrets set` in the CLI). Values are only ever entered at a masked prompt, never on a command line, and `/secrets` also lists the names the store holds.

*Checked against the `ssh-targets` branch (batch 344), not yet a release: restamp against the release that ships `/ssh` before pushing. The README's [shell section](https://github.com/YahyaHammad/Venastine-Research-Harness/blob/main/README.md#shell-is-classified-not-just-approved) is the reference.*
