# Sentinel Table Retention Workbook

## Overview

This workbook helps security and operations teams manage total retention across tables in a Microsoft Sentinel workspace without opening and updating each table separately.

Use it to review existing settings, select the tables to update, estimate the Data Lake storage impact, and verify the results. The workflow runs inside Azure Workbooks using your portal identity; no scripts, deployments, or helper services are required.

**Current version: 1.3**

> [!NOTE]
> For guidance on deciding which data to retain and for how long, see the [Sentinel Maturity Model retention guidance](https://github.com/mathijsvermaat/Sentinel-Maturity/blob/main/guidance/retention.md). The workbook helps apply and verify those decisions; it does not choose a retention policy for your organization.

## Key features and use cases

- **Table retention management:** search and select eligible tables, review the exact scope, and confirm retention-only updates.
- **Storage cost planning:** compare estimated current and proposed monthly Lake storage costs using observed volume and your storage rate.
- **Change verification:** read current settings for multiple tables and inspect recent Azure Activity Log events.
- **Defender XDR tables:** see which XDR tables are streamed into the workspace, estimate Advanced Hunting-only volume and Data Lake cost, and continue in Defender **Tables** for tables the workbook can't change.
- **One consistent workflow:** eligible updates use the same batch method, with explicit confirmation and no additional infrastructure.

## Workbook views

| View | What you can do |
|------|-----------------|
| **Analytics tables** | Select the workspace's tables in the Analytics and Data Lake tiers, review proposed changes, and submit a prepared batch. |
| **XDR tables** | Check whether each Defender XDR table is streamed into the workspace or kept only in Advanced Hunting, estimate volume and monthly cost from Advanced Hunting, and follow the hand-off to Defender **Tables**. This view does not change settings. |
| **Costs** | Forecast current, proposed, and additional monthly Lake storage costs. This view does not change settings. |
| **Verify** | Read current table settings and investigate recent activity, including available error details and source links. |

## Prerequisites

> [!WARNING]
> Applying an update changes Azure resource settings, and longer retention can increase storage costs. Start with a small, noncritical selection and verify the results before broader use.

- A Microsoft Sentinel Data Lake-integrated Log Analytics workspace.
- Permission to read and update the workspace's table settings. See [Configure table settings](https://learn.microsoft.com/azure/sentinel/manage-table-tiers-retention) for the required permissions.
- Workspace query access for the selection and review queries.
- Read access to the workspace's `Usage` table for cost forecasts and for the XDR check in **Analytics tables**. Without it, XDR tables are skipped and other tables proceed.
- Activity Log read access for recent table operations in **Verify**.
- Optional, for the **XDR tables** estimate: the workbook opened in the **Microsoft Defender portal**, in a tenant with an eligible Microsoft Defender Suite, Microsoft 365 E5, or Microsoft 365 E7 license, which [Advanced Hunting in workbooks](https://learn.microsoft.com/azure/sentinel/update-workbooks-advanced-hunting-data) requires, with Advanced Hunting read access to each workload you select. Workbook access doesn't grant data access. The XDR status grid itself needs only workspace query access.

Defender portal access alone does not grant the required Azure permissions. Updates use your portal identity and Azure RBAC; no deployment-write permission or helper identity is needed.

## Deployment and first use

1. Download [SentinelDataLakeRetention.json](SentinelDataLakeRetention.json) using **Raw** or **Download raw file** on GitHub.
2. In Microsoft Defender, open **Microsoft Sentinel > Threat management > Workbooks** and add a workbook. Azure Monitor Workbooks is also supported, except for the Advanced Hunting estimate on the **XDR tables** tab.
3. Select **Edit > Advanced editor**.
4. Paste the downloaded JSON, then select **Apply** and **Done Editing**.
5. Select your subscription and workspace, and confirm that the table inventory loads.
6. Save a copy in your environment. Review a small selection and its cost forecast before confirming any updates.

### Initial settings

- **Target total retention:** defaults to 365 days. Total retention includes analytics retention; it is not an additional 365 days. Input accepts 30-4,383 whole days, subject to table-specific service restrictions.
- **Volume observation window:** choose 7, 30, or 90 full UTC days; the default is 30.
- **Storage pricing:** choose USD or EUR. The Lake storage rate starts at an indicative default of `0.03` USD or `0.027` EUR per billed GB-month; see [Indicative default rates](#indicative-default-rates). Check the price for your workspace region and agreement and overwrite it. Use a dot decimal, such as `0.03`.
- **Recent activity:** defaults to 7 days, with 1-, 7-, 30-, and 90-day options.
- **Detailed guidance:** select **Show** to see additional help and the **Version information** table. Public release history starts at 1.0.

When upgrading an existing copy, reimport the JSON, close any old confirmation pane, and reselect the tables.

### Apply a retention change

1. Open **Analytics tables**, enter the target, and check the tables you want to update.
2. Review each table's decision and the **Selection readiness** summary.
3. Select a prepared-change row, then select **Review retention change**.
4. Check the table names, target, and request body. Confirm only if they match your intention.
5. Refresh **Read back this change** and verify every expected table before refreshing the inventory.
6. Refresh the inventory and reselect any remaining tables before another change.

Eligible updates are grouped into batches of up to **20 tables**, with one confirmation per prepared row. A selection of 45 eligible tables produces batches of 20, 20, and 5. One selection can contain up to **800 tables**; nothing beyond the first batch is silently omitted.

## Understanding the results

### Why table counts can differ from Defender

The **Analytics tables**, **Costs**, and **Verify** inventories list table definitions returned by the selected workspace's [ARM Tables API](https://learn.microsoft.com/en-us/rest/api/loganalytics/tables/list-by-workspace?view=rest-loganalytics-2026-03-01). They are not filtered to tables with recent ingestion. A listed definition is not proof of an active connector or stored data.

The [Defender Tables page](https://learn.microsoft.com/azure/sentinel/manage-table-tiers-retention) uses a separate table-management list, with its own scope and display rules. Its item count need not match this workspace inventory. Do not interpret the difference as a count of empty tables or missing connectors; Defender can also list tables without data. Defender also lists **XDR** tables kept in the XDR default tier, which aren't stored in the workspace; the **XDR tables** view covers those.

In **Costs**, distinguish the selected inventory from the rows contributing to the estimate:

| Count | Meaning |
|-------|---------|
| **Selected inventory tables** | Selected table definitions, including those without a usable estimate. |
| **With cost estimate** | Selected tables with usable `Usage` records in the chosen 7-, 30-, or 90-full-UTC-day window and valid forecast inputs. |
| **Without estimate** | Selected tables whose cost could not be estimated. Check the per-table reasons; missing usage does not prove a table is empty or has no storage cost. |

### Analytics tables: decisions and scope

| Decision | Meaning |
|----------|---------|
| **INCREASE** | The table is eligible and its current total retention is below the target. |
| **SKIPPED** | No update is needed or supported for this table. Read the row's reason; tables already at or above the target keep their current setting. |
| **BLOCKED** | Invalid input, missing metadata, or a stale/conflicting selection prevents request preparation. Refresh and review the reported reason. |

Only eligible tables in the selected workspace can be updated. Search-result and restored tables are excluded.

Defender XDR tables without workspace `Usage` in the last 3 days are **SKIPPED** with the reason *XDR table without workspace Usage in the last 3 days - manage in Defender Tables*. Other tables in the same selection continue. See [XDR tables](#xdr-tables-advanced-hunting-and-the-data-lake).

**Search only filters the display; it does not clear earlier selections.** Check the exact table names in the preview and confirmation. The **Costs** and **Verify** views have their own selections.

### XDR tables: Advanced Hunting and the Data Lake

Defender XDR tables are stored in one of two places, and the right way to extend retention depends on which one applies:

| Where the data is | How the workbook recognizes it | What the workbook does | Where to change retention |
|-------------------|--------------------------------|------------------------|---------------------------|
| **Streamed into the workspace** (XDR connector, or extended retention set in Defender **Tables**) | Workspace `Usage` in the last 3 days | Full **Analytics tables**, **Costs**, and **Verify** flow with measured volume | This workbook or Defender **Tables** |
| **Advanced Hunting only** (XDR default tier: 30 days, or 90 days for supported tables with an eligible license; see [Included 90-day retention](#included-90-day-retention)) | No workspace `Usage` in the last 3 days | Read-only status and an optional Advanced Hunting volume and cost estimate | Defender **Tables** only |

**Why the workbook doesn't apply retention to Advanced Hunting-only tables:** Defender starts streaming an XDR table into the workspace when you save its retention in Defender **Tables**. That uses Defender's own table-management service. Microsoft doesn't document an Azure Resource Manager operation that does the same, and a workspace-only PATCH could report success without changing what is stored. Recent workspace `Usage` is the only streaming evidence the workbook can read, so **Analytics tables** skips XDR tables without `Usage` in the last 3 days and hands off to Defender instead of reporting a misleading success. A quiet but streamed table can be skipped too; change it in Defender.

#### Included 90-day retention

The 90-day retention benefit depends on your license, not on an ISOC or Sentinel workspace. Since November 15, 2026, tenants with an eligible Microsoft Defender Suite, Microsoft 365 E5, or Microsoft 365 E7 license keep [supported Defender tables](https://learn.microsoft.com/defender-xdr/integrated-security-operations-data-billing-retention#90-day-retention) in Advanced Hunting for up to 90 days as included retention, without streaming them into a workspace. Microsoft documents this benefit as part of ISOC eligibility.

- Other tenants keep native Defender data in Advanced Hunting for 30 days.
- `AgentsInfo` and `IdentityAccountInfo` are exceptions: they stay at 30 days.
- To keep data longer, extend retention in Defender **Tables**. For eligible tenants, extended retention of supported tables starts at 180 days and is charged; it applies to new data and isn't backfilled.

The **Included retention (eligible license)** column in the status grid shows each table's benefit. The workbook doesn't read your license; it shows what applies if your tenant is eligible.

#### Status grid

The **XDR tables** view lists the Advanced Hunting tables from Microsoft's published schema with their workload, Defender management path, and included retention for eligible licenses, joined with 30 days of workspace `Usage`:

| Status | Meaning | Next step |
|--------|---------|-----------|
| **STREAMED** | The table has workspace `Usage` in the last 3 days. | Use **Analytics tables**, **Costs**, and **Verify** like any other table. |
| **NO RECENT DATA** | Workspace `Usage` in the last 30 days, but none in the last 3 days. Streaming may have stopped, or the table is quiet. | Confirm in Defender **Tables**. **Analytics tables** skips it until data arrives again. |
| **ADVANCED HUNTING ONLY** | No workspace `Usage` in the last 30 days. | Optionally estimate below, then set retention in Defender **Tables**. |
| **NOT INGESTED** | Defender Vulnerability Management (`DeviceTvm*`) data, which [isn't ingested into Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/connect-microsoft-365-defender). | Query it in Advanced Hunting. |

**Defender management** distinguishes Defender XDR connector tables, other supported Defender tables (confirm options in Defender **Tables**), and tables listed for status only that the estimate doesn't model. Only the first two groups and the Vulnerability Management tables are subject to the **Analytics tables** skip rule. Defender decides which settings each table supports; the workbook doesn't enforce Defender's per-table options. `IdentityInfo` isn't listed: Sentinel UEBA writes a workspace table with the same name, so the workbook treats it like any other workspace table.

#### Advanced Hunting estimate

There is no `Usage` table in Advanced Hunting, so the estimate uses record counts:

1. Select tables in the status grid, choose the window (1, 7, or 14 full UTC days), the size method, and the destination tier, and check the rates. Data Lake tier rates start at the [indicative defaults](#indicative-default-rates); the Analytics tier has no ingestion default, so enter your own price.
2. Choose **Run Advanced Hunting estimate**. The workbook generates one count query per selected table from a fixed allow-list and runs them in Advanced Hunting with `union isfuzzy=true`, so a table that Advanced Hunting can't resolve is reported per row instead of failing the whole query.
3. Bytes per record are either **measured** with `estimate_data_size(*)` over up to 1,000 rows from the last full UTC day, or **assumed** to be 1,000 bytes, the figure in Microsoft's [Advanced Hunting capacity-estimate query](https://learn.microsoft.com/defender-xdr/streaming-api-event-hub#estimating-initial-event-hub-capacity).

| Column | Meaning |
|--------|---------|
| **Est. GB / day** | Records per day × bytes per record ÷ 10^9. |
| **Ingestion + processing** | Est. GB/day × 30.4375 × (ingestion charge + processing charge). For the Analytics tier, enter your analytics or extended-retention price as the ingestion charge and 0 for processing. |
| **Lake storage** | Est. GB/day × lake days ÷ 6 × storage rate. Data Lake tier: lake days = target total retention. Analytics tier: target minus the analytics retention you enter. |
| **Total** | Ingestion + processing + Lake storage, as a steady-state monthly amount. |

The results appear in two grids, like on **Costs**:

- **Monthly XDR Data Lake cost - estimated tables** is the summary: the number of selected tables with and without an estimate, the total estimated GB per day and per month, and the monthly ingestion + processing, Lake storage, and total cost. Its status is **ESTIMATED** when every selected table has an estimate, and **PARTIAL SUBTOTAL** when some don't; the totals then cover only the estimated tables. **VOLUME ONLY** means volumes are available but a rate is missing or invalid.
- **Advanced Hunting volume and monthly cost by table** shows each selected table, its estimate, and the reason when it can't be estimated.

The components follow Microsoft's [retention pricing guidance](https://learn.microsoft.com/azure/sentinel/manage-table-tiers-retention-isoc#retention-pricing): the Data Lake tier combines ingestion, processing, and storage charges, with storage billed at 6:1 compression. Treat the result as planning input, not a quote. `estimate_data_size()` approximates data size, and Microsoft notes that streamed volume can exceed it. Compare with the retention price Defender shows in **Manage table** before you save.

#### Apply in Defender and verify

1. In the Defender portal, open **Tables**: **Setup & Configuration > Data management > Data & connectors > Tables**, or **Microsoft Sentinel > Configuration > Tables**, depending on your portal navigation.
2. Select the table, then **Manage table**. Choose the **Data Lake tier** (lake only) or the **Analytics tier**, set the retention, review the warnings and estimated price, then **Save**. Repeat per table. Available values depend on the table and your license.
3. Once data arrives, the table shows **STREAMED** in the workbook. From then on, use **Analytics tables** for later total-retention increases in bulk, and **Verify** to confirm.

> [!WARNING]
> Don't reset an XDR table to 30 days analytics and 30 days total retention: that [stops streaming](https://learn.microsoft.com/azure/sentinel/manage-table-tiers-retention#manage-xdr-data-in-microsoft-sentinel) for the table. **Configure workspace** on the Defender **Tables** page stops workspace ingestion of supported XDR tables unless their analytics retention is 180 days or more. Extended retention applies to new data; Defender doesn't backfill earlier XDR data.

### Costs: estimated monthly storage spend

Choose the observation window, currency, storage rate, and tables to forecast. The estimate uses observed data volume and the table retention settings.

| Spend column | Meaning |
|--------------|---------|
| **Est. current Lake spend** | Estimated monthly Lake storage with the current settings, not actual invoiced spend. |
| **Forecast Lake spend** | Estimated monthly Lake storage with the proposed settings. |
| **Monthly difference** | Forecast minus estimated current spend. |

These are steady-state estimates, not the next invoice. Additional retained data accumulates gradually. Missing volume produces **NO ESTIMATE**, not zero cost.

The summary adds only tables with valid estimates. If some selected tables cannot be estimated, it displays a **PARTIAL SUBTOTAL**, with **With cost estimate** and **Without estimate** counts. Spend and observed volume cover only the estimated tables, not the whole selection; check the per-table reasons for exclusions. If none can be estimated, the summary's monetary and volume fields remain blank. When all selected tables can be estimated, the summary includes all of them.

USD/EUR selects the denomination of the rate and results; it does not convert prices. Changing the currency loads that currency's indicative default rate; overwrite it with your own price. Displayed decimal separators follow your portal's regional format, with 2-4 decimal places.

#### Indicative default rates

The rate fields start with indicative defaults so that a forecast appears straight away. They are rounded up from historical Microsoft pay-as-you-go list prices for the Microsoft Sentinel data lake, so they're at or above the list price in most regions:

| Rate | USD | EUR | Used in |
|------|----:|----:|---------|
| Data Lake storage (per billed GB-month) | 0.03 | 0.027 | **Costs** and **XDR tables** |
| Data Lake ingestion (per GB) | 0.075 | 0.07 | **XDR tables**, Data Lake tier |
| Data processing (per GB) | 0.15 | 0.14 | **XDR tables**, Data Lake tier |

> [!IMPORTANT]
> Prices differ by region, currency, and agreement, and they change over time. Check the [Microsoft Sentinel pricing page](https://azure.microsoft.com/pricing/details/microsoft-sentinel/) for your workspace region, or your agreement, and overwrite the defaults before you use an estimate for budgeting. The defaults are planning aids, not a price quote.

### Verify: current settings and supporting activity

> [!IMPORTANT]
> A successful batch notification does not prove that every table changed. An outer HTTP 200 response can contain individual failures. Always read back the settings.

After submitting an update:

1. Refresh **Read back this change**, or select the tables in **Verify**.
2. Check that every expected table is present and total retention matches the reviewed target.
3. Check that provisioning state is **Succeeded** and analytics retention and other table properties are unchanged.
4. Refresh the same tables in Defender and confirm the settings there.

**Recent table activity** loads automatically for the selected tables. It shows Azure's operation description, status, initiator, and available error details and correlation IDs. No diagnostic setting or log export is required.

- **View event JSON** opens the returned activity record. It may contain identity/network details; redact these before sharing.
- **Open Azure Activity Log** opens the workspace's history. Use the event time and correlation ID to find the original record; the link is not event-specific.
- Azure may omit old/new retention values, and table-write events can also come from other administrators or tools. A matching current value does not prove which request caused it.

An empty or partial read-back is not success. Investigate missing rows, mismatched settings, read errors, or incomplete provisioning.

## Troubleshooting and limitations

| Symptom or limitation | What to check |
|-----------------------|---------------|
| More tables than on Defender's Tables page | The workbook lists workspace table definitions, not just tables with usage. Defender uses a different table-management list. See [Why table counts can differ from Defender](#why-table-counts-can-differ-from-defender). |
| No workspace listed, or **Workspace & target** shows an error | Reimport the latest workbook and check the signed-in account's subscription/workspace access. |
| No prepared change | Review the target, selected rows, and readiness reasons. Refresh the inventory and reselect; some tables may already meet the target or be ineligible. |
| **PARTIAL SUBTOTAL** | The summary includes only tables with valid estimates. Check **Without estimate** and the per-table reasons before treating it as the cost of the full selection. |
| **NO ESTIMATE** in the summary, or blank summary spend | No selected table has a valid estimate. Check the storage rate, query permissions, observation window, and `Usage` coverage. Missing data is not zero usage. |
| Unexpected currency or decimal formatting | Enter the rate with a dot decimal. Match the rate to the selected currency; no exchange-rate conversion is performed. Output uses your regional format. |
| Rate changed back to a default | Changing the currency (or, on **XDR tables**, the tier) loads that selection's indicative default. Enter your own rate again after changing it. |
| No recent activity | Events can take 3-20 minutes to appear. Check the lookback and Activity Log permissions; activity access is independent of table-settings access. |
| Incomplete activity history | Only the first API page is displayed. A warning indicates more history is available; shorten the lookback or open Azure Activity Log. |
| Some tables did not change | A batch can partially succeed. Investigate the failed or missing results, then refresh and retry only the tables that still need an update. There is no automatic retry or rollback. |
| XDR table **SKIPPED** in **Analytics tables**, or **NO ESTIMATE** in **Costs** | **Analytics tables** skips XDR tables without workspace `Usage` in the last 3 days; **Costs** can't estimate tables without `Usage` in its window. Use the **XDR tables** view and Defender **Tables**. A streamed but quiet table is treated the same way; change it in Defender. |
| XDR estimate: unsupported query type or data source | Advanced Hunting in workbooks works only in the Defender portal, for a tenant with an eligible Microsoft Defender Suite, Microsoft 365 E5, or Microsoft 365 E7 license. Open the workbook in Defender, or use the retention price in Defender **Manage table**. The rest of the workbook is unaffected. |
| XDR estimate: access denied, or a workload returns nothing | Workbook access doesn't grant data access. Request Advanced Hunting read access to the workload through Unified RBAC. |
| XDR estimate: quota, CPU, or timeout error | Advanced Hunting enforces per-query and per-tenant limits, and the summary and per-table grids each run the estimate. Use the 1-day window or the 1,000-byte assumption, select fewer tables, or try later. |
| XDR estimate: error naming one table or column | A preview table, schema change, or workload not deployed. Deselect that table and run again. |
| **NO ESTIMATE: not returned by Advanced Hunting** | Advanced Hunting didn't resolve the table, for example because the workload isn't licensed or you lack access. Expected for workloads you don't use. |
| **STREAMED** in the workbook, but Defender shows the XDR default tier | Streaming stopped within the last 3 days. Trust Defender **Tables**; the status changes when recent `Usage` stops. |
| **NO RECENT DATA** for an XDR table | Workspace `Usage` exists in the last 30 days but not in the last 3 days. Confirm streaming in Defender **Tables**; **Analytics tables** skips the table until data arrives again. |

**Before confirming:** an open confirmation pane is a snapshot. If you change the selection, workspace, or target, close it and review the newly prepared change. The preview does not lock the settings against another administrator's changes; refresh first and avoid concurrent administration.

**Forecast limitations:** the model assumes future volume follows the observed daily average. It does not measure physical Lake occupancy and excludes ingestion, processing, queries, analytics storage, tax, and changes to discounts. Increasing retention does not restore deleted data or backfill data from before Lake onboarding.

**XDR estimate limitations:** record counts come from Advanced Hunting, which keeps 30 days of native Defender data, or 90 days for supported tables with an eligible license; sizes are estimates, not billed volume. The included 90-day retention, extended analytics retention charges, commitment tiers, tax, and query costs aren't modeled, and the default rates are indicative. The table list reflects Microsoft's documentation at release; new or renamed Advanced Hunting tables need a workbook update.

For issues, include the workbook version, relevant status/error, and sanitized reproduction steps in [GitHub Issues](https://github.com/mathijsvermaat/Sentinel-Table-Retention-Workbook/issues). Do not share access tokens, cookies, credentials, or an unredacted browser HAR.

## How it works / technical details

### Data sources

| Source | Purpose |
|--------|---------|
| Azure Resource Graph | Discover accessible Log Analytics workspaces. |
| ARM Tables API | Read table settings and submit explicitly confirmed retention updates. |
| `Usage` | Aggregate observed table volume for storage forecasts. |
| Azure Activity Log | Provide supporting operation/status evidence for selected tables. |
| Advanced Hunting | Optional, read-only record counts and size samples for selected XDR tables (Defender portal only). |

### Retention requests

Each prepared change uses `POST /batch?api-version=2020-06-01`. Each inner request is a PATCH to its table URL using API version `2026-03-01`, with only this property:

```json
{
  "properties": {
    "totalRetentionInDays": 365
  }
}
```

Schema, table plan, and analytics-retention settings are not submitted. The same batch endpoint is used for every selection. Read-back uses a fresh GET, not a captured receipt from the write; the workbook does not display individual batch-response statuses as an execution report.

### Storage calculation

```text
Observed GB = sum(Usage.Quantity in MBytes) / 1000
Average GB/day = observed GB / full UTC observation days
Proposed total retention = max(current total retention, target)
Paid Lake days = max(total retention - applicable analytics allowance, 0)
Monthly storage cost = average GB/day x paid Lake days / 6 x storage rate
```

For tables mirrored from analytics, the allowance is their analytics retention. For Lake-only tables, it is zero, so all retained days are modeled as billable.

The divisor **6** is Microsoft's documented Lake storage billing compression factor. Enter the rate per billed GB-month; do not divide it by six again.

For a table currently at **90 days total and 90 days analytics retention**, 60 GB observed over 30 days, and an **illustrative** rate of 0.03 per billed GB-month:

| Target total retention | Paid Lake days | Estimated monthly storage |
|------------------------|---------------:|--------------------------:|
| 180 days | 90 | 0.90 |
| 270 days | 180 | 1.80 |
| 365 days | 275 | 2.75 |

These are example calculations, not a price quote. Amounts use the currency of the entered rate.

### XDR estimate queries

The XDR status grid joins a fixed table list with `Usage` from the last 30 days. Two hidden workspace queries then build the Advanced Hunting text from that allow-list only; a selected name must exactly match a listed table, so selection values can't inject query text. Each table becomes one leg:

```kusto
(DeviceEvents
 | where Timestamp >= WindowStart and Timestamp < WindowEnd
 | summarize Records=count(), DaysWithData=dcount(startofday(Timestamp)), LastEvent=max(Timestamp)
 | extend TableName='DeviceEvents')
```

`CallActivityEvents` uses `ActivityTimestamp`, its event-time column in Advanced Hunting. The **measured** method adds a second leg per table that takes up to 1,000 rows from the last full UTC day and sums `estimate_data_size(*)`. The summary and per-table grids run `union isfuzzy=true` over the legs plus a typed zero-row placeholder leg, so tables Advanced Hunting can't resolve are reported per row instead of failing the query. Both grids share the same per-table calculation, so the summary always equals the sum of the estimated rows. They use the workbook's Advanced Hunting data source (`queryType: advancedHunting`) and never write.

```text
Est. GB/day = records in window / window days x bytes per record / 10^9
Ingestion + processing per month = Est. GB/day x 30.4375 x (ingestion charge + processing charge)
Lake storage per month = Est. GB/day x lake days / 6 x storage rate
Lake days = target total retention (Data Lake tier) or target - analytics retention (Analytics tier)
```

In **Analytics tables**, the Defender-managed XDR table names and a 3-day `Usage` lookup add one decision rule: an XDR table without recent workspace `Usage` is skipped. The lookup also uses `union isfuzzy=true` with a placeholder leg, so if `Usage` can't be read, XDR tables are skipped and other tables proceed. The rule is identical in the preview, selection status, prepared batches, and confirmation gate, so a skipped table never reaches a request.

## Related resources

- [Sentinel Maturity Model retention guidance](https://github.com/mathijsvermaat/Sentinel-Maturity/blob/main/guidance/retention.md)
- [Microsoft Sentinel table settings](https://learn.microsoft.com/azure/sentinel/manage-table-tiers-retention)
- [Microsoft Sentinel pricing and billing](https://learn.microsoft.com/azure/sentinel/billing)
- [Log Analytics retention and PUT/PATCH behavior](https://learn.microsoft.com/azure/azure-monitor/logs/data-retention-configure)
- [Tables - Update REST API](https://learn.microsoft.com/en-us/rest/api/loganalytics/tables/update?view=rest-loganalytics-2026-03-01)
- [Usage table reference](https://learn.microsoft.com/azure/azure-monitor/reference/tables/usage)
- [Workbook ARM actions](https://learn.microsoft.com/azure/azure-monitor/visualize/workbooks-link-actions)
- [Azure Activity Log](https://learn.microsoft.com/azure/azure-monitor/platform/activity-log)
- [Manage XDR data in Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/manage-table-tiers-retention#manage-xdr-data-in-microsoft-sentinel)
- [Manage tables, tiers, and retention in ISOC](https://learn.microsoft.com/azure/sentinel/manage-table-tiers-retention-isoc)
- [Included 90-day retention for supported Defender data](https://learn.microsoft.com/defender-xdr/integrated-security-operations-data-billing-retention#90-day-retention)
- [Update workbooks to use Advanced Hunting data](https://learn.microsoft.com/azure/sentinel/update-workbooks-advanced-hunting-data)
- [Advanced Hunting schema tables](https://learn.microsoft.com/defender-xdr/advanced-hunting-schema-tables)
- [Original Sentinel retention workbook](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/ArchivingBasicLogsRetention.json)
- [Microsoft's native batch workbook example](https://github.com/Azure/Azure-Sentinel/blob/master/Tools/Archive-Log-Tool/ArchiveLogsTool-Workbook/Basic-Archive-Logs-Tool.json)

[Nicolas Suter's article on managing table retention with Bicep](https://nicolasuter.ch/sentinel-table-retention-bicep/). His guide is also a useful starting point for teams that prefer to manage retention as code.