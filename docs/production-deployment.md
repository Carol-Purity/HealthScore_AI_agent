# Production deployment and release guidance

This guide describes how to operate the current Health Score implementation across development, test and production. The current GitHub Actions workflow validates source; it does not deploy the application.

## Environment separation

Maintain a separate set of resources and configuration for each environment:

| Component | Development | Test | Production |
|---|---|---|---|
| Dataverse | Development environment | Test/UAT environment | Production environment |
| Entra application user | Dev registration/credential | Test registration | Production registration |
| Function App | Dev Function App | Test Function App | Production Function App |
| Azure Storage | Dev storage | Test storage | Production storage |
| Azure OpenAI | Dev resource/deployment | Test resource/deployment | Approved production resource/deployment |
| Copilot connector/connection | Dev connection | Test connection | Production connection |
| Web-resource configuration | Dev URL, key and view IDs | Test values | Production values |

Do not point a production Function App at a development Dataverse environment or reuse development secrets and function keys in production.

## Configuration and secrets

The Functions project reads these application settings:

- `AzureWebJobsStorage`
- `FUNCTIONS_WORKER_RUNTIME`
- `DataverseUrl`
- `DataverseClientId`
- `DataverseClientSecret`
- `DataverseTenantId`
- `OpenAIEndpoint`
- `OpenAIKey`
- `OpenAIDeploymentName`
- `HealthScoreAppId` (optional)

Set them in the target Function App's application settings. Keep credentials in a controlled secret store and restrict who can read or change them. The current Dataverse connection uses client-secret authentication; managed identity is not implemented in the current source. Azure OpenAI also uses an API key in the current configuration.

Browser-side web resources have separate environment-specific settings:

- `reliance_reviewactivate.js`: `FUNCTION_BASE` and `FUNCTION_KEY`.
- `reliance_aihealthscorehome.html`: `AGENT_URL` and `AI_MODE`.
- `reliance_healthdashboard.html`: system-view IDs under `CONFIG.views`.

Never commit real keys or environment secrets. A function key placed in JavaScript delivered to a browser can be inspected by users with access to that resource; it is not a secure secret boundary. Before broad production rollout, replace direct privileged browser calls with an authenticated server-side intermediary and restrict who can invoke scoring and profile lifecycle operations. Review the embedded-channel limitation in [copilot-agent.md](copilot-agent.md).

## Recommended release sequence

1. **Prepare the release.** Select a reviewed commit or tag. Review source changes and confirm the build workflow passes.
2. **Back up Dataverse.** Follow your organisation's normal environment backup and restore procedure before importing solution changes.
3. **Deploy Dataverse components.** Import the matching versioned solution and PCF dependency using your managed-solution release process. Publish customisations and verify tables, forms, views, commands and controls.
4. **Deploy the Function App.** Configure target-environment settings, publish the Functions project, and verify all six HTTP functions are listed.
5. **Deploy web resources.** Upload matching source files, update environment-specific values, wire form events and commands, and publish customisations.
6. **Configure Copilot Studio if enabled.** Update the connector host and connection, agent tools and channel, then verify the landing page URL.
7. **Run smoke tests.** Check readiness, preview a known record, execute one controlled scoring run, verify the result row and latest-result flag, and test the dashboard.
8. **Release to users.** Confirm security roles, app access, monitoring and support ownership.

Deploy the same reviewed release to test before production. Keep the solution, Functions source and web resources on compatible versions.

## Smoke-test checklist

- [ ] Function App is running and all expected functions are listed.
- [ ] Function App settings point to the intended Dataverse and Azure OpenAI resources.
- [ ] The Dataverse application user can read configuration and business tables used by the profile.
- [ ] A Draft profile passes `CheckProfileReadiness`.
- [ ] Preview returns a score and creates no Health Score Result row.
- [ ] A controlled non-preview run creates a result and updates the latest-result flag.
- [ ] Result owner assignment behaves as expected, or any permission warning is understood.
- [ ] Dashboard loads live Dataverse data and its view links point to the correct environment's views.
- [ ] Profile and Rule form scripts load and the PCF condition builder is available.
- [ ] Copilot draft validation and creation work if Configure with AI is enabled.
- [ ] No production keys, secrets or tenant-specific values are committed.

## Monitoring and support

Use Function App Application Insights and platform logs to investigate failures. Correlate the time of a failed request with its function name and profile/record IDs. Avoid copying client secrets, function keys, full customer evidence or sensitive record data into tickets.

Monitor:
- Function host availability and invocation failures.
- Dataverse authentication and authorization failures.
- Azure OpenAI throttling, deployment errors and timeouts.
- Scoring warnings, skipped rules and fallback-to-rule-score outcomes.
- Result creation and dashboard data freshness.

## Rollback

If a release causes a production issue:

1. Stop further rollout and record the deployed commit, solution version and Function App deployment time.
2. If the issue is in Functions code, redeploy the last known-good reviewed build and restore its matching app settings.
3. If the issue is in Dataverse customisations, use the organisation's approved solution rollback or environment restore procedure. Do not assume importing an older unmanaged solution automatically reverses all changes.
4. Re-run smoke tests and confirm dashboard and scoring behaviour.
5. Document the cause and corrective action before retrying.

## Current CI/CD boundary

`.github/workflows/build.yml` runs on pushes and pull requests targeting `main`. It builds the .NET 8 Functions project, checks JavaScript syntax (including scripts embedded in HTML web resources), and parses the Copilot connector JSON. It does **not** deploy Azure resources, import Dataverse solutions, upload web resources, set secrets or publish a Copilot agent. Those remain controlled release activities.
