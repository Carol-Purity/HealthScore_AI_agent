# Fresh environment deployment guide

This guide describes how to deploy the repository into a new Dynamics 365 / Dataverse environment. It is intentionally explicit about prerequisites that are not yet packaged in this repository.

> **Important deployment boundary:** this repository contains the Azure Functions source, Dynamics web resources, Copilot Studio agent assets and connector definition. It does not currently include an importable Dataverse solution ZIP or the PCF condition-builder source/build project. Obtain the correct version of those components before starting a clean-tenant installation. Do not treat the backend deployment alone as a complete product installation.

## 1. Deployment checklist

You will need:

- A Dynamics 365 / Dataverse environment and an account with System Administrator or equivalent customisation privileges.
- The Health Score Dataverse solution package containing the configuration/result tables, forms, views, app components, command definitions and required PCF control.
- The matching PCF condition-builder control package/source. The repository's `reliance_rulecondition.js` expects the condition-builder control to exist.
- An Azure subscription where you can create an Azure Function App and an Azure OpenAI resource/deployment.
- An Entra ID app registration that will access Dataverse as an application user.
- .NET 8 SDK, Azure Functions Core Tools v4, Git, and (for local execution) Azurite or another configured Azure Storage emulator/account.
- Copilot Studio access if you intend to enable Configure with AI.

Keep separate values and resources for development, test and production. Do not reuse development secrets or function keys in production.

## 2. Prepare the Dataverse environment

### 2.1 Import the Dataverse solution

1. Obtain the versioned Health Score solution ZIP and the matching PCF control package. These are external prerequisites until they are added to this repository.
2. In Power Apps, select the target environment.
3. Open **Solutions** and choose **Import solution**.
4. Select the solution ZIP and follow the import wizard.
5. Resolve any missing dependencies using the exact versions supplied with the release.
6. Publish customisations.
7. Open the model-driven app and verify the Health Score Profile, Data Source, Rule and Health Score Result tables, forms, views and app pages are present.
8. Open a Rule form and verify the FetchXML condition-builder PCF loads. If it does not, stop and resolve the PCF dependency before proceeding.

The table logical names and columns are documented in [data-model.md](data-model.md). This documentation is not a substitute for the actual solution metadata.

### 2.2 Create the Dataverse application user

1. In Microsoft Entra admin center, create or select an app registration for the Health Score Function App.
2. Record its **Application (client) ID** and **Directory (tenant) ID**.
3. Create a client secret and store it securely. Do not put it in source control.
4. In the Power Platform admin center, open the target environment's application users and add the app registration as an application user.
5. Assign a dedicated security role with:
   - Read access to Health Score Profile, Data Source and Rule.
   - Read access to every business table that configured scoring rules will query.
   - Create, Read, Write and Assign privileges on Health Score Result.
   - Any additional table/column privileges required by the actual scoring profiles.
6. Test the application user's access before deploying the Function App.

Use least privilege. Do not grant System Administrator to the application user just to make the first test pass.

## 3. Create Azure resources

Create the following in the target Azure subscription:

1. **Resource group** for the environment.
2. **Storage account** for the Azure Functions host.
3. **Function App** configured for .NET 8 isolated worker and Functions runtime v4, using a supported hosting plan and region.
4. **Azure OpenAI resource** with a chat model deployment compatible with the Azure.AI.OpenAI SDK version used by this project.

Record the Function App hostname, Azure OpenAI endpoint, deployment name and resource identifiers. Store secrets in a secure secret store and configure the Function App's application settings. The current code uses a Dataverse client secret and Azure OpenAI key; managed identity authentication is not implemented by this repository's current configuration.

## 4. Configure and build the Functions project

Clone the repository and switch to the release branch/tag you intend to deploy:

```powershell
git clone https://github.com/Carol-Purity/HealthScore_AI_agent.git
cd HealthScore_AI_agent
```

Create local settings from the example:

```powershell
Copy-Item .\src\HealthScore.Functions\local.settings.example.json .\src\HealthScore.Functions\local.settings.json
```

Edit `src/HealthScore.Functions/local.settings.json` and replace the placeholders:

