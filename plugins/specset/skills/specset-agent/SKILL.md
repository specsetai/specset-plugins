---
name: specset-agent
description: Ask Specset's in-project AI agent questions that need deep project understanding — schedules, spec interpretation, cross-document analysis — via `specset agent chat`. Use when raw GraphQL isn't enough or when unsure how to answer from data.
allowed-tools: Bash Read AskUserQuestion
---

# Specset Agent Chat

Specset runs its own project-aware AI agent with full access to a project's specs, drawings, submittals, RFIs, and closeout data. `specset agent chat` sends it a message and waits for the full response — use it for questions that need Specset's own project understanding rather than raw data access.

## When to Delegate vs. Query Directly

Delegate to the agent when the answer requires reading and interpreting documents:

- Equipment and schedule extraction ("what mechanical equipment is scheduled on level 2?")
- Spec interpretation ("what are the submittal requirements in section 08 71 00?")
- Drawing analysis ("which sheets show the roof drainage details?")
- Drafting a submittal log from the specs (see the `specset-submittals` skill for applying the result)
- Comparing plan sets or revisions

Query directly with `specset api` when the user wants structured records — lists, lookups, creates, updates. The `specset-search`, `specset-projects`, `specset-submittals`, `specset-rfis`, and `specset-closeout` skills cover those workflows.

## Driving a Conversation

```bash
# Ask a question scoped to a project
specset agent chat --project <projectId> -m "What mechanical equipment is scheduled on level 2?"

# Continue the same conversation (thread id is in the first response)
specset agent chat --thread <threadId> -m "Which of those have submittals?"

# Attach local files to a new conversation or a follow-up message
specset agent chat --project <projectId> --file "RFI template.pdf" \
  -m "Use this template to draft the RFI."

# Review a past conversation
specset agent show <threadId>

# Download a generated document (artifact ids are included in agent show)
specset agent export <artifactId> --format docx --out ./filled-rfi.docx
specset agent export <artifactId> --format pdf --out ./filled-rfi.pdf

# Pin the host and organization when inspecting a run on another deployment
specset agent show <threadId-or-link> --host <host> --org <slug-or-id> --json
specset agent export <artifactId-or-link> --host <host> --org <slug-or-id> --format docx --out ./draft.docx

```

Use `--json` for machine-readable output (all commands accept it). Long-running questions may need `--timeout <seconds>` — document analysis can take a few minutes.

`--file <path>` uploads and attaches a file through the same processing flow as
the app. Repeat it for multiple attachments; PDF, Word, Excel and image MIME types
are inferred from the extension. It also works with `agent start` and with
`chat --thread` to attach files to an existing conversation. The upload belongs to
the thread's organization. Use `--detach` to return the thread id immediately
while the attachment processing and response continue.

Use `agent export` to download a document as Word or PDF. Pass `--org` when the
artifact belongs to a different organization or none is selected. Native Word
artifacts export the latest saved revision, including tracked changes in DOCX.
Prepared templates retain their formatting. Plain documents use saved Markdown.
For documents edited in Pages, export in the app to preserve Pages layout,
headers, and notes. Other artifact types have their own export formats in the app.
A delegated draft has its own thread, so run `agent show` on the returned child
thread to find its artifact id.

Agent transcripts expose their source references as clickable `https://app.specbook.ai/go/...` links. Preserve the most relevant returned links as descriptive Markdown citations when relaying the answer to the user. Do not fabricate additional links from UUIDs. An identifier that is not an `https://` link (a thread-local short id or `doc:`-prefixed identifier) is internal — pass it back into commands verbatim, but never present it to the user as a clickable link. Both `--project` and `--thread` accept returned Specset links as well as UUIDs.

Find a project id first if you don't have one:

```bash
specset projects list --json
```

## Starting a Review Session Directly

Start a Quick Project Review investigation with an explicit brief and bounded
scope. Project Review remains a superadmin-only option in the agent picker;
shared organization and project access checks also apply.

```bash
specset agent start --type ProjectReview --project <projectId> --noAutoApprovePlan \
  --title "Building coordination pilot" \
  -m "Review Building 720.1 at Quick effort for cross-discipline coordination problems. Prioritize the strongest leads and report what you did not examine."
specset agent show <threadId>
specset agent approve <threadId> --tool finalizePlan --wait --timeout 1800
```

