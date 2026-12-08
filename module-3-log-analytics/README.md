# Module 3: Log Analytics Workspace and KQL

## Objective

Create or identify a Log Analytics workspace, connect a supported Azure resource using diagnostic settings, and run basic KQL queries.

## Concepts

A Log Analytics workspace is an Azure resource used to collect and analyse supported log data. Azure Monitor can route resource logs to a workspace through diagnostic settings. The available log categories depend on the resource type.

**Important:** Creating a workspace does not automatically send every resource's logs to it. You must configure diagnostic settings for each resource and select the supported categories and destination.

## Before you begin

- Confirm the active Azure subscription.
- Choose a resource group and region you are authorised to use.
- Check whether a suitable workspace already exists.
- Choose a supported Azure resource whose diagnostic settings expose log categories.
- Check potential ingestion and retention costs.
- Do not commit secrets or sensitive output to GitHub.

## Step 1: Check Azure CLI and account

```bash
az version
az account show --output table
az group list --output table
az monitor log-analytics workspace list --output table
```

If you are not signed in:

```bash
az login
```

If you have more than one subscription, list them and select the correct one:

```bash
az account list --output table
az account set --subscription "<subscription-id-or-name>"
```

## Step 2: Set lab variables

Replace the example values with your verified values. The workspace name must be globally unique.

```bash
RG="<your-resource-group>"
LOCATION="<azure-region>"
WORKSPACE="<unique-workspace-name>"
```

Confirm the resource group exists:

```bash
az group show --name "$RG" --output table
```

If you intentionally need a new resource group, create it only after checking your subscription and region:

```bash
az group create --name "$RG" --location "$LOCATION"
```

## Step 3: Create the workspace

First check whether the workspace already exists:

```bash
az monitor log-analytics workspace list \
  --resource-group "$RG" \
  --output table
```

If no suitable workspace exists, create one:

```bash
az monitor log-analytics workspace create \
  --resource-group "$RG" \
  --workspace-name "$WORKSPACE" \
  --location "$LOCATION"
```

Inspect it:

```bash
az monitor log-analytics workspace show \
  --resource-group "$RG" \
  --workspace-name "$WORKSPACE" \
  --output table
```

Retrieve its resource ID:

```bash
WORKSPACE_ID=$(az monitor log-analytics workspace show \
  --resource-group "$RG" \
  --workspace-name "$WORKSPACE" \
  --query id --output tsv)

echo "$WORKSPACE_ID"
```

## Step 4: Select a resource and inspect diagnostic categories

Set the full resource ID of a resource you are authorised to configure:

```bash
RESOURCE_ID="<full-resource-id>"
```

List diagnostic categories supported by that resource:

```bash
az monitor diagnostic-settings categories list \
  --resource "$RESOURCE_ID" \
  --output table
```

Review the output. Select only the categories you need and that are actually supported. Do not assume every resource has the same categories.

## Step 5: Create a diagnostic setting

The following is a template, not a command to run unchanged. Replace `<setting-name>` and `<supported-category-name>` with values from your resource's category list. Repeat the `--logs` option for each category you intentionally want to send.

```bash
az monitor diagnostic-settings create \
  --name "<setting-name>" \
  --resource "$RESOURCE_ID" \
  --workspace "$WORKSPACE_ID" \
  --logs '[{"category":"<supported-category-name>","enabled":true}]'
```

Some resource types expose metrics as well as logs. If you need metrics, inspect the supported metric categories and configure them using the appropriate `--metrics` parameter. Diagnostic settings do not enable every platform metric; many metrics are available directly in Azure Monitor Metrics.

Verify the setting:

```bash
az monitor diagnostic-settings list \
  --resource "$RESOURCE_ID" \
  --output table
```

Data ingestion can take time. The destination table depends on the resource and diagnostic category. Confirm the table name in the workspace before writing a query.

## Step 6: Open Logs and run basic KQL

In the Azure portal:

1. Open the Log Analytics workspace.
2. Select **Logs**.
3. Choose the appropriate table from the Tables pane.
4. Run a query for the time range in which data was sent.

Useful starter queries:

```kusto
// Check whether the Azure Activity table contains recent records
AzureActivity
| take 10
```

```kusto
// Count Azure Activity records by operation
AzureActivity
| summarize Events = count() by OperationNameValue
| order by Events desc
```

```kusto
// Show recent records from a table that exists in your workspace
AzureActivity
| where TimeGenerated > ago(24h)
| project TimeGenerated, OperationNameValue, ActivityStatusValue
| order by TimeGenerated desc
| take 50
```

These examples use the `AzureActivity` table. It contains Azure subscription activity logs only if the Activity Log has been routed to the workspace. It is not automatically populated just because a workspace exists. For resource diagnostic logs, query the table created for the selected resource and category.

## KQL building blocks

| Operator | Purpose |
|---|---|
| `take 10` | Return a sample of rows |
| `where` | Filter rows |
| `project` | Select columns |
| `summarize` | Aggregate data |
| `count()` | Count rows |
| `order by` | Sort results |
| `ago(1h)` | Represent a time one hour before now |

## Troubleshooting

- **No workspace appears:** Check the subscription and resource group.
- **Workspace creation fails:** Check permissions, name availability, region support, and subscription restrictions.
- **No diagnostic categories:** Confirm the resource ID and whether the resource type supports diagnostic settings.
- **No records appear:** Confirm the diagnostic setting is enabled, the correct categories are selected, the destination workspace is correct, and enough time has passed.
- **Table not found:** Use the Tables pane to identify the actual table. Do not assume all resources write to the same table.
- **Access denied:** Check your Azure role assignments. Creating a diagnostic setting and reading workspace data may require different permissions.

## Practical results to record

- Subscription context: `Lab subscription ID omitted or security`
- Resource group: `rg-observability-lab`
- Workspace name: `law-observability-ifeoma-lab`
- Workspace region: `southafricanorth`
- Resource monitored: `Storage account blob service(stobservabilityifeoma26 /blobServices/default)`
- Diagnostic categories enabled: `allogs (StorageRead, storagewrite, etc.) and Transaction metrics via diag-blob-logs`
- Destination table: `StorageBlobLogs`
- Query executed: `StorageBlobLogs
| where TimeGenerated > ago(1h)
| project TimeGenerated, OperationName, StatusCode, Uri
| order by TimeGenerated desc
| take 20`
- Result: Returned `ListBlobs` (HTTP 200) and `PutBlob` (HTTP 201) records for `https://stobservabilityifeoma26.blob.core.windows.net/lab-logs-test/test-blob.txt` in `law-observability-ifeoma-lab`.

## Completion checklist

- [x] I verified my Azure CLI account and subscription.
- [x] I identified or created a workspace.
- [x] I inspected the resource's supported diagnostic categories.
- [x] I configured and verified a diagnostic setting.
- [x] I identified the destination table.
- [x] I ran a KQL query and recorded the actual result.

## Key takeaway

A workspace is the log analysis destination. Diagnostic settings route supported resource logs to it, and KQL helps investigate the data that has actually arrived.