| Setting | Value |
|---|---|
| `AzureWebJobsStorage` | Local: `UseDevelopmentStorage=true` when Azurite is running. In Azure, configure the Function App's storage connection. |
| `FUNCTIONS_WORKER_RUNTIME` | Keep `dotnet-isolated`. |
| `DataverseUrl` | Full URL of the target environment, e.g. `https://<org>.crm.dynamics.com`. |
| `DataverseClientId` | Entra app registration client ID. |
| `DataverseClientSecret` | Secret for that app registration. |
| `DataverseTenantId` | Entra tenant ID. |
| `OpenAIEndpoint` | Azure OpenAI endpoint, e.g. `https://<resource>.openai.azure.com/`. |
| `OpenAIKey` | Azure OpenAI key. |
| `OpenAIDeploymentName` | Exact chat model deployment name, not just the model family. |
| `HealthScoreAppId` | Optional model-driven app ID used when generating record links; leave blank if not needed. |

Never commit `local.settings.json`. It is intended for local development only.

Build the project:

```powershell
dotnet restore .\src\HealthScore.Functions\HealthScore.Functions.csproj
dotnet build .\src\HealthScore.Functions\HealthScore.Functions.csproj --configuration Release
```

For local execution, start Azurite if using the example storage value, then run:

```powershell
cd .\src\HealthScore.Functions
func start
```

A successful Functions host startup confirms that the host can load the project. It does not yet prove Dataverse permissions, AI connectivity or scoring configuration.

## 5. Deploy the Function App

Publish from the repository root:

```powershell
func azure functionapp publish <function-app-name>
```

Then open the Function App in Azure Portal:

1. Open **Settings → Environment variables** (or **Configuration**, depending on portal experience).
2. Add the application settings listed in the local settings table, using production values.
3. Set `AzureWebJobsStorage` to the production storage connection setting.
4. Save and restart the Function App if prompted.
5. Confirm the Functions list shows the expected HTTP-triggered functions.

At minimum, the deployed backend should expose:

- `EvaluateHealthScoreProfile`
- `CheckProfileReadiness`
- `GetHealthScoreConfig`
- `GetScoringMetadata`
- `ValidateHealthScoreDraft`
- `CreateHealthScoreDraft`

The HTTP functions use function-level authorisation. Retrieve keys from the Function App's **App keys** / function key management and do not paste them into source files or public documentation.

## 6. Upload Dynamics web resources

The source files are in `src/webresources/`. Upload each file as a web resource in the target Dataverse solution, preserving the logical web resource names expected by the solution:

| Source file | Purpose |
|---|---|
| `reliance_aihealthscorehome.html` | Health Score landing page |
| `reliance_healthdashboard.html` | Portfolio dashboard |
| `reliance_profilechecklist.html` | Profile setup checklist / progress bar |
| `reliance_profileform.js` | Profile form behaviour and Done command |
| `reliance_reviewactivate.js` | Readiness review, preview and activation dialog |
| `reliance_rulecondition.js` | Rule form condition-builder helper |

Recommended sequence:

1. Open the solution in Power Apps and add or create the matching web resources.
2. Upload the corresponding source file and save.
3. For `reliance_rulecondition.js`, add it to the Rule form and configure the OnLoad handler `prefillCondition` with execution context as described in [setup.md](setup.md).
4. For `reliance_profileform.js`, add it to the Profile form and configure OnLoad handler `HealthScoreProfileForm.onLoad` with execution context. Configure the Done command to call `HealthScoreProfileForm.done` with PrimaryControl.
5. Add the checklist web resource to the Profile form and enable passing the record object type code and unique identifier.
6. Add the landing page and dashboard to the model-driven app/dashboard as appropriate.
7. Publish all customisations and test as a normal app user and as an administrator.

### Environment-specific values

The browser-side review and landing pages have environment-specific configuration. Before enabling them, inspect the configuration constants in:

- `reliance_reviewactivate.js`: set `FUNCTION_BASE` and `FUNCTION_KEY`.
- `reliance_aihealthscorehome.html`: set `AGENT_URL` and choose the appropriate `AI_MODE`.

