# Health Score AI Agent

[![build](https://github.com/Carol-Purity/HealthScore_AI_agent/actions/workflows/build.yml/badge.svg)](https://github.com/Carol-Purity/HealthScore_AI_agent/actions/workflows/build.yml)
![.NET 8](https://img.shields.io/badge/.NET-8-512BD4)
![Azure Functions](https://img.shields.io/badge/Azure-Functions-0062AD)
![Dataverse](https://img.shields.io/badge/Dynamics%20365-Dataverse-742774)
![Azure OpenAI](https://img.shields.io/badge/Azure-OpenAI-0A7BBB)

**A configurable, explainable health-scoring engine for Dynamics 365 and Dataverse.** It scores CRM records from 0 to 100 using a deterministic rules engine, an Azure OpenAI review, and an auditable set of guardrails.

Admins define scoring profiles using Dataverse configuration. Sales and service teams see a score, risk level, trend, explanation and recommended next action.

![Health score dashboard](docs/images/dashboard.png)
<sub>The portfolio dashboard, a Dynamics web resource, shown with sample data.</sub>

---

## Why it exists

Teams need an earlier, more consistent way to identify customers or other CRM records that need attention. Health Score AI evaluates configured CRM signals and turns them into an explainable score and practical next step.

## Key capabilities

| Capability | What it does |
|---|---|
| **Hybrid scoring** | Calculates a deterministic rule score, then uses Azure OpenAI to review the evidence and explain the result. |
| **Explainability and audit** | Stores the rule score, final score, itemised AI adjustments, evidence checks, reason and next action. |
| **Guardrails** | Clamps scores to 0–100, applies a silence cap, verifies quoted evidence and falls back to the rule score if AI fails. |
| **Metadata-driven profiles** | Profiles can target different Dataverse tables; table and relationship metadata are resolved at runtime. |
| **Scoped data retrieval** | The engine adds its own record filter to each rule query so evidence is scoped to the record being scored. |
| **Readiness review** | Validates a profile and its rules before an administrator activates it. |
| **Configure with AI** | A Copilot Studio agent can propose and validate a Draft profile. A human reviews and activates it. |
| **Portfolio dashboard** | Displays score distributions and portfolio-level health metrics using Dataverse data. |

## Architecture

```mermaid
flowchart LR
    Admin[Admin: model-driven app] --> Config[Dataverse configuration]
    Admin --> Agent[Copilot Studio Designer]
    Agent --> Functions[Azure Functions .NET 8]
    Callers[Forms / dashboard / flows] --> Functions
    Functions --> Config
    Functions --> CRM[Dataverse business records]
    Functions --> AI[Azure OpenAI]
    Functions --> Results[Health Score Result]
    Dashboard[Dashboard web resource] --> Results
```

## How scoring works

1. Load the selected profile, its enabled data sources and rules.
2. Run each rule against records related to the record being scored.
3. Calculate each source's net contribution and cap it at that source's configured weight.
4. Sum the contributions to produce the deterministic rule score.
5. If AI is enabled, send the rule score and a bounded evidence summary to Azure OpenAI for review.
6. Apply guardrails, derive the risk level and trend, and save the result unless preview mode is requested.

The weight is a ceiling on a source's contribution, not a multiplier. See [Scoring engine](docs/scoring-engine.md) for the calculation and guardrails.

## Technology

- **Backend:** C#, .NET 8, Azure Functions v4 (isolated worker)
- **CRM:** Dynamics 365 / Microsoft Dataverse, Dataverse SDK, FetchXML
- **AI:** Azure OpenAI
- **Configuration experience:** model-driven app forms, JavaScript and a PCF condition-builder integration
- **Admin assistant:** Copilot Studio and a custom connector
- **Dashboard:** HTML, JavaScript, FetchXML aggregates and SVG charts
- **CI:** GitHub Actions

## Repository layout

```text
src/
  HealthScore.Functions/       Azure Functions and configuration template
  webresources/                Dynamics HTML and JavaScript web resources
  copilot-studio/               Agent instructions, skill, connector and sample
docs/                           Architecture, data model, setup and scoring docs
.github/workflows/              Build and source validation
```

## Getting started

**New environment?** Start with the [Fresh environment deployment guide](docs/fresh-tenant-deployment.md). It explains prerequisites, Dataverse setup dependencies, Azure configuration, deployment, web resources, Copilot Studio and validation.

**Already have the Dataverse solution installed?** Follow [Local setup and deployment](docs/setup.md) to configure and run the Functions project.

The backend requires a Dataverse application user and an Azure OpenAI deployment. Do not commit secrets or tenant-specific credentials.

## Deployment status and scope

This repository contains the Azure Functions source, Dynamics web-resource source, Copilot Studio agent instructions/skill, custom connector definition, sample payload and technical documentation. It does **not** currently contain a ready-to-import Dataverse solution ZIP, the PCF condition-builder project/package, or an exported Copilot Studio solution. Those are separate deployment dependencies: obtain and version the matching assets before treating a fresh environment as fully installed. The repository's source files and deployment guides do not replace those platform solution packages.

The current deployment instructions are manual. GitHub Actions validates the .NET build, JavaScript syntax and connector JSON; it does not deploy to Azure or Dataverse.

## Documentation

- [Fresh environment deployment](docs/fresh-tenant-deployment.md)
- [Architecture](docs/architecture.md)
- [Dataverse data model](docs/data-model.md)
- [Scoring engine](docs/scoring-engine.md)
- [Local setup and deployment](docs/setup.md)
- [Production deployment and release guidance](docs/production-deployment.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Copilot Studio agent](docs/copilot-agent.md)

## Roadmap

- [ ] Provide versioned Dataverse solution and PCF build artefacts.
- [ ] Automate Azure Function deployment with environment-specific configuration.
- [ ] Add repeatable Dataverse web-resource/solution deployment.
- [ ] Add scheduled batch scoring for active profiles.
- [ ] Add back-testing against known churn and renewal outcomes.
- [ ] Add alerts when a record's health deteriorates.
- [ ] Move the Copilot agent to an authenticated production channel.

## Author

**Carolyne Purity** — solution design, Dataverse data model, scoring engine and dashboard.
