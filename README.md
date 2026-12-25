# Human Prosperity Initiative (HPI)

🌐 **Public website:** [human-prosperity-initiative.vercel.app](https://human-prosperity-initiative.vercel.app/).

**Read the HPI project on our public website:** [Mission](https://human-prosperity-initiative.vercel.app/mission) · [Research](https://human-prosperity-initiative.vercel.app/research) · [Roadmap](https://human-prosperity-initiative.vercel.app/roadmap) · [Governance](https://human-prosperity-initiative.vercel.app/governance) · [Current tasks](https://human-prosperity-initiative.vercel.app/activity). The site generates its reading pages from this repository on every successful deployment; GitHub is for editing, review and contributions. See [publishing rules](docs/website-publishing.md).


> **Working name · Early-stage public initiative · Not yet a registered foundation or legal entity**

**Vision:** A world where prosperity is possible for everyone.

**Mission:** Advance open, evidence-based approaches that reduce poverty and expand people's genuine opportunities to live secure, dignified lives—while studying the economic mechanisms that shape these outcomes.

**Current stage (November 2026):** Foundational research and community building. We have **not** run a field trial, proved an intervention, raised funds on behalf of a foundation, or established a legal charity. Any proposed timelines are targets, not promises.

## Global Prosperity Platform (November 2026)

HPI is becoming an open research and technology platform built around **recurring mechanisms** rather than one-off local projects: [Platform](https://human-prosperity-initiative.vercel.app/platform) · [Intelligence](https://human-prosperity-initiative.vercel.app/intelligence) · [Solutions](https://human-prosperity-initiative.vercel.app/solutions) · [Adopt](https://human-prosperity-initiative.vercel.app/adopt) · [Systems Lab](https://human-prosperity-initiative.vercel.app/systems-lab). It is desk research, open methods and software: no adopters, partners, field interventions or measured human benefit exist yet. Developers: the knowledge base lives in `research/platform/*.json` and is validated by `npm run research:platform:verify`; see the [data contract](docs/platform/knowledge-architecture-and-data-contracts-v1.md) and [ADR-0004](docs/decisions/0004-global-prosperity-platform-architecture.md).

## Two connected horizons

1. **Near-term (priority, ~0–5 years):** Identify practical poverty-related barriers, evaluate promising interventions with qualified partners, measure outcomes, and share what works *and what fails*.
2. **Long-term (~5–20+ years):** Investigate structural drivers of poverty and opportunity; test alternative economic arrangements using transparent evidence and reproducible models.

The second informs the first; the first gives empirical grounding to the second. We are **not** advocating a predetermined economic ideology or claiming that one model can solve every problem.

## How we measure prosperity

Prosperity is multidimensional: economic security; access to essential needs; health and education; real opportunities; personal autonomy, safety and long-term sustainability. We will build on established metrics, including the World Bank's poverty measures and UNDP's multidimensional poverty index, rather than claim a new metric is already validated.

Our aim is **measured improvement in people's lives**, not stars, followers, publications, or numbers reached. A participant reached is **not automatically** a participant helped.

## Current research — F0-02

Our initial rapid evidence scan covers three possible areas:

- **Access to existing social benefits and services** (administrative burden and non-take-up).
- **Affordability of essential needs** (initially household energy and related costs).
- **Economic opportunities** (better jobs, skills, economic-inclusion programmes).

See [F0-02 opportunity assessment](research/F0-02-opportunity-assessment.md) and the [evidence ledger](research/evidence-ledger.csv). **This is an initial scoping exercise, not a completed systematic review or an intervention recommendation.** The first field study depends on independent ethics review where appropriate, partners, and legitimate access to data.

## Start here

- [English charter / public summary](docs/charter.en.md)
- [Italian founding charter V0.3 (migrated from the working Google Doc)](docs/charter.it.md)
- [Roadmap and 90-day workplan](docs/roadmap.md)
- [Evidence assessment F0-02](research/F0-02-opportunity-assessment.md)
- [How to contribute](CONTRIBUTING.md), [governance](GOVERNANCE.md) and [code of conduct](CODE_OF_CONDUCT.md)
- [Open Issues](../../issues) for tasks; [Discussions](../../discussions) for questions and ideas.

## Join the initiative

Contributions are welcome from economists, social scientists, public-sector practitioners, designers, engineers, data scientists, NGOs and community members. You do **not** need to be an academic. Start a GitHub Discussion to introduce yourself and explain the area in which you can help. To propose evidence, use the issue template; to improve documents or code, open a pull request.

Please never publish identifying participant data, private records, credentials, or unpublished third-party datasets.

## Local checkout layout

Open this repository folder directly, or use [`HPI.code-workspace`](HPI.code-workspace) in Cursor/VS Code. Historical acceptance files and private audit metadata live **outside** this Git tree on the maintainer machine (`Operations/archive/`); see [workspace-layout.md](docs/workspace-layout.md).

## Open knowledge and future foundation

The long-term aspiration is to establish an independent public-interest foundation **if** there is sufficient community support, governance capacity and legal/financial feasibility. This repository is currently held by the founding GitHub account, not an incorporated foundation. Organisational form and public accountability will be discussed openly before incorporation.

**Licensing:** Code is MIT licensed (see [LICENSE](LICENSE)); original documentation is CC BY 4.0 unless a file states otherwise (see [LICENSE-DOCS.md](LICENSE-DOCS.md)). External publications and datasets retain their owners' licences; we link to them rather than republish them.

_We welcome scrutiny, disconfirming evidence and thoughtful disagreement._
