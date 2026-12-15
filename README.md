<!-- GitHub profile README — SmartDogg -->

<div align="center">
  <h1>Alexey Alpatov</h1>
  <p><strong>Software engineer · Independent product builder · Open-source maintainer</strong></p>
  <p>I build software people can use — and open infrastructure other developers can build upon.</p>
  <p>
    <a href="https://github.com/SmartDogg">GitHub</a> ·
    <a href="https://x.com/Microdoza">X / @Microdoza</a> ·
    <a href="#open-source">Open source</a> ·
    <a href="#products">Products</a> ·
    <a href="#engineering">Engineering</a>
  </p>
</div>


---

About me

I'm Alexey, a software engineer and an independent creator working at the intersection of web engineering, AI infrastructure, and digital products.

I enjoy taking a project through its entire lifecycle: from the first idea and architecture to implementation, deployment, maintenance, and the experience of the person using it. My professional background is in web development and backend systems. Outside of work, I build my own products, experiment with new technologies, and turn reusable ideas into open-source software.

My current interests are AI agent interoperability, privacy-conscious infrastructure, reproducible AI evaluation, and automation that solves everyday problems.

In July 2026, I was selected for the Claude for Open Source Program. I'm continuing to build on that experience by maintaining open projects and shipping software that other people can run, inspect, and improve.

Open source

Mnela — Persistent memory for AI agents

AI infrastructure · MCP · Self-hosted · MIT

AI coding agents shouldn't have to start from zero every time you change sessions or switch tools. Mnela gives Codex, Claude Code, Cursor, and other MCP-compatible clients access to shared, project-scoped memory that you control.

- Save architecture decisions, session outcomes, and relevant project knowledge.
- Transfer unfinished work between agents with the verified progress, files, branch, and next steps.
- Give each client separate read or write credentials scoped to a project.
- Recall relevant context using ranked previews without requiring a model API key for project-memory retrieval.
- Keep imported documents, conversations, and knowledge graphs in your own infrastructure.

<div align="center">
  <a href="https://github.com/SmartDogg/mnela/releases/tag/v2.0.0">
    <img src="https://raw.githubusercontent.com/SmartDogg/mnela/v2.0.0/docs/assets/session-handoff.gif" alt="Mnela's session handoff from Codex to Claude Code" width="640">
  </a>
</div>

Repository · v2.0.0 release · MCP integration guide · mne.la

OpenMedSim — Reproducible experiments in AI clinical reasoning

AI evaluation · Synthetic simulation · TypeScript / Python · MIT

A local research-oriented simulation engine for examining how language models collect evidence, revise their decisions, handle uncertainty, and respond to changing conditions in synthetic clinical encounters.

OpenMedSim grew out of the work behind my emergency medicine simulator, 03game.ru. I wanted to make the underlying ideas accessible to developers and researchers beyond the game itself.

- 24 synthetic patient cases, matched presentations, and reproducible variations.
- A deterministic evaluator that assesses observable decisions, evidence, omissions, sequencing, and modeled safety flags.
- Repeatable experiments and replay without a separate language model acting as a judge.
- Browser Studio, MCP server, Python interface, Jupyter Notebook examples, and provider-comparison tooling.

<div align="center">
  <a href="https://github.com/SmartDogg/OpenMedSim/releases/tag/v0.2.0">
    <img src="https://raw.githubusercontent.com/SmartDogg/OpenMedSim/v0.2.0/docs/studio.png" alt="OpenMedSim Studio displaying a synthetic clinical encounter" width="640">
  </a>
</div>

Repository · v0.2.0 release · Download · Benchmark guide

OpenMedSim is experimental research software. Its synthetic scenarios have not undergone independent clinical review; it is not intended for patient care, triage, or certification of clinical competence.

Products

СПОНТАННО / Spontanno — Discover something worth going out for

Event discovery · Data aggregation · Consumer web product

Spontanno helps people find interesting things to do in Russian cities without searching through dozens of websites. It brings concerts, exhibitions, performances, festivals, and other events into a single, searchable catalog.

The engineering challenge is turning fragmented, constantly changing information into a useful and reliable product:

- Scheduled ingestion from partner APIs, feeds, and direct organizer submissions.
- Deduplication of overlapping event listings and consolidated schedules.
- Discovery by city, category, date, and price, with links to the original sellers.
- Organizer profiles, moderation, and publishing workflows.
- AI-generated editorial content grounded in the event catalog, with automated date and price checks.

Explore events · How it works · For organizers

03game.ru — Learn through emergency medicine simulation

Medical education · Interactive simulation · Game development

A browser-based educational game inspired by my wife's experience as an ambulance paramedic. Players explore simulated emergency calls, gather information, examine virtual patients, and make decisions as the encounter develops.

The project combines my interest in building software with a real-world educational problem. It also inspired the development of OpenMedSim, a separate open-source engine for reproducible experiments with AI agents.

Play the simulator · Explore the related open-source project

An educational simulation, not a substitute for professional medical training or clinical guidance.

Engineering
Area	Technologies and interests
Backend & APIs	PHP, Laravel, Node.js, NestJS, REST, integrations
Frontend	JavaScript, TypeScript, HTML/CSS, Vue, Nuxt, Next.js
Data & infrastructure	PostgreSQL, Redis, Docker, Linux, GitHub Actions
AI development	MCP, LLM APIs, AI coding agents, knowledge retrieval, evaluation
Product engineering	System architecture, automation, testing, release engineering, maintainability

I value clear interfaces and code that can be maintained by someone other than the original author. I care about useful documentation, reproducible deployments, explicit security boundaries, and turning experiments into working releases.

My open-source work is intentionally provider-independent. I want developers to be able to choose their own tools, models, and infrastructure rather than being locked into any single ecosystem.

Around my work

I also keep public repositories related to the ecosystems I explore. These are community resources, distinct from my original projects:

- Docker MCP Registry — MCP server discovery and Docker-based deployment.
- Awesome Remote MCP Servers — curated remote MCP integrations.
- TON Assets — reference data for the TON ecosystem.

My other work includes web services, integrations, Telegram bots, and smaller automation projects. I keep private and commercial code separate from the software I publish under open-source licenses.

Away from code, I enjoy producing electronic music in FL Studio. I like the creative process shared by programming and music: starting with an idea, experimenting, and gradually turning it into something real.

---

<div align="center">
  <p><strong>Let's build something useful.</strong></p>
  <p>
    If you try one of my open-source projects, feedback, bug reports, and contributions are welcome.
  </p>
  <p>
    <a href="https://github.com/SmartDogg/mnela/issues">Mnela issues</a> ·
    <a href="https://github.com/SmartDogg/OpenMedSim/issues">OpenMedSim issues</a> ·
    <a href="https://x.com/Microdoza">Find me on X</a>
  </p>
</div>