Pin the same `--host` on each command for a development deployment. Inspect the
short markdown plan before approving. Quick is the default: after approval, the
root investigates directly with drawing, graph, specification and document tools,
files issues, and reports examination limits. Standard and Deep use investigation
workers within the approved budget. All efforts use the agentic review route. Server step
backstops are not work targets or dollar caps; automatic issue verification follows
project policy and adds separate cost.

Drawing graph navigation is automatic for eligible projects. Use
`drawings build-graph --project <projectId> --wait` only for an explicit rebuild.
Inspect `getDrawingGraphOverview` bundles and quality flags before a benchmark;
building the graph does not reprocess stale source nodes. `--autoApprovePlan`
allows immediate execution when the brief is already approved.
`agent approve --deny --reason "…"` rejects a pending proposal for revision.
`agent stop <threadId>` stops a running review and everything under it.

A follow-up message to a busy review (`agent chat --thread <threadId>`) does not
stop the workers it is running: it waits for them and applies at the next step,
beside their reports. `agent chat` then returns at once with a `held` line
instead of polling, and `agent show` lists the message under `queued` until the
review reads it. Stop is what interrupts at once. To steer a busy review, list
what it is running and stop single workers; the review records a stopped worker
as stopped and carries on, and can read the stopped worker's thread to see what
it finished.

```bash
specset agent workers list <threadId>              # running workers: id, status, steps, type, title
specset agent workers list <threadId> --all --json # finished ones too, machine-readable
specset agent workers stop <workerThreadId>        # stop one worker; the review carries on
specset agent stop <threadId>                      # stop the review and every worker
```

Long-running agents — Design Quality Review, Project Review, Structured Review, Submittal Log — can be started as their own session without going through a Conversation thread. `specset agent start` creates the thread with the given `--type`, titles it, seeds it with your kickoff instructions, and returns immediately with the thread id; the run continues on the server.

```bash
specset agent start --type DesignQualityReview --project <projectId> \
  --title "Building 720.1 - Design Review" --autoApprovePlan \
  -m "Run a design review restricted to the Building 720.1 spec and drawing areas. Omit the master / no-area pass. Building 720.1's own specifications govern; Appendix A is a backup reference only."

specset agent show <threadId>          # progress, transcript, findings so far
```

- `--type` accepts any top-level agent type (`DesignQualityReview`, `ProjectReview`, `StructuredReview`, `SubmittalLog`, …). The kickoff message is the review's scope: name the building areas, disciplines, sections or sheets, what to exclude, and any special coordination checks — the same text a user would type when launching the review in the app.
- Deep Design Review (`DesignReview`) and Drawing Coordination Review (`DrawingReview`) are retired: the server refuses a new session of either, and checklists replace them (`specset checklists run`, in the `specset-issues` skill). Their old sessions still take follow-ups with `agent chat --thread`.
- `--autoApprovePlan` skips plan sign-off. To inspect a plan before execution, pass `--noAutoApprovePlan`: this also disables the CLI's default blanket tool approval, so the session parks at `finalizePlan`. Approve it with `agent approve <threadId> --tool finalizePlan`. Omitting the flag preserves the existing plan setting, but blanket approval defaults on for a new thread; a message to an existing one (`agent chat --thread`) keeps that thread's approval setting unless `--autoApprove` or `--noAutoApprove` is passed. `--isolateIssues` hides the project's pre-existing issues; `--noIsolateIssues` explicitly restores ordinary issue reads. `--reviewEffort Quick|Standard|Deep` sets a Project Review's effort: Quick investigates the strongest few leads on the root; Standard covers the brief within an approved worker budget; Deep covers the whole surveyed inventory. The plan states the expected worker count and estimated worker cost for approval. Omitting it keeps the thread's setting (Quick for a new thread). For a quick test of a Standard or Deep review, `--reviewMaxWorkers 3` caps the workers it starts (the server refuses more; the root records the rest as not examined). Native tools let a local run's harness use its own tools in the run's workspace and run sandboxed code over document and drawing reads, cropping and enlarging a detail. A thread that starts running locally has them on unless it already chose; `--noNativeTools` (both commands) or the conversation's Settings toggle turns them off.
- `--title` names the session in Agent Sessions. Without `--local`, `agent start` is `agent chat --detach` for a new thread; use `chat --type … --timeout …` instead when you want to wait for a short run to finish.
- `agent show <threadId> --wait` waits for a new thread's first turn (`agent start`, `agent serve --message` without `--thread`), or for a run already in progress, to finish or stop for input, then prints it, using the same completion check as `agent chat`. A turn queued on a thread whose last turn finished still reads as done until it starts, so send follow-ups with `agent chat --thread`, which waits for its own turn. `--timeout` sets the wait in seconds (default 600). It exits non-zero when the wait times out or the run ended in an error.

