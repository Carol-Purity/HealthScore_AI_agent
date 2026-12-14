# Local development and deployment

Use this guide when the Health Score Dataverse components are already installed and you want to run, test or publish the Azure Functions backend.

For a clean environment, follow the [fresh environment deployment guide](fresh-tenant-deployment.md) first. For production separation, secrets and release controls, see [production deployment](production-deployment.md).

## Prerequisites

- .NET 8 SDK and Azure Functions Core Tools v4.
- Git and Azurite (or a configured Azure Storage account for local execution).
- A Dataverse environment with the Health Score tables and columns installed.
- An Entra ID app registration added to that environment as an **application user**.
- An Azure OpenAI resource and deployed chat model if AI review is enabled.

The application user's role must read the Health Score Profile, Data Source and Rule tables, and the business tables queried by enabled rules. It must create/read/update Health Score Result rows. The engine also attempts to assign each result to the scored record's owner; grant Assign if that behaviour is required. Apply least privilege and test with a non-production profile.

## 1. Configure local settings

From the repository root:

```powershell
Copy-Item .\src\HealthScore.Functions\local.settings.example.json .\src\HealthScore.Functions\local.settings.json
```

Edit `src/HealthScore.Functions/local.settings.json`:

| Setting | Required | Purpose |
|---|---|---|
| `AzureWebJobsStorage` | Yes | Example uses `UseDevelopmentStorage=true`; start Azurite first. |
| `FUNCTIONS_WORKER_RUNTIME` | Yes | Keep `dotnet-isolated`. |
| `DataverseUrl` | Yes | Full URL of the target Dataverse environment. |
| `DataverseClientId` | Yes | Entra app registration client ID. |
| `DataverseClientSecret` | Yes | Client secret for the application user. |
| `DataverseTenantId` | Yes | Entra tenant ID. |
| `OpenAIEndpoint` | When AI is enabled | Azure OpenAI endpoint. |
| `OpenAIKey` | When AI is enabled | Azure OpenAI key. |
| `OpenAIDeploymentName` | When AI is enabled | Exact Azure OpenAI deployment name. |
| `HealthScoreAppId` | Optional | Model-driven app ID used when creating record links. |

These names are read directly by the current Functions code. Do not rename them. Keep `local.settings.json` out of source control.

## 2. Restore and build

From the repository root:

```powershell
dotnet restore .\src\HealthScore.Functions\HealthScore.Functions.csproj
dotnet build .\src\HealthScore.Functions\HealthScore.Functions.csproj --configuration Release
```

The project targets .NET 8 and Azure Functions v4 using the isolated worker model.

## 3. Run locally

Start Azurite if using `UseDevelopmentStorage=true`, then:

```powershell
cd .\src\HealthScore.Functions
func start
```

Test readiness first:

```powershell
curl "http://localhost:7071/api/CheckProfileReadiness?profileId=<profile-guid>"
```

Then preview a known record:

```powershell
curl "http://localhost:7071/api/EvaluateHealthScoreProfile?profileId=<profile-guid>&recordId=<record-guid>&preview=true"
```

Preview calculates and returns a score but does not create a Health Score Result row. Add `debug=true` only when troubleshooting evidence; the response can include the evidence summary sent to Azure OpenAI.

## 4. Publish to Azure

Configure the Function App's application settings with the same names and environment-specific values as the local settings table. Set `AzureWebJobsStorage` to the Function App's storage connection. Do not deploy local placeholders.

From the repository root:

```powershell
func azure functionapp publish <function-app-name>
```

Verify that the Function App lists these HTTP functions:

- `EvaluateHealthScoreProfile`
- `CheckProfileReadiness`
- `GetHealthScoreConfig`
- `GetScoringMetadata`
- `ValidateHealthScoreDraft`
- `CreateHealthScoreDraft`

All six use Function-level authorisation. Use the appropriate key for direct calls. The Copilot connector definition sends its API key in the `code` query parameter; see [Copilot Studio agent setup](copilot-agent.md).

## 5. Deploy the Dynamics web resources

The source files are under `src/webresources/`:

| Source file | Purpose |
|---|---|
| `reliance_aihealthscorehome.html` | Health Score landing page and Configure with AI entry point |
| `reliance_healthdashboard.html` | Portfolio dashboard |
| `reliance_profilechecklist.html` | Profile setup progress checklist |
| `reliance_profileform.js` | Profile form behaviour and Done command |
| `reliance_reviewactivate.js` | Readiness review, preview and activation dialog |
| `reliance_rulecondition.js` | Rule form condition-builder helper |

The repository contains web-resource source, not a packaged Dataverse solution. If tables, forms, commands, views and the PCF condition-builder control are not already installed, complete those dependencies using the [fresh environment deployment guide](fresh-tenant-deployment.md).

Uploading a file does not automatically wire its form events:

- Add `reliance_profileform.js` as a Profile form library. Register `HealthScoreProfileForm.onLoad` on form OnLoad and pass execution context. Configure the Done command to call `HealthScoreProfileForm.done` with PrimaryControl.
- Add `reliance_profilechecklist.html` to the Profile form as a web resource control. The profile script finds it by web resource name and refreshes it after saves and subgrid loads.
- Add `reliance_rulecondition.js` to the Rule form and register `prefillCondition` on form load and when the Data Source lookup changes, passing execution context. The PCF control must already be installed.
- Add the landing page and dashboard to the model-driven app or dashboard as required.

Configure environment-specific constants as described in the [fresh environment deployment guide](fresh-tenant-deployment.md). The dashboard's `CONFIG.views` values must reference the Health Score Result system views in the target environment.

## 6. Configure Copilot Studio (optional)

Follow [Copilot Studio agent setup](copilot-agent.md). The repository contains agent instructions, a skill, the connector OpenAPI definition and a sample draft payload; it does not contain an exported Copilot Studio solution. Update the connector host, create its connection, configure the agent tools and channel, then set the landing page's `AGENT_URL`.

Review the security limitation before enabling embedded web chat: the connector uses function-key authentication, and the browser review dialog also contains a function key. A key embedded in client-side web resources is visible to users who can access the resource. Use an authenticated channel and appropriately secured intermediary before broad production exposure.

## Troubleshooting

See [troubleshooting](troubleshooting.md) for build, Functions host, Dataverse authentication, permissions, dashboard and Copilot connector checks.
