# Troubleshooting

Use this as a first-pass checklist. Confirm the failing layer before changing code or permissions.

## Azure Functions

### Function App starts locally but not in Azure

1. Confirm the Function App uses Functions runtime v4 and the .NET 8 isolated worker stack.
2. Confirm `FUNCTIONS_WORKER_RUNTIME` is `dotnet-isolated`.
3. Confirm `AzureWebJobsStorage` is configured and reachable.
4. Review Application Insights and the Function App log stream for the first startup exception.
5. Confirm the deployed package was built from the expected repository commit.

### A function returns 401 or 403

- Confirm the request includes a valid function key for the deployed Function App/function.
- Confirm the key belongs to the same environment as the function URL.
- For the Copilot custom connector, confirm its API-key security definition sends the key in the `code` query parameter.
- Never paste keys into issue reports or commit them.

### Function is listed but the request fails

Check the invocation log and response body. Distinguish a bad request (for example, invalid profile or record GUID) from a missing Dataverse row, permission failure or Azure OpenAI error. Run readiness before attempting a normal scoring run.

## Dataverse connection and permissions

### Dataverse authentication fails

- Verify `DataverseUrl` is the full URL of the intended environment.
- Verify `DataverseClientId`, `DataverseClientSecret` and `DataverseTenantId` belong to the same Entra app registration and tenant.
- Confirm the app registration has been added to the target environment as an application user.
- Confirm the secret has not expired and the Function App has loaded the updated settings.

The current `DataverseConnection` implementation uses client-secret authentication, not managed identity.

### Dataverse returns insufficient privileges

Review the application user's security role. It needs read access to Health Score Profile, Data Source and Rule, plus read access to each business table and column queried by the profile. It needs create/read/update privileges on Health Score Result. The engine attempts to assign the result to the scored record's owner; if assignment fails, check Assign privilege and ownership. Use least privilege rather than granting System Administrator as a workaround.

### Readiness reports invalid rules or skipped sources

- Confirm the profile has the intended target table and lifecycle state.
- Confirm enabled Data Sources point to valid Dataverse table logical names.
- Confirm each enabled Rule has valid FetchXML for its selected Data Source.
- Confirm each rule condition includes a lookup to the target table, or the Data Source relationship column is a valid fallback lookup.
- Confirm target and related source records exist in the same Dataverse environment.

See [data model](data-model.md) and [scoring engine](scoring-engine.md).

## Scoring results

### Preview succeeds but no row appears in Health Score Result

This is expected when `preview=true`. Preview calculates and returns a result without persisting it. Remove preview only when you intend to create a real result.

### Score is unexpectedly low or high

1. Run readiness and resolve warnings first.
2. Inspect rule match counts and per-source contributions.
3. Confirm source weights reflect the intended maximum contribution; a weight is a cap, not a multiplier.
4. Check that rules include the intended business signals (for example, current/open records rather than all historical records).
5. If AI is enabled, inspect itemised adjustments and evidence validation. Compare final score with deterministic rule score.
6. Use `debug=true` only in a controlled test because it can return evidence text sent to the model.

See [scoring-engine.md](scoring-engine.md) for the formula and guardrails.

### AI review fails or score falls back to rule score

- Confirm `OpenAIEndpoint`, `OpenAIKey` and `OpenAIDeploymentName` are correct.
- Confirm the deployment exists in the configured Azure OpenAI resource and supports the request format used by the project.
- Check quota, throttling and request errors in Azure OpenAI logs.
- If AI is disabled on the profile, final score is expected to equal rule score.

## Dynamics web resources and dashboard

### Landing page or review dialog cannot call the Function App

- Check `FUNCTION_BASE` in `reliance_reviewactivate.js` includes the deployed Function App's `/api` base URL.
- Confirm the function key is valid for that Function App.
- Check browser developer tools for network, CORS or JavaScript errors.
- A key embedded in a web resource is visible to users with access to the page. Do not treat it as a secure production secret store.

### Dashboard shows sample data

The dashboard uses sample data when opened outside its expected Dynamics host context. Open it inside the model-driven app and confirm the current profile and Dataverse data are available.

### Dashboard loads but View all links fail

Update the `CONFIG.views` identifiers in `reliance_healthdashboard.html` to the Health Score Result system-view IDs in the target environment. View GUIDs are environment-specific.

### Profile form does not refresh the checklist

Confirm the Profile form includes the `reliance_ProfileChecklist.html` web resource and `reliance_ProfileForm.js` library. Register `HealthScoreProfileForm.onLoad` with execution context. The script refreshes the checklist after saves and subgrid loads.

### Rule condition builder does not appear or prefill

Confirm the matching PCF condition-builder control is installed and bound to the expected Rule form field. Then confirm `reliance_rulecondition.js` is added as a form library and `prefillCondition` is registered with execution context. This repository contains the helper script, not the PCF project/package.

## Copilot Studio

### Connector cannot reach the Function App

- Confirm the connector host in `HealthScoreDesigner.swagger.json` is the Function App hostname only (not the full URL or `/api` path).
- Confirm base path remains `/api` and scheme is HTTPS.
- Confirm the connector API key is configured in the `code` query parameter and is valid for all connector operations.
- Recreate or re-authenticate the connector connection after changing security settings.

### Agent cannot validate or create a draft

Check that the connector operations are added as agent tools, the correct connection is selected, and tool descriptions/instructions are current. Validate with `src/copilot-studio/samples/sample-draft.json`. Draft creation is separate from activation; an administrator must review and activate a profile.

### Embedded agent is unavailable or access is too open

Confirm `AGENT_URL` is the web app embed URL from the correct Copilot Studio environment and `AI_MODE` is set as intended. Review the channel's authentication settings. The current embedded web chat and connector-connection design has a security limitation described in [copilot-agent.md](copilot-agent.md); do not expose it broadly without an authenticated access design.

## Before escalating

Include the function name, timestamp and environment name, a redacted request (remove keys and customer data), response status/message, and relevant Application Insights exception. Never include client secrets, function keys, Azure OpenAI keys or unredacted customer evidence.