## Notes

- Keep one thread per topic: follow-ups via `--thread` give the agent the prior context and produce better answers than fresh threads.
- `agent chat` approves every tool by default, so changes the agent makes (creating submittals, updating records) are applied without a confirmation step. Confirm with the user before asking it to change data, or pass `--noAutoApprove` so its proposals wait for approval in the Specset UI or `agent approve`. To make changes headlessly yourself, use the mutations documented in the domain skills.
- The agent answers from the project you scope it to; double-check the `--project` id when results look unrelated.

## Run agent threads locally with your own Claude Code / Codex

The local runner preview requires a superadmin account. If registration is refused, run `specset auth status --host <host>` and verify that each `--project` belongs to the selected `--org`.

`specset agent serve` connects this machine to Specset. A conversation switched to **Execute locally** (conversation Settings) runs its model calls through the user's own coding harness (Claude Code or Codex) instead of a cloud model, while Specset keeps the agent loop, its tools, approvals and the transcript. Nothing else changes for the user: the thread stays the record.

Install the Codex runtime once (Node.js 22 or newer); Claude uses the runtime bundled with the CLI:

```bash
specset harness install codex      # pins the native Codex runtime under ~/.specset/harness; rerun after a CLI upgrade when `agent serve` says it drifted
specset harness list               # what is installed, and which harness launched this shell
specset harness detect             # every Claude Code (~/.claude*), Codex (~/.codex*) and Antigravity login here, signed in or not, configured or not
specset harness usage              # each account's plan usage now: Claude's 5-hour and weekly limits, Codex's windows, Antigravity's model groups (--json)
```

Codex uses `CODEX_PATH` when set, then `codex` on PATH, then the managed runtime. Claude uses the bundled SDK runtime, then `claude` on PATH. Log in to the harness itself first (`claude auth login`, `codex login`); provider failures such as an exhausted usage limit end the affected run with one visible error.

**For development in a local checkout**, open the organization in an unpackaged Specset Desktop with development folders enabled. Use the account name configured in Desktop. The account selects Claude Code, Codex or Antigravity.

```bash
specset agent start --local --host https://atlas.specset.dev --org atlas --account work --cwd . -m "Describe the checkout" --json
```

This opens a new organization chat in Desktop in Manual mode. `--cwd` defaults to the current folder. Use `--model` and `--effort` for native harness choices. Pass text on stdin or with `-m`. No project, attachments or cloud fallback. Desktop must already be running on the specified host. If supplied, `--org` must match the open organization. Confirm the first prompt in Desktop. The development database and native history keep the conversation. Only use trusted folders and test data. The result includes `threadId`, `url`, `account`, `local` and `detached`. Check All chats before retrying an interrupted launch.

**For server-managed threads that use a local model**, start the runner with `--detach` so your own tool timeout does not cut it off: it hands the runner to `specset daemon` (started on demand) and returns once the machine is registered. Then check the thread:

```bash
specset agent serve --host <deployment> --org <slug> --detach   # --account claude2,codex limits it to those accounts
specset agent show <thread link>       # the transcript so far
specset agent show <thread link> --wait   # wait for the run to finish or stop for input
specset daemon status                  # the runners the daemon serves (--json for ids)
specset daemon stop --runner <id>      # stop one and revoke its registration; `specset daemon stop` stops them all
```