Do not commit real function keys or agent URLs that should not be public. The current browser integration places a function key in client-side code; treat that as a security limitation and review the exposure model before production rollout. Prefer an authenticated intermediary/API design before exposing privileged operations to a broad audience.

The dashboard also contains a `CONFIG.views` section. Configure the Health Score Result system-view IDs for the target environment; view GUIDs are environment-specific.

## 7. Configure Copilot Studio (optional)

Follow the detailed [Copilot Studio agent guide](copilot-agent.md). At a high level:

1. Update the host in `src/copilot-studio/connector/HealthScoreDesigner.swagger.json` to the deployed Function App hostname.
2. Import the OpenAPI definition as a custom connector.
3. Configure API key authentication using the Function App's **default host key**. The guide explains why a single function key is insufficient across the connector's operations.
4. Create the connector connection.
5. Create the Copilot Studio agent, paste `src/copilot-studio/agent/instructions.md` into its instructions, add the confirm-and-create skill and add the three connector operations as tools.
6. Turn off web search and publish the agent.
7. Configure the landing page's `AGENT_URL` and `AI_MODE` for the chosen channel.

**Production warning:** the current embedded web chat approach may allow anonymous users to create Draft profiles through the connector connection. The Copilot guide documents this limitation. Use an authenticated channel and review access controls before production.

## 8. Configure the first profile

1. Open the Health Score landing page in the model-driven app.
2. Create a Draft Health Score Profile and select its target table.
3. Add related Data Sources and configure weights.
4. Add enabled Rules using the condition builder.
5. Ensure every rule query relates back to the target record. The engine adds its own scoping filter, but the rule must contain or resolve the correct relationship lookup.
6. Run the profile readiness review.
7. Use preview against a known record and inspect the rule score, evidence, AI adjustments and warnings.
8. Activate only after the readiness checks and business review pass.

For scoring behaviour and limits, read [scoring-engine.md](scoring-engine.md).

## 9. Validate the installation

Use this checklist before handing the environment to users:

- [ ] Dataverse solution and matching PCF dependency imported successfully.
- [ ] Required tables, columns, forms, views and app components exist.
- [ ] Dataverse application user can read the configuration and target business data.
- [ ] Application user can create, update and assign Health Score Result rows.
- [ ] Function App starts and all expected functions are listed.
- [ ] Function App settings point to the correct Dataverse environment and Azure OpenAI deployment.
- [ ] `CheckProfileReadiness` returns a valid response for a Draft profile.
- [ ] `EvaluateHealthScoreProfile` with `preview=true` returns a score without creating a result row.
- [ ] A normal evaluation creates a Health Score Result and updates the latest-result flag.
- [ ] Dashboard loads and uses the correct system view IDs.
- [ ] Profile and Rule forms load their scripts and PCF control.
- [ ] Copilot connector and agent work, if enabled.
- [ ] Function keys, client secrets and AI keys are not committed or exposed to unintended users.

Example readiness request (replace placeholders and use a function key):

```text
https://<function-app>.azurewebsites.net/api/CheckProfileReadiness?profileId=<profile-guid>&code=<function-key>
```

Example preview request:

```text
https://<function-app>.azurewebsites.net/api/EvaluateHealthScoreProfile?profileId=<profile-guid>&recordId=<record-guid>&preview=true&debug=true&code=<function-key>
```

A preview should not create a Health Score Result row. Remove `debug=true` for normal use because debug output includes the evidence sent to the model.

## 10. Current automation boundary

The GitHub Actions workflow currently performs build and source validation only:

- Builds the .NET 8 Functions project.
- Checks JavaScript syntax.
- Parses the Copilot custom connector JSON.

It does not deploy the Function App, import a Dataverse solution, upload web resources, configure Azure settings or publish the Copilot agent. Those are manual deployment steps in the current repository.

## Further reading

- [Production deployment and release guidance](production-deployment.md)
- [Troubleshooting](troubleshooting.md)

## Related documentation

- [Architecture](architecture.md)
- [Data model](data-model.md)
- [Scoring engine](scoring-engine.md)
- [Local setup](setup.md)
- [Copilot Studio agent](copilot-agent.md)
