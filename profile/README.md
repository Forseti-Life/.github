# Forseti-Life

Forseti-Life is building Drupal-based, community-managed internet services with two co-primary product systems: **DungeonCrawler (PF2e)** and **Job Hunter**, supported by agentic orchestration and automated SDLC operations.

## Current focus

### DungeonCrawler system (PF2e)

DungeonCrawler is a living, AI-assisted RPG platform built on PF2e-compatible rules and Drupal runtime services (campaign orchestration, encounter flow, room chat/narration, quest/storyline systems, and deterministic validation contracts).

- [`dungeoncrawler-content`](https://github.com/Forseti-Life/dungeoncrawler-content) - Core DungeonCrawler module and gameplay runtime surfaces
- [`dungeoncrawler-tester`](https://github.com/Forseti-Life/dungeoncrawler-tester) - DungeonCrawler QA and validation tooling
- [`forseti.life`](https://github.com/Forseti-Life/forseti.life) - Integrated platform monorepo where DungeonCrawler and shared operational systems ship together

### Job Hunter

Job Hunter is a co-primary platform product for AI-assisted job search and community workflows, with product, module, and testing surfaces aligned to the same release and governance model.

- [`forseti-job-hunter`](https://github.com/Forseti-Life/forseti-job-hunter) - Job search platform with AI-assisted matching and community features
- [`forseti-jobhunter-tester`](https://github.com/Forseti-Life/forseti-jobhunter-tester) - Testing utilities for Job Hunter
- [`forseti.life`](https://github.com/Forseti-Life/forseti.life) - Integrated platform monorepo where Job Hunter and shared operational systems ship together

### Institutional management through agentic orchestration

We are building institutional management capabilities that work alongside agent-driven operations, observability, and role-based coordination.

- [`forseti-institutional-management`](https://github.com/Forseti-Life/forseti-institutional-management) - Organization and institution management
- [`forseti-copilot-agent-tracker`](https://github.com/Forseti-Life/forseti-copilot-agent-tracker) - LangGraph console UI, agent telemetry, and orchestration observability
- [`drupal-langgraph`](https://github.com/Forseti-Life/drupal-langgraph) - Drupal integration for LangGraph-backed workflows

### Automated release management and SDLC

Forseti-Life also publishes the control-plane tooling used to run release gates, QA flow, signoffs, dashboards, and autonomous SDLC execution.

- [`copilot-hq`](https://github.com/Forseti-Life/copilot-hq) - Release orchestration, governance, dashboards, and agent execution runtime
- [`forseti-cluster`](https://github.com/Forseti-Life/forseti-cluster) - Core platform cluster management and orchestration
- [`dungeoncrawler-tester`](https://github.com/Forseti-Life/dungeoncrawler-tester) - Product QA tooling for release validation patterns

## How this org is organized

- **Products** - application repositories such as DungeonCrawler and Job Hunter
- **Shared modules** - reusable Drupal components shared across products
- **Agentic tooling** - orchestration, telemetry, LangGraph integration, and release automation
- **Testing repos** - product-specific and shared validation utilities

## Public status

The organization is actively being cleaned up and packaged for easier public use. Some repositories already contain product code, while others are focused public homes for extracted platform modules and tooling.

## Contributing

1. Open an issue in the most relevant repository.
2. Read that repository's README before opening a pull request.
3. Keep changes documented, scoped, and easy to review.

Organization-wide guidance:

- [Contributing](https://github.com/Forseti-Life/.github/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/Forseti-Life/.github/blob/main/CODE_OF_CONDUCT.md)
- [Security Policy](https://github.com/Forseti-Life/.github/blob/main/SECURITY.md)
- [Support](https://github.com/Forseti-Life/.github/blob/main/SUPPORT.md)

## Mission

Democratize and decentralize internet services by building community-managed versions of core systems for scientific, technology-focused, and tolerant people.