`specset daemon` is one background process per user. It listens on a socket in `~/.specset/daemon` that only you can open, serves at most one runner per host and organization, reads `config.yml` afresh for each start, logs to `~/.specset/daemon/daemon.log`, and exits after ten minutes with no runner and no client. A daemon from an older CLI is restarted on the new one when it serves nothing; otherwise `daemon stop` and start again. Local execution is commercial-only: `agent serve`, foreground or detached, refuses an organization in CUI mode, or one it cannot confirm, before registering, and a daemon runner stops if its organization switches to CUI mode or the server refuses its calls for it.

What the harness spends is recorded on the thread as unbilled local usage (per model, priced for information only) and kept out of Specset's cost and credit figures.

On macOS, `serve` keeps the Mac from sleeping through `caffeinate` while it has work (a model call running, or a thread waiting on its tools) and for ten minutes after, because a runner that sleeps misses its heartbeats and its calls end. A closed lid still puts the Mac to sleep, and an automatic macOS update can still restart it, so for an overnight run keep the lid open and the Mac plugged in.

### Native tools and the run workspace

Native tools are on for a thread that starts running locally, unless the thread already chose (an earlier on or off stands): the harness can then run shell commands and read, search or edit files in the run workspace. Turn them off with **Native tools** in the conversation's Settings or `--noNativeTools`; with them off, the harness only calls Specset functions, which the server authorizes and executes (approvals stay in the web app). Each action is mirrored into the conversation as a local action card, and the thread's **Permissions** setting picks the tools: Read only (reads), Accept edits (and edits), Auto or Full access (and the shell; Full asks nothing). In every mode the commands and file tools are sealed in the run's workspace: commands read nothing of the machine but the system and its developer tools (Python, git, Homebrew), write only in the workspace and a private temp directory, reach no network, and never see a credential, so your home, `~/.ssh`, the keychains, every harness's home, `~/.config`, the runner's other directories and the shared temp directories stay closed. Claude Code runs Bash in its command sandbox, which also refuses writes to `.git/config` and `.git/hooks` (git works in an existing repository, but a new one can't be created there), and a hook holds its file tools to the workspace. That hook checks a path before Claude Code opens it, so in Auto and Full a command left running in the background could race it by swapping in a symlink; the commands themselves stay sealed. Codex runs under a permissions profile the runner builds and asks for no approval, so an escalation is declined. The seal needs macOS and, for Codex, a binary the runner checked enforces the profile; elsewhere a step runs with Specset tools only. Native sub-agents stay off; Specset's own sub-agent and fan-out tools run through the same machine. Native tools apply where the harness can run them, so turning them on or off never moves a running thread to another harness. Antigravity uses Specset tools only unless it is on macOS, its `agy --version` is a checked release (1.4.2), and the owner has set `runner.antigravityNativeTools.escapeTestedVersion: "1.4.2"` in `~/.config/specset/config.yml` after the sandbox escape tests pass. A different or unreadable version turns its native tools off again. Its commands use agy's sandbox. Recursive native searches (`grep_search`, `find_by_name`) are disabled; use sandboxed command searches in Auto/Full modes. Its file tools use the same real-path check with the same concurrent-symlink race limitation as Claude Code. It launches from a private read-only project so configuration left in the shared workspace cannot run as agy hooks or MCP servers; writes to `.agents/`, `AGENTS.md` and `GEMINI.md` are also refused by file tools. Clipboard and other macOS services remain reachable from the command sandbox. The Settings menu still labels Antigravity tiers as running without native tools; this opt-in capability is checked by the runner, and helper document reads on Antigravity still run without code.

Each run (a root thread and its children) works in one private directory under `--directory` (`~/.specset/personal-runs/<runner>/runs/<thread>/` by default) with `specs/`, `drawings/`, `docs/`, `inputs/` and `out/`. It starts empty and has no network, so the harness cannot download into it: project material comes through Specset tools, and the model writes what it needs from their results into the workspace. On Antigravity, attachments and file results are saved separately in private read-only input storage at the absolute paths supplied to the model; copy them into the workspace before editing. Findings cite the Specset link, never the local path.

