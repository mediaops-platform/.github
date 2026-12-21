![MediaOps Platform](https://media-ops.net/assets/mediaops_banner_1920x640_dark.png)

# MediaOps Platform

MediaOps Platform is an agent-driven operating system for producing,
validating, publishing, and managing social media content.

**Latest release: [v0.9.0](#releases) — One story method for a video of any length, an Analyst that names the cause, and publishing that one platform cannot hold (2026-12-21)**

The project is designed to run with agent environments (Codex and Claude
Code currently supported). This repository contains the agent rules,
pipelines, runtime scripts, safe templates, and operator documentation. The
actual work is performed in the chosen agent environment with access to a
local workspace.

MediaOps is not only a content generator. It is a controlled production
workflow for:

- finding and preparing ideas;
- preparing post text, scripts, generated images, and video packages;
- assembling short-form videos;
- checking packages before publication;
- publishing or scheduling through supported platform APIs;
- reading back publication state;
- running controlled audience comment engagement cycles;
- archiving verified successful packages;
- keeping agent work reproducible through pipelines and task contracts.

The goal is to replace ad-hoc manual production with a structured agent system
where every role owns a clear part of the workflow and every handoff is backed
by files, reports, and rules.

## Why It Exists

MediaOps Platform is built for operators and small teams that produce content
regularly across multiple social platforms and want to:

- publish posts, Shorts, and Reels faster;
- reduce mistakes before API writes;
- repeat successful formats without rebuilding every step manually;
- split work between search, preparation, editing, QA, and publishing agents;
- keep routine audience replies accountable and logged;
- operate multiple platform accounts in the same system with per-account
  topic policy and per-destination routing;
- run locally, on a Cloudflare Worker, or with an optional VPS worker;
- switch between agent environments (Codex / Claude Code) without losing
  project state;
- keep secrets, runtime configuration, and production artifacts outside the
  repository;
- move the system to another machine or operator without carrying private local
  state.

## Main Advantage

The main advantage of MediaOps Platform is flexibility. The system is not locked
to one niche, one content style, or one publishing route.

An operator can adapt it to their own topics, accounts, editing style, post
format, platforms, and production rules without rebuilding the whole codebase
from scratch.

It is not a bot for a single niche. It is an adjustable content production
factory: the operator can change the niche, visual style, sources, scenario
rules, publication route, and connected agents for each project.

Any change can be ordered from Architect: a custom scenarist, a custom
copywriter, or a new role. Architect states what the change touches and what
it costs, then makes it.

## What Is Included

The repository includes:

- rules and pipeline files for all active agents;
- shared conventions for paths, contracts, states, and reports;
- approved runtime scripts for local and VPS execution;
- safe configuration templates;
- task-bus conventions;
- example task contracts;
- new-machine bootstrap logic;
- operator documentation;
- systemd examples for VPS services and timers;
- state schema and migration helpers.

Real work data, secrets, tokens, active runtime configuration, generated
packages, archives, VPN configs, and production state must live outside this
repository.

## System Requirements

### Supported Operating Systems

Local production targets — the same system, three workstations:

- **Windows 10/11** — the reference platform:
  - PowerShell 7 for UTF-8 and Cyrillic-safe command output;
  - Windows Task Scheduler for local delayed Instagram publishing;
  - Windows OpenSSH client when VPS mode is used.
- **macOS on Apple Silicon** (verified on an M2): Homebrew toolchain, MPS for
  torch-backed steps, POSIX roots.
- **Linux / Ubuntu 24.04** (verified): apt toolchain, CPU or CUDA torch per
  host, POSIX roots.

On macOS and Linux the scheduler-bound part of the local Instagram flow does
not register — those automations are Windows-only for now; everything else in
the production chain is the same code on all three.

VPS mode:

- Linux VPS with systemd;
- recommended OS class: Ubuntu LTS or Debian stable;
- SSH access as a normal user;
- sudo/root access only for explicitly approved package, service, or system
  dependency changes.

Not production targets:

- WSL is not a replacement for Windows Task Scheduler in the local Instagram
  flow;
- mobile operating systems are not supported.

Distributions and versions outside the verified pair (Ubuntu 24.04, macOS on
Apple Silicon) are expected to work through the same portable core, but are
not part of the verified matrix.

### Hardware

Minimum practical local setup:

- runs on CPU, with an optional GPU for acceleration;
- 16 GB RAM is a practical minimum for light workflows;
- 32 GB RAM or more is recommended for active video work;
- storage requirements depend on source video volume and archive retention, but
  tens or hundreds of GB are realistic for comfortable operation.

GPU acceleration is optional. If present, Architect should verify CUDA,
PyTorch, Florence-2, and any optional reframe tooling before enabling GPU mode.
Without a GPU, the system should continue through CPU mode and/or API fallback
where configured.

### Required Local Software

Baseline:

- An agent environment with file/shell access (Codex or Claude Code). Active
  production work, image generation, and long agent sessions may require a
  higher subscription tier;
- Git;
- Python 3.10-3.14 (3.12 or newer recommended);
- PowerShell 7 (Windows only);
- FFmpeg and FFprobe;
- yt-dlp;
- the bundled Python dependencies;
- local work and archive folders;
- active runtime settings seeded from a safe template;
- an external secrets and tokens folder outside the repository.

For video workflows:

- FFmpeg/FFprobe are required;
- yt-dlp is required for downloading source videos from supported URLs,
  together with a JavaScript runtime (deno) — without it yt-dlp silently
  resolves lower-quality formats;
- the YOLO weights file for the vertical reframe, placed once by the operator
  (the runtime never downloads weights);
- PySceneDetect and the bundled video dependencies;
- optional Florence-2 dependencies when the local visual-alignment provider is
  used;
- faster-whisper is optional for local transcription.

For the Cloudflare Workers (the Instagram backend, the shared-state bridge):

- Node.js 20+ and `wrangler` on the machine that deploys them; nothing of it
  runs locally at publish time.

For post workflows:

- the bundled post dependencies;
- image generation/processing access according to the active environment;
- WireGuard is optional when a VPN fallback is needed for source image
  retrieval.

For publishing:

- platform API credentials outside the repository;
- provider keys only for features the operator actually enables;
- API publishing can be disabled for platforms that should use manual-only
  publication.

### Required VPS Software

A VPS is OPTIONAL for Instagram since v0.5.0 — the Cloudflare Worker backend
publishes without a server of your own, and needs only a Cloudflare account,
Node.js and `wrangler` on the machine that deploys it. A VPS is still required
for 24/7 streaming (Video DJ) and remains supported for Instagram.

For VPS worker mode:

- Linux VPS with systemd;
- Python 3.10-3.14 (3.12 or newer recommended);
- Git or a deployed copy of approved runtime scripts;
- SSH server;
- required server-side secrets;
- systemd service/timer for the Instagram worker and status/reporting services;
- minimal Telegram bot/status service when the operator wants operational
  status through Telegram;
- network access to Meta/Instagram API and Cloudflare R2;
- enough space for temporary plan, log, and state files.

FFmpeg on the VPS is required only for server-side tasks that actually process
media there. The current Instagram VPS flow primarily uses the server as a
worker for staged media, plan state, API publish, and verification.

If the VPS is later used for heavier video processing or ready-video streaming,
choose a stronger server than the minimal worker instance.

## Supported Platforms

Current focus:

- YouTube Shorts / video publishing flow;
- Facebook video publishing;
- Facebook photo and text posts;
- Instagram Reels and feed posts through a Cloudflare Worker (the
  recommended backend, no server of your own), a VPS worker, or the local
  Windows flow;
- audience comment engagement through enabled Comment Agent platform profiles.

The system already includes:

- local operation mode;
- delayed Instagram publishing through a Cloudflare Worker with no server,
  or through a minimal VPS worker;
- basic Telegram bot/status service support for operational state;
- R2 as temporary staging for Instagram media;
- read-back and sync-back after publishing;
- platform delete/reconciliation flow with explicit destructive confirmation.

Platforms are connected through runtime configuration. The repository must not
contain real account names, API tokens, OAuth secrets, public IDs, server IPs,
or private operator paths.

## How It Works

```mermaid
flowchart LR
    Operator["Operator"] --> Orchestrator["Orchestrator"]
    Operator -.-> Architect["Architect"]
    Orchestrator --> Search["Search Agent"]
    Orchestrator --> Copywriter["Copywriter Agent"]
    Copywriter -.-> Orchestrator
    Orchestrator --> Post["Post Agent"]
    Orchestrator --> Scenario["Scenario Agent"]
    Scenario --> Video["Video Agent"]
    Orchestrator --> QA["QA Agent"]
    QA --> Publisher["Publisher Agent"]
    Publisher --> Platforms["YouTube · Facebook · Instagram"]
    Orchestrator --> Comment["Comment Agent"]
    Comment --> Platforms
    Platforms --> Analytics["Analytics Agent"]
    Analytics -.-> Orchestrator
    Operator -.-> Designer["Designer Agent<br/>covers on request or by default"]
    Designer -.-> Operator
    Designer -.-> Publisher
    Operator -.-> VideoDJ["Video DJ Agent"]
    VideoDJ --> Platforms
```

Core principles:

- pipeline is law: agents do not improvise outside their pipeline;
- task contracts: handoffs are written as machine-readable JSON contracts;
- role boundaries: every agent owns only its own part of the workflow;
- QA gate: ready packages are checked before Publisher when the execution mode
  requires it;
- gates as records: every approval the operator gives is a recorded gate with
  what was shown and what was answered, and a contract cannot close without the
  approvals it requires;
- explicit platform scope: Instagram and other platforms are not silently added
  by vague "all platforms" wording;
- runtime separation: the repository contains source rules and scripts, while
  production data lives in runtime, work, and archive roots.

## Cloud Central State

One shared state, several machines. The state of the system — what was
published and where, which sources were seen, the comment history, the
analytics playbook, the contract ledger and the slot calendar — leaves the
local file and moves into a small cloud database behind a service of your own.
Each machine you set up produces content against the same history.

```mermaid
flowchart TB
    Main["Main machine<br/>switches modes, backs up,<br/>runs the schedulers"]
    Bridge["Bridge<br/>your Cloudflare Worker"]
    DB[("Shared state<br/>Cloudflare D1")]
    M1["Machine 1<br/>Windows"]
    M2["Machine 2<br/>macOS"]
    MN["Machine N<br/>Linux …"]
    Main <--> Bridge
    DB <--> Bridge
    Bridge <--> M1
    Bridge <--> M2
    Bridge <--> MN
```

How it holds together:

- **one door.** No agent opens the database. Every runtime asks the same
  entry point, and that entry point decides whether the answer comes from the
  local file or from the shared one. Nothing in an agent changes when the mode
  changes;
- **machines never talk to each other.** The state is the only thing they
  share. A machine is known by its hostname and carries one role: the main
  machine switches modes and takes the backup, a secondary one only produces;
- **two machines cannot make the same slot.** A publication slot and a
  contract id are taken under a lease; the second machine is refused with the
  reason and the name of the machine that holds it;
- **a machine joins with a bundle and leaves by a checklist.** The bundle
  carries the prepared config, the secrets, the profiles and the assets; the
  closeout proves nothing is left open, packs everything the operator carries
  away, deletes the secrets on that machine and marks it closed — the roster
  keeps the row as history;
- **the way back is one command.** The state returns to a local file, verified
  row by row, and the machines that were closed stay in the record.

Local mode remains the default: one machine, no network, nothing to pay for.
The shared mode is switched on when a second computer should produce content
against the same history, and it is switched off the same way.

## Project Maturity

MediaOps Platform is currently a private pre-release / production foundation.

Already available:

- baseline agent architecture;
- production pipelines for active roles;
- task-bus workflow;
- Facebook post/video flow;
- Post Agent profile-extension foundation;
- YouTube video flow;
- Instagram publishing through a Cloudflare Worker, a VPS worker, or the local
  Windows flow;
- Comment Agent base/profile engagement foundation;
- config-gated Analytics Agent performance feedback;
- config-gated Video DJ 24/7 streaming (encoder + watchdog + FB rolling lives);
- QA gate;
- release sanitization;
- bootstrap foundation;
- approved runtime scripts;
- duplicate-history gate as a runtime command over the state database and
  every package, read back by the package finalizer;
- session identity and handoff between agent sessions, with the executor
  (environment, model, effort) recorded in every completion report;
- scheduled Instagram token refresh on Windows, macOS and Linux with a health
  file and Telegram alerts;
- settings in the state database, written with a version check so two writers
  never overwrite each other;
- the contract chain in the ledger: a contract is claimed, a stop is recorded
  with a code, every approval is a gate with the operator's own words, the
  Orchestrator accepts the result, and a wrong result becomes a tracked repair
  contract;
- platform token health, a read-back of whether a day's publications are live,
  channel metrics in one read, and a secrets report that shows presence without
  values;
- Designer covers by default per account (optional), set on the platforms by
  the Publisher after the approval;
- the page's first comment under videos and posts, the AI label on every
  platform, news as posts or as cards per page, and an optional funds check
  before an order;
- montage effects per account (transitions, loop seam, source sound; all
  opt-in) and voice settings per item;
- one story method for the text and the picture of a video at any length;
  reviews of every video that name who did not hold which rule, and a
  permanent knowledge base the authors get with their contracts;
- independent platforms: one taken off a slot without holding the others, an
  unpublished scheduled post released, a large video uploaded in parts; old
  rows of the state cleared by terms;
- YouTube spam tracking (optional) and a topics chart of the page's photo posts
  that the card agents read;
- updates taken by Architect from the update branch `main` into the working
  branch `dev` with the client's agreement.

In development, not part of this release:

- **Desktop application.** A desktop console for orders, gates and settings is
  being built on the same state database. Everything in this release runs from
  the agent chats.

Practically, this means:

- the system can be used by an operator who understands the workflow;
- new operators should start with Architect bootstrap and dry-run checks;
- production publishing should not start before runtime config, credentials,
  and platform access are configured;
- integrations can be disabled or run manual-only when credentials or VPS are
  not configured.

## Releases

### v0.9.0 — One story method for a video of any length, an Analyst that names the cause, and publishing that one platform cannot hold (2026-12-21)

This release changes how the platform writes a video and how it learns from
its videos. No new roles; thirteen active agents. The desktop application is
in development and is not part of this release.

- **One story method for every video.** The text of a video of any length is
  built the same way: the first words make the viewer want to know one thing,
  every next part gives something and pulls into the following one, and the
  last sentence gives what the opening promised. Before writing, the writer
  names three angles of the material and takes the one most interesting about
  the subject. The editor reads the same method and builds its half of it -
  the first frame, the picture under each part, the answer on screen - so the
  words and the montage tell one story. The separate method for long texts is
  removed.

- **An Analyst that says what did not work and whose it was.** Every
  published video is reviewed against the story method: where the viewers
  left, which sentence and which frame stood there, and who did not hold
  which rule - the writer, the editor, the source, the topic, or nobody. The
  reviews of a week become a short permanent knowledge base of what to do and
  what not to do, and each author gets the base and its own reviews with
  every contract, so the same mistake is not made twice.

- **Platforms publish independently.** A failure on one platform holds
  neither the others nor the next steps of the video; one platform can be
  taken off a slot and put back, and the day closes on the platforms that
  went out. A scheduled Facebook post the platform did not publish at its
  time is released as it stands, with no second post.

- **Large videos go to Facebook in parts.** A file too large for one request
  is uploaded in parts by itself, and the AI label of a Facebook video waits
  until the platform has processed the video.

- **Covers.** A finished video supplied by the operator gets a cover too; a
  cover follows its video to a platform placed later; a 16:9 cover comes from
  the image generator whole, its text included, and is checked letter by
  letter.

- **Montage.** Cuts stay on the words: the parts of the edit add up to the
  length of the voice file. A clip's edges carry no frames of the
  neighbouring shot, and the vertical frame opens to the full height before
  it falls back to a fitted frame.

- **The state cleans itself.** Old comment history and search candidates that
  expired long ago leave the database by terms the installation sets; a
  cleanup can be turned off.

- **Contracts and gates.** A contract in work is not rewritten by messages -
  new material is a new contract - and taking one slot off a gate keeps the
  approvals of the others.

### v0.8.2 — Maintenance release: covers set on the platforms, news as cards, the first comment on Facebook, and a funds check before an order (2026-12-11)

- An approved cover is set on the YouTube and Facebook videos by the
  Publisher, and the manual upload of a cover is removed. A page's news goes
  out as posts or as cards; the page writes its own first comment under
  Facebook posts and Reels as well as under YouTube videos; an optional funds
  check holds the contracts that would spend a paid provider under its
  minimum; AI-made pictures and footage are labelled on every platform; the
  search pool drops stale rows and checks a story against the page's earlier
  cards by its subject.

### v0.8.1 — Maintenance release: videos without a voice-over, approvals that hold, and the rules review (2026-11-26)

- A video can be made without a voice-over and without music - both are
  switches of the installation, of an account and of one order - and is then
  approved by its shot plan; the editor checks every clip on a storyboard
  before the render. At a gate only what the operator named is approved, a
  slot is moved or cancelled without manual clean-up, and each contract works
  by the settings it was handed. Every script prints on a console of any code
  page, and about ninety remarks from the roles' review of their own rules
  are in.

### v0.8.0 — Intermediate platform release: fixes and groundwork for the desktop application (2026-11-12)

- The content language became a setting of the account, Russian or English;
  a horizontal 16:9 video became a format of its own beside vertical Shorts;
  the installation on a clean machine is led by the Architect up to a
  readiness report drawn role by role. Settings are written safely from any
  machine, every approval and every contract is a record, all content checks
  happen before publication, and the `deep` execution mode and the FLUX image
  provider were removed.

### v0.7.1 — Stable Ground: settings, sources and publication moves in the state database (2026-09-22)

- Settings moved into the state database and are read at the point of use on
  any machine, with only the machine's own layer left in its file. Every
  source the system used is recorded, so a repeat is refused before anything
  is written; a publication already on the platforms is moved in one command
  and read back; two execution modes share one QA gate; and narration keeps
  its alignment through every local edit.

### v0.7.0 — Cloud Central State: one shared state for several machines (2026-09-12)

- The state left the local file for a shared database behind a service of the
  operator's own (Cloudflare D1), so several computers work on one history,
  one slot calendar and one duplicate record at once: a machine joins by
  bundle and leaves by checklist, two machines never make the same slot
  because contracts and slots are leased, the duplicate gate is one rule for
  every card format, the analyst writes into the shared state, narration
  prose flows and a sentence patch cuts only in silence. See
  [Cloud Central State](#cloud-central-state).

### v0.6.1 — The session knows itself, the duplicate gate is a command, and the rulebook drops its history (2026-09-05)

- An agent session knows itself: it carries an identity, reads its own
  context-window occupancy instead of guessing, and hands over cleanly.
  The duplicate gate became a runtime command over the state and every
  package; Facebook posts leave a state row; Instagram tokens refresh
  themselves weekly; and the rulebook keeps its rules and drops the dated
  history of the incidents that shaped them.

### v0.6.0 — The portable core: Windows, macOS, and Linux run the same system (2026-08-29)

- The operator workstation stops being a single platform: Windows, macOS and
  Linux run the same system from the same repository. Montage execution
  became a switch whose default spares the operator's machine, the three
  canonical result shapes stopped drifting, and a cover plate no longer
  buys a paid image generation.

### v0.5.0 — Serverless Instagram, image generation as configuration, an archive that deletes only what it filed (2026-08-20)

- Instagram publishes without a server of your own, through a third backend.
  Which image provider runs is configuration rather than code; archive
  closeout deletes only what it filed; publication evidence has to be about
  the file being published; and search stopped narrowing before it looked.

### v0.4.2 — The environment doctor runs again, montage fixes, engaged views (2026-08-12)

- The environment doctor was dead and nobody knew — it now runs and reports.
  Six montage defects that were being worked around by hand are fixed,
  `engagedViews` is collected, first-run setup asks before it installs, and
  operator instructions carried in a contract stopped being optional.

### v0.4.1 — Profile post formats, search retrieval rules, corruption fixes (2026-08-09)

- Profile-backed post formats reached production: message ceilings, evidence
  levels and the binding gate. Search retrieval is specified rather than
  described, `excluded_domains` rejects per account before ranking, six
  silent-corruption paths are closed, and handoff prompts are three lines.

### v0.4.0 — Designer + Copywriter roles, long-form Type 1, closeout runner (2026-07-31)

- Two new roles: the Designer for video cover art on request, and the
  Copywriter mining donors into a topic registry for a new video family.
  Plus long-form scenario method, per-category search pools, a deterministic
  archive closeout runner and a subject-lock vertical reframe.

### v0.3.0 — Video DJ Agent + publish-now (2026-07-02)

- The Video DJ Agent: a config-gated, out-of-band 24/7 stream. Plus
  publish-now for a ready package, Instagram failed-slot recovery, and a
  shared slot-cancellation convention across the roles that touch a slot.

### v0.2.0 — Analytics Agent + search rewrite (2026-06-26)

- The Analytics Agent: a config-gated, out-of-band pass that reads platform
  metrics and writes a playbook the producers read before Type 1 and Type 2
  work. Plus a search rewrite with enforced source-domain diversity and
  deterministic validation gates between Scenario and Orchestrator.

### v0.1.2 — Scenario/Video Agent split (2026-06-19)

- The video edit agent splits into two roles: the Scenario Agent owns the
  story, the narration and the voiceover; the Video Agent owns the montage
  and the render. The factory becomes the single source of contracts.

### v0.1.1 — Multi-account video publishing (2026-06-12)

- One machine runs several brands: per-account channel, page, title suffix,
  playlist map, branding, music and voice, with an account-first archive
  layout. Plus a contract for publishing an operator-supplied finished video.

### v0.1.0 (2026-06-08)

- Initial release: generic core, new-machine onboarding setup-driver,
  production-secret protocol.

## Repository Structure

- `AGENTS.md` - common rules for all agents.
- `pipelines/` - source-of-truth workflow files for agent roles.
- `conventions/` - shared path, state, contract, and reporting conventions.
- `rules/` - specialized shared rules.
- `policies/` - repository-wide technical and dependency policies.
- `checklists/` - production-scoped checklists referenced by role pipelines.
- `runtime/approved/` - approved runtime scripts that may be deployed into the
  active runtime folder.
- `runtime/assets/` - bundled runtime resources (fonts, etc.).
- `runtime/systemd/examples/` - VPS service and timer examples.
- `runtime/cloudflare/` - the Cloudflare Workers: the Instagram backend and the
  front of the shared state database.
- `settings/` - safe configuration templates.
- `examples/` - task contract, environment, and toolchain examples.
- `requirements/` - Python dependency manifests.
- `readMe/` - operator documentation.
- `docs/architecture/` - notes for working, shipped features only; never
  drafts or future designs.
- `state/` - safe state schema/templates (canonical state DB schema).
- `tools/` - development or migration helper tools.
- `tests/` - the test suite for the approved runtime scripts.

`readMe/` helps the human operator, but it does not replace the pipelines. For
agents, the source of truth remains `AGENTS.md`, the role pipeline, the task
contract, and the active runtime config.

## Configuration Model

MediaOps separates repository source from active runtime.

In the repository:

- rules;
- pipeline files;
- templates;
- approved runtime scripts;
- documentation;
- safe examples.

In active runtime:

- the settings: documents in the state database, changed with one command that
  checks the version it edits, plus each machine's own layer in a local config
  file (roots, tools, device choices);
- real work/archive paths;
- real destination mappings;
- task bus;
- generated packages;
- logs/state/reports;
- deployed runtime scripts.

In archive/secrets:

- API credentials;
- OAuth tokens;
- R2 credentials;
- provider keys;
- historical published packages;
- durable state.

This separation lets the same repository release be deployed on another machine
or for another operator without carrying private accounts, IPs, tokens, or local
paths.

## Deployment Modes

Every mode below runs from the agent chats. The desktop application is in
development and is not part of this release.

### Local Only

The operator works on one machine (Windows, macOS or Linux). This is suitable for content
preparation, manual control, and publications that do not need an autonomous
server-side worker.

### Local + API Publishing

Content is prepared locally. Publisher Agent uses platform API credentials for
publishing or scheduling. This requires correctly configured external
secrets/tokens.

### Local + Windows Scheduler

Used for local delayed Instagram flow. Windows Task Scheduler is a trigger-only
mechanism and does not replace Publisher or Orchestrator logic.

### Local + Cloudflare Worker

The local machine prepares the Instagram plans and stages the media; a
Cloudflare Worker publishes at the slot and verifies, with no server to rent.
This is the recommended Instagram backend.

### Local + VPS Worker

The local machine prepares plans and staging. The VPS worker handles delayed
Instagram publishing, verification, and cleanup. A sync-back task returns the
final state to local runtime.

In the current foundation version, VPS support already includes the minimal
working contour: Instagram worker, status/reporting service, and a Telegram
bot/status interface for operational control, plus optional 24/7 live
streaming to YouTube and Facebook through the Video DJ agent. Publishing ready
long-form videos to YouTube and Facebook through a VPS worker remains a planned
direction.

### Several Machines On One Shared State

The state leaves the local file for a shared database behind a Cloudflare
Worker of your own. One machine is the main one: it switches modes, takes the
backup and runs the schedulers; the others produce content exactly like it,
against the same history. See [Cloud Central State](#cloud-central-state).

### Manual-Only Publishing

If API publishing is not needed or credentials are not configured, the system
can prepare publish-ready packages while the operator publishes manually. The
Publisher Agent for that platform can be disabled or limited.

## Agents

### Architect

Architect owns architecture, pipelines, approved runtime scripts, operator
documentation, release preparation, and safety of changes.

It can:

- assess new functionality for risk, cost, and production impact;
- change pipelines and repository source of truth;
- prepare bootstrap/new-machine flows;
- fix approved runtime scripts;
- run readiness/smoke checks;
- prepare release and distribution repository work;
- take an update from the update branch into the client's working branch only
  after the client agrees, saying what the release brings and what it touches;
- answer a request for a custom role, scenarist or content type with a path of
  adaptation, stating what the change touches and what it costs;
- keep secrets and local operator values out of the repository.

Architect must not run production publishing, recovery, archive, VPS changes,
sync, or sudo/root work without explicit operator instruction.

### Orchestrator Agent

Orchestrator owns the production route.

It can:

- turn operator requests into agent tasks;
- choose the required agents;
- create task contracts;
- track gate transitions;
- return packages for narrow fixes after QA failure;
- run every content check before the Publisher contract is issued (in `fast`
  it is the QA itself) and prepare Publisher-ready handoffs;
- accept a finished result, or turn a wrong one into a tracked repair contract;
- take one platform of a video off its slot on the operator's word, and put it
  back;
- close successful packages through archive flow.

Orchestrator should not do specialized agent work itself.

### Search Agent

Search Agent owns default post/news discovery. Operator-specific discovery
workflows are separate, stored outside the repository under the runtime work
root.

It can:

- find news and articles for post production;
- prepare readable candidate lists;
- check basic source quality;
- update search/news cache through approved runtime paths;
- stop safely when a custom Search Agent has no bound discovery profile.

Search Agent does not publish and does not modify runtime settings. Custom
profiles are runtime extensions created by Architect on operator request, not
default repository roles.

### Copywriter Agent

Copywriter Agent turns operator-supplied donor videos into a reusable topic
registry in the state database: category, cut range, approximate duration,
whether the source has usable voice, and a narration-ready context brief.

It works in two modes: an out-of-band registry fill on an operator-provided
URL, and a serve step that hands a set of approved topics to the production
chain on an Orchestrator contract. The agent never publishes and never edits
video.

### Post Agent

Post Agent owns Facebook photo and text post packages. It ships with a default
news-post format; optional operator-specific preparation formats are stored
outside the repository under the runtime work root.

It can:

- prepare final post text;
- generate images for posts through connected AI services, including a whole
  card poster with its text drawn from a reference card or a real photo, and a
  column format for Facebook's three-image layout;
- use and process source visuals when the workflow requires them;
- apply readable text overlays;
- run text preflight before image generation, including semantic review,
  morphology, stress marks, abbreviations, numbers, and pronunciation risks;
- prepare a package for QA/Publisher;
- follow hashtag, overlay, and publication metadata rules.
- stop safely when a profile-backed task has no bound extension.

The result is a ready post package, not the publication itself.

### Scenario Agent

Scenario Agent owns the text and voice side of video content: it understands the
source, writes the narration and gives it a voice. It produces no clips and does
no vision work.

Every text it writes from a subject follows one story method, at any length,
shared with the Video Agent: the first words make the viewer want to know one
thing about the subject of the video, each next part gives something new and
keeps that question open, and the last sentence answers it. A longer video
holds more of the story, not another method.

It can:

- understand the source (title, description, transcript, web) before writing;
- name three angles of the material, choose the most interesting one, and
  write the narration text by the story method (Gate 1);
- mark a stress only where it is due; its own marks are checked before the
  paid voice call and named under the text at the gate;
- generate the ElevenLabs voiceover and alignment, and get audio approval (Gate 2);
- for a video ordered without a voice-over: write a shot plan instead of a
  script and get it approved;
- show at the audio gate exactly the text that went to the voice provider, and
  make another take with the voice settings changed for one item;
- prepare video package metadata;
- for Type 2 Reference Remake: transcribe the reference and adapt the
  narration in the account's content language;
- for Type 3 Revoice: transcribe the source and adapt a voiceover in the
  account's content language for an existing video while keeping its visual.

With every contract it claims it gets the Analyst's knowledge base and its own
part of the week's reviews. Scenario Agent does not select clips, cut, frame, or
render — that is the Video Agent's responsibility.

### Video Agent

Video Agent owns editing and final render, and is the sole owner of vision work.
It builds the picture's part of the same story method the Scenario Agent writes
by: a first frame that already moves, a new picture under each part of the
story, and the answer shown at the end.

It can:

- run scene detection and build contact sheets;
- select clips and build the clip map (said = shown), and cut the clips;
- frame/reframe (including scale-to-fit vertical);
- lay the clips out on a storyboard and check every frame before rendering;
- mix the approved narration audio with the cut video, or keep the source's
  own sound when the video has no voice-over;
- add music when it is switched on, branding, and final visual elements;
- apply optional montage effects per account: soft transitions where the shot
  really changes, a loop seam for a video that restarts cleanly, and the
  source's own sound under the voice;
- refuse a montage shorter than its narration before rendering, and keep the
  cuts on the words: the parts of the edit add up to the length of the voice
  file;
- check duration, framing, readability, and metadata cleanup;
- present the rendered candidate for final review (Gate 3) and prepare the final
  video package for QA/Publisher.

For Type 2, Video Agent assembles a near-remake from the reference match map
(local CLIP content-matching) rather than turning the task into free montage.

Supported video montage types:

- Type 1 Manual - the operator does the final montage from the prepared clip
  package; agents stop at package preparation.
- Type 1 Automontage - a short video assembled by Video Agent from the prepared
  clips and edit map around approved narration, with vertical framing, music,
  branding, and final render.
- Type 2 Reference Remake - a new video built from the structure and pacing of a
  reference video, replacing its visual sequence with the operator's own sources
  (reference frames are never reused).
- Type 3 Revoice - an existing video re-voiced with new narration in the
  account's content language (original audio replaced, visual kept); routed to
  Facebook video and Instagram Reels only, not YouTube.
- Type 4 Source-Cut - a segment cut from a donor video against a topic served
  from the Copywriter registry, with its own narration, framing, music, and
  branding; reused footage routes to Facebook video and Instagram Reels only,
  not YouTube.

### Designer Agent

Designer Agent owns video cover art end to end: YouTube preview `16:9` and
Shorts thumbnail `9:16`.

It runs on the operator's request, or right after a video is published when
covers by default are turned on for the account (videos that go only to
Facebook included); a finished video supplied by the operator gets a cover the
same way. It produces one variant per video and stops at an approval gate before
the task closes. A vertical cover follows a binding plate template and
live-validated safe zones; a 16:9 cover comes from the image generator whole,
its text included, and is read back letter by letter. The role does not montage,
publish, or touch post packages: an approved cover is set on the YouTube and
Facebook videos by the Publisher, also on a platform the video reaches later.

### QA Agent

QA Agent owns package validation before publication.

It can:

- validate machine-readable contracts;
- check required artifacts;
- check package metadata and routing;
- catch blockers before Publisher;
- run pre-Publisher QA in balanced mode;
- return a pass result or a narrow blocker list.

QA Agent should not run heavy media operations unnecessarily and should not
replace the editor or montage agent.

### Publisher Agent

Publisher Agent owns publication, scheduling, and read-back.

It can:

- validate Publisher task contracts;
- publish or schedule through supported runtime scripts;
- perform platform API verification;
- work with Facebook video/photo posts;
- work with YouTube video flow;
- work with Instagram through the Cloudflare Worker (recommended), the VPS
  worker, or the local Windows flow;
- retry a refused YouTube call instead of stopping, so one failed slot stops
  only itself; a platform that failed holds neither the other platforms nor
  the next steps of the video;
- skip a platform taken off a slot, and release a scheduled Facebook post the
  platform did not publish at its time, as it stands;
- upload a video too large for one request to Facebook in parts;
- set approved covers on published or scheduled videos and read them back;
- post the page's first comment and set the platform's AI label where the
  package says the content is AI-made;
- write reports;
- refuse destructive platform actions without explicit confirmation.

Publisher Agent should not patch production packages in place when that would
violate the pipeline. On blocker, it reports and stops.

### Comment Agent

Comment Agent owns routine audience engagement for supported comment platforms.

The role is split into:

- shared Comment Agent base rules for scan, de-duplication, reply selection,
  moderation vocabulary, and reports;
- platform profiles that provide API-specific fetch, auth, state, and
  moderation mappings.

Current executable platform profiles:

- YouTube comments for operator-owned channels.
- Facebook Page comments for operator-owned Pages.

Active runtime config controls participation per account and platform. A
platform profile that is disabled, missing, or unsupported must block before
API calls.

It can:

- fetch recent comments through a supported platform profile;
- compare fetched comments against local state;
- reply to useful comments when the task contract allows automatic replies;
- match reply language to the comment language when clear;
- record comment and action state in the local database;
- report moderation candidates;
- run hard-rule comment-level moderation only when explicitly enabled per
  destination in the active runtime config. Author bans are a separate opt-in
  policy only when a platform profile supports them;
- on YouTube, when spam tracking is turned on for the account (optional), ban
  spam authors and comment campaigns by itself, without asking; a YouTube ban
  cannot be undone through the API;
- find replies addressed to the channel deep in older threads and answer them;
- leave an audit row for every moderation action.

Comment Agent does not publish videos, schedule content, change metadata, pin
comments, archive packages, touch VPS/R2 state, or edit repository files.

### Analytics Agent

Analytics Agent is the optional, config-gated agent that learns from the
published videos. It runs out of band like Comment Agent: no task contracts,
never in the production task chain, and active only when `analytics.enabled`
for the account.

It can:

- review each matured video second by second against the story method: where
  the viewers left, which sentence and which frame stood there;
- name the culprit of a review - the writer, the editor, the source, the
  topic, or nobody - with the rule that was not kept and the evidence;
- keep the reviews for a week and fold what they teach into a short permanent
  knowledge base of what to do and what not to do;
- hand the knowledge base, and each role's own part of the week's reviews, to
  the Scenario Agent and the Video Agent when they claim a contract - as
  recommendations, not as new gates;
- report each pass to the operator, and write advisory findings to the local
  state database and an optional Google-Sheets export (off by default);
- keep a weekly chart of Facebook post topics by engagement that weights the
  choice of the next card topics (optional);
- read channel metrics in one pass.

Analytics Agent is advisory only: it never publishes, schedules, deletes, edits
pipelines, changes metadata, or creates hard blockers. A finding becomes a rule
only when the operator decides it.

### Video DJ Agent

Video DJ Agent owns optional, config-gated 24/7 streaming. It runs out of band
like Comment Agent: no task contracts, never in the production task chain, and
active only when `streaming.enabled` for the account.

It can:

- drive a deployed server-side streaming engine (encoder + watchdog + Facebook
  rolling supervisor) via service commands — YouTube continuous and Facebook
  rolling/one-shot lives;
- manage playlists and stream queues through a shared queue convention,
  including operator-remembered playlists;
- collect stream titles/descriptions from the operator when going live;
- report stream health and rollovers.

Video DJ Agent never provisions infrastructure and never re-implements the
streaming engine: the VPS lifecycle belongs to Architect, and the engine is
approved runtime deployed to the server. Music/content rights are entirely the
operator's responsibility.

## Features

### Posts

- Facebook photo and text post package preparation;
- image generation for post visuals;
- text overlays;
- Facebook hashtags;
- an optional weekly topics chart from Analytics that weights the next card
  topics;
- QA before publishing;
- publication through the approved runtime publisher.

### Text Preparation

- morphological and editorial preflight before image generation, scripts, and
  narration;
- stress-mark and pronunciation-risk checks;
- simplification of complex technical identifiers when that reduces TTS risk;
- preserving normal spelling for brands, models, and common names when TTS
  handles them correctly;
- preparing text so image, narration, and publication caption work as one
  package.

### Video

- Shorts/Reels production workflow;
- multiple montage types;
- TTS/narration handling;
- source maps;
- clip plans;
- reframe/crop;
- optional montage effects per account: transitions, loop seam, the source's
  own sound under the voice;
- sources converted to H.264 in place on arrival;
- metadata cleanup before publishing;
- YouTube/Facebook/Instagram routing;
- immediate publication (publish-now) on every platform in scope — no
  schedule, no durable plan, no VPS worker.

MediaOps helps organize and assemble videos, but it does not guarantee the same
quality for every niche. Final quality depends on source materials, topic
complexity, editing style, available hardware, connected APIs/providers, and
how well the operator adapts the rules to the niche.

### Instagram VPS Flow

The recommended Instagram backend is the Cloudflare Worker (see
[Deployment Modes](#deployment-modes)); the VPS flow remains supported:

- durable Instagram publish plan preparation;
- media staging to R2;
- deferred VPS worker publication;
- sync-back after slots;
- wake-up driver through the approved helper;
- protection against treating a pending JSON file as a real monitor;
- failed-slot recovery: immediate republish handoff plus verified R2 staging
  cleanup with DB resolution states, so recovered slots stop flagging as
  failures on status surfaces.

### VPS And Telegram Operations

- minimal VPS worker support for Instagram flow;
- server-side status/reporting service;
- Telegram bot/status interface for viewing plan and task state;
- sync-back from VPS state into local runtime;
- optional 24/7 streaming services (encoder + watchdog + FB rolling
  supervisor) driven by the Video DJ agent;
- foundation for future server-side workflows.

### Comment Engagement

- shared Comment Agent base convention plus platform profiles;
- scheduled cycles for enabled comment profiles with local de-duplication by
  comment ID;
- automatic replies when the task contract allows them;
- report-only moderation by default; auto-moderation for exact comments is
  per-destination and gated by explicit operator authorization stored in the
  active runtime config;
- durable local records for scan runs, threads, comments, and actions;
- language-aware replies without exposing internal pipeline details;
- optional YouTube spam tracking: spam authors and comment campaigns banned
  without asking, with an audit row for every action;
- replies addressed to the channel found in older threads;
- current executable profiles: YouTube comments and Facebook Page comments;
  additional platform profiles require Architect implementation before use.

### Operations

- task bus;
- the contract ledger: claimed, stopped with a code, accepted or repaired;
- completed/failed reports;
- read-only health views: secrets present (never their values), platform token
  health, the models and voices each provider offers, and the day's
  publications as the platforms show them;
- archive closeout;
- environment doctor;
- clean-machine bootstrap;
- optional VPS services;
- Telegram/status bot support through runtime tools.

## Task Lifecycle

Typical production flow:

1. The operator gives a task to Orchestrator.
2. Orchestrator defines the format, platforms, execution mode, and required
   agents.
3. Search Agent finds sources or topics when needed.
4. Post Agent prepares the post package; for video, Scenario Agent prepares the
   narration text and voiceover (or a shot plan when the video has no
   voice-over), and metadata.
5. Video Agent edits and assembles the final video when the task is video-based.
6. QA Agent checks package, metadata, and contracts.
7. Orchestrator creates a Publisher task only after QA passes (`balanced`)
   or, in `fast`, after its own inline preflight passes.
8. Publisher Agent publishes or schedules and writes a report; a platform
   that failed is reissued alone and holds no other.
9. Orchestrator accepts the Publisher's result; when covers are ordered, the
   Designer's approved covers go to the platforms through one more Publisher
   contract.
10. Orchestrator closes and archives the successful package after the required
    verification - once every platform of the slot is placed or taken off.

Comment cycles are separate engagement closeouts. They can be scheduled by
Orchestrator or Architect after publication, but they are not a publication gate
and must not change video metadata or archive state.

When a blocker appears, the agent writes a report and returns the task for a
narrow fix. The system should not invent success or publish before the required
gate.

## Execution Modes

- `balanced` - default mode for normal production work.
- `fast` - only when explicitly selected by the operator; choosing `fast` plus
  the normal publish confirmation is the authorization, and Orchestrator's
  inline preflight replaces the QA Agent.

## Readiness Checklist

Before production work:

- Architect initialization;
- environment doctor;
- config validation;
- toolchain validation;
- secrets/tokens presence check without printing values;
- role-specific readiness for needed agents;
- dry-run or test package without publishing;
- explicit platform scope before the first publication.

For release/distribution work:

- leak scan for real accounts, IPs, local paths, and secrets;
- JSON template validation;
- Python compile for approved runtime scripts;
- sync-back contract dry-run when Instagram VPS flow is enabled;
- README/operator documentation review;
- check that active runtime config was not committed.

## Local Mode And VPS Mode

Local mode is suitable when the operator:

- wants to control publication manually;
- uses Windows Task Scheduler;
- does not want to maintain a server;
- works with platforms where local execution is enough.

Autonomous delayed Instagram publications need no VPS: the Cloudflare Worker
backend publishes at the slot with no server.

VPS mode is useful when the operator:

- wants delayed Instagram publications through the VPS worker backend;
- plans to run a stable background worker;
- wants status/sync-back without manually watching every slot;
- may later need heavier server-side workflows.

If the VPS will be used for ready-video processing or streaming, choose a
stronger server than the minimal worker setup.

## What This Project Does Not Do

MediaOps is not:

- a SaaS web dashboard out of the box;
- a fully autonomous system without an operator;
- a way to bypass platform rules;
- a guarantee of monetization;
- protection against account blocks, copyright claims, or API policy changes;
- a secret storage system;
- a universal non-linear video editor;
- a replacement for human judgment in difficult niches where taste, editing,
  and manual review matter.

The system reduces routine and mistakes, but the operator remains responsible
for platform scope, rights to materials, publication quality, and platform
policy compliance.

## Costs And External Services

Actual cost depends on enabled integrations.

Potential paid components:

- VPS;
- Cloudflare R2 or another object storage provider;
- OpenAI/API providers;
- ElevenLabs or another TTS provider;
- video generation providers;
- paid VPN;
- paid proxies or extra tools;
- platform developer/business verification costs where applicable.

Before a new feature is enabled, Architect should assess:

- API support;
- permissions;
- direct and indirect cost;
- production-flow impact;
- secret safety;
- maintenance complexity;
- rollback plan.

## Roadmap

The platform evolves like a content operating system:

- **Codex SDK / Claude Agent SDK integration** (in development) — agents coordinate automatically: the operator sets a task and gets the result.
- **A desktop application for Windows, macOS and Linux** (in development) — the same system with an interface of its own, built on that SDK: the operator sees the queue, the gates and the day instead of a chat.

## Security

The repository must not contain:

- API tokens;
- OAuth secrets;
- real `.env` files;
- private VPN profiles;
- real server IPs;
- private SSH paths;
- public account names when they are used as runtime routing;
- production package state;
- active platform IDs tied to a specific operator.

Sensitive values belong in active runtime config, external secret folders, or
platform provider storage outside the repository.

## License

MediaOps Platform is distributed under a private commercial source-available
license.

Authorized operators may use and modify the system for their own internal
content operations. Redistribution, resale, public publishing, sublicensing,
sharing repository access, or offering MediaOps as a competing hosted service is
not permitted without written permission from the project owner.

The software is provided without warranty. Operators are responsible for their
own platform accounts, content rights, credentials, API usage, costs, and
compliance with platform policies.