With Native tools on and Permissions Auto or Full, the vision tier's document and drawing reads (`examineDrawingSheets`, `examineDocument`, `examineFile` and the like) may also run code to look closer at their attachments: crop a dense detail from the full-resolution file and view it enlarged. Such a read runs in its own scratch directory holding only its attachments (`inputs/attachment-N.png|pdf`), never the run workspace. Its commands are sandboxed: no network, no credentials in their environment, and nothing readable but the system, developer tools, Homebrew (for Python and Pillow) and that directory. Your own temp directory, where other applications keep files, stays closed except, under Claude Code, for the scratch files macOS's `sips` saves there; the shared `/tmp` stays closed. Claude Code's command sandbox denies reading by default, a hook holds its Read tool to the directory, and zsh skips your startup files; Codex runs under a permissions profile that adds only Homebrew and its own binary, with the core environment, so it crops with Pillow and `sips` fails; the runner first checks once that the binary enforces the profile (Codex before 0.157.1 ignores its deny entries), and otherwise runs these reads without code. Code execution needs macOS: on Linux, Claude Code's bubblewrap sandbox leaves the credentials it removes readable to commands through its own process, so these reads run without code there. Its actions are printed in the `agent serve` terminal, because a helper read's actions never reach the conversation. These reads were evaluated on the cloud models without code execution, so treat code-execution results as unevaluated.

Files the harness writes under `out/` are the run's deliverables: after each turn that used native tools, and when the run ends, the runner uploads new or changed ones and attaches them to the root thread at their `out/…` path (a re-synced path replaces the earlier attachment). Word files in `out/` can be up to 512 MiB if the editing copy fits in 200 MiB after photo resizing. Other deliverables are limited to 25 MiB. The workspace is removed once its run has ended (checked when the runner starts and stops and every ten minutes) or after seven untouched days; outputs that could not be attached keep the directory for a retry.

Sessions are ephemeral (`persistSession: false` for Claude, `ephemeral: true` for Codex): a restarted runner needs a new machine assignment and starts fresh sessions seeded from Specset's transcript. A lost native continuation fails visibly rather than replaying writes or switching to a cloud model. This is a personal runner executing project content as the local OS user, not an OS sandbox: use a separate account or host for untrusted content.

### Serve multiple local threads

Connect to an organization with `specset agent serve --host <host> --org <slug|id>`; no project or thread is required. Enable **Execute locally** in conversation Settings. A sole eligible connected runner automatically receives your queued local request; with multiple connected runners, choose **Machine** in Settings. The connection command disappears once a machine is connected. Completed, stopped, or expired runs offer **Start a new local run** above the composer; viewing them does not restart them. `--thread <id>` immediately assigns an existing root; `--message "Review electrical coordination" --type DesignQualityReview` creates a local root in the selected project. `--org <slug|id>` pins the org; otherwise the selected org or sole membership on that host is used. Omit `--project` for organization scope, or supply a comma-separated project allowlist. A new message-created thread requires exactly one project. It serves from the accounts `specset harness list` shows (config.yml's `runner:` block, or the logins this shell would use when none are listed); `specset harness add claude2 --harness claude --home ~/.claude2 --preferred` adds another login, and `--account` limits one run. Claude uses the CLI’s bundled SDK runtime, then native `claude` on PATH. Codex uses `CODEX_PATH`, native `codex` on PATH, then the managed native runtime from `specset harness install codex`. Startup checks each account's runtime before registering. Run a separate `serve --host <deployment>` process for each dev worktree. Each process prints and pins its host/org/accounts at startup; later CLI host/org changes cannot redirect it. Login and selected org are stored per host; execution limits apply per runner. For a bounded smoke test, add `--stopAfterIssues 2`; the root counts issues across its children and stops that tree when the threshold is reached (an in-flight batch can exceed it). Only this signed-in user can assign work, and children inherit the same machine, project scope, deadline and thread budget.

`agent serve` uses server-owned orchestration: Temporal executes the agent and its tools, while model requests run through the connected machine. This includes generic drawing-coordination assessments, image inputs and structured output. The runner keeps a native session alive across each complete parallel tool batch and sends back the server's authorized results. All Specset approvals remain in the web app; native tools follow the thread's **Native tools** setting (see above) and native delegation stays off. Independent model requests use independent sessions. Claude uses `persistSession: false`; Codex uses `ephemeral: true`.

For an unattended kickoff, `--autoApprovePlan` skips the plan sign-off and `--autoApprove` approves Specset tools for that message (default off for a thread `serve` creates; with `--thread`, omit it to keep the thread's setting). `--isolateIssues` ignores pre-existing project issues when planning a bounded test. The command prints the created or assigned thread link. File attachments and file tool results preserve bytes, MIME type and optional filename through the same transport. Claude receives raw PDFs; Codex receives server-rendered PDF page images, capped at 20 pages per request across all PDFs. Both support image inputs and UTF-8 text attachments. Other binary formats fail explicitly until a compatible reader or conversion is available.

Pin both `--host <deployment>` and `--org <slug>` when using `agent chat`, `agent start`, `agent show`, `agent inspect`, `agent approve`, `agent stop` or `agent workers`; these overrides do not change the CLI’s saved selection.

Every model call carries its routing tier (conversation, orchestrator, planner, analyst, worker, drafter, builder, lite, balanced, query, vision), and each tier names a model that any account whose harness offers it serves. Builder handles interactive 3D drawing studies and defaults locally to `gpt-6.3-astra:xhigh`. Set it for one run with `agent serve --tier builder=gpt-6.3-astra:high`. The command `specset harness list` prints each tier's current model and the class it runs as. Antigravity is opt-in: it serves those tiers only after you add an account for it (`specset harness add agy --harness antigravity`); until then they run their model's class on Claude Code or Codex, or in the cloud with `harness fallback`. A model no account offers runs as its class (frontier, standard, fast) on a harness the machine has. Change a tier with `specset harness tier <tier> <model[:effort]>`, a class's model with `specset harness model <harness> <class> <model> [--effort e]`, or one run's with `agent serve --tier conversation=opus`. The conversation's Settings pins a class or one of the reported models per harness for that thread's own steps, plus a reasoning effort; children and helper calls keep the tiers. When the preferred accounts for a model are at their limits, `specset harness failover sameModel|any|off` decides where its calls go (default sameModel: other accounts with the same model; any: also the same class elsewhere); a call that already streamed fails instead and the next one goes elsewhere. A provider rate limit (HTTP 429) is waited out rather than failing the run: the server retries the call once the account's short wait passes (on another account if one has room), unless it already ran a native command or edit, which a retry could repeat; only every account being at its usage limit stops the run. An account its harness says cannot serve calls sits out the same way: a failed sign-in (a Codex login that stopped refreshing, a Claude Code login the provider refuses) or Claude Code cloud credentials that would not load for 5 minutes, an account on hold, an organization that must verify first or one that turned off Claude subscription sign-in for Claude Code for 30. The call moves to another account the failover setting allows, or to its tier's cloud model when the tier falls back there, unless it already streamed or ran a native command; the runner prints what to do (the sign-in command, such as `codex login` or `claude`, or where to appeal a hold) and tries the account again after the wait. A new sign-in is picked up without restarting `agent serve`, unless a Codex home switches to another ChatGPT account. A call whose input a harness refuses for its size (Codex caps a turn's input at 1,048,576 characters) is never retried there: it moves to another harness the failover setting allows, else to its tier's cloud model when the tier falls back to the cloud, else fails naming the cause. `specset harness fallback <tier|all> cloud` (or `agent serve --fallback analyst=cloud`) sends a tier's calls to Specset's cloud model, billed to the organization, instead of another provider's whenever no account here can serve its model (none offers it, or its accounts are at their limits or cannot serve calls); `local` is the default. `--concurrency` defaults to 5 (at most 16) and limits active model calls; tool and approval waits release their slot so even 1 can complete nested fan-out. `--maxThreads` defaults to 100 and `--maxRunSeconds` to 3600 per root authorization. `specset harness limits --concurrency 16 --maxThreads 300 --maxRunSeconds 43200` saves them in config.yml for every `agent serve` (a flag still wins for one run; `default` clears one; no flags prints them). Specset’s `--autoApprove` message setting controls tool approval; the thread's Permissions setting bounds native tools when they are on. Ctrl-C revokes the registration and stops queued/running descendants. A restart needs a new assignment. A lost native continuation fails visibly rather than replaying writes or switching to a cloud model.

**Specset models, sandbox on this machine (preview).** `agent serve --inference specset` serves no model call: every call of its threads runs on Specset's cloud models, billed to the organization as in a cloud conversation (web search included), with no harness account here. `--sandbox` lets this machine run code sandboxes instead of Specset's cloud: the runner's own, for the threads assigned to it, and one for each conversation whose creator chose this machine for its code in Specset Desktop (the conversation's **Code sandbox** → **This Mac**), whatever runs its model calls. Each is the local sandbox image (the agent-sandbox image with curl, git and the like, Python packages for survey data, drawings and 3D files, and pip and npm, which install into the sandbox's workspace when its network is open) in a container with no capabilities and a token of its own, reached only through this machine's loopback, started when an operation first needs it, stopped after 15 idle minutes (at most four run at once) and removed when `serve` stops; a conversation's workspace stays in a volume of its own. Where Apple's `container` is installed (Apple silicon, macOS 26 or later) it runs there, in a Linux VM of its own with no network interface but loopback, reached and reaching the proxy through sockets; otherwise in Docker, with a read-only root on an internal network behind a gateway. `--sandboxEngine apple|docker` (config.yml's `runner.sandbox.engine`) picks one. Apple's engine copies the image over from Docker the first time. `--sandboxFolder ~/data/site-survey` mounts folders read-only at `/mnt/local/<folder name>` (their paths here are never sent to Specset). While `serve` runs, the agent can also ask for a folder with a reason (`requestLocalFolder`), and a conversation's creator can add one (**Add a local folder…**): on macOS this machine shows its folder picker, and choosing a folder is the approval, closing the picker grants none. The sandbox then starts again with the folder mounted read-only (its workspace kept, once running commands finish); a folder that is, is inside or holds `~/.ssh`, `~/.aws`, `~/.config`, the keychains or other private stores is refused, so the home folder itself can't be granted. A folder granted to a conversation stays with it (Specset keeps its name; its path stays here, in `sandbox-grants.json` beside the runs directory), and a folder granted to the runner's own sandbox lasts until `serve` stops. A conversation's sandbox has its own network (**Allow web access**); `--sandboxNetwork open` lets the runner's own sandbox's commands reach public websites on ports 80 and 443 through a proxy in `serve`, which refuses this machine, its networks (a VPN's included) and link-local addresses and prints each host reached; each operation also tells Specset where its commands went (each host and port, how often, and any refusal), kept with Specset's record of the operation (default `none`, no network at all); `--sandboxImage` names another image (default `specbook-agent-sandbox-local:dev`, built in a Specset checkout with `yarn nx run cli:build && docker compose --profile agent-sandbox build && docker build -t specbook-agent-sandbox-local:dev docker/agent-sandbox-local`; Apple's engine copies a rebuilt image over again). The agent is told which tools the image has, from its `com.specset.sandbox.tools` label. Commands there may run up to 30 minutes. `config.yml`'s `runner.inference` and `runner.sandbox` (`enabled`, `network`, `engine`, `folders`, `image`, `maxTimeoutSeconds`) set the defaults. Organizations in CUI mode or with US data residency are refused, as for any local run.

Harness tool callbacks can only wait for results supplied by the server. Each job receives private harness configuration and a minimal environment, and no CLI login: a native session's commands reach no network, so project material comes through Specset tools. Claude shares the selected native credential store and its refresh lock. Codex uses an authentication-only native process to refresh the selected login, then supplies temporary access tokens to isolated inference sessions. Neither copies rotating refresh credentials into job homes. Settings, hooks, plugins and global MCP servers are excluded from inference sessions. Run `claude auth login` first if the harness reports authentication is required. The harness itself still runs as the local OS user, outside the seal its commands run in. Use a dedicated account or isolated host for untrusted project content; do not share this personal runner across users.

Use `specset agent runners list --json` to inspect your registrations.
Use `specset agent runners revoke <runner-id>` to stop and revoke one remotely, including an offline runner after a crash.
