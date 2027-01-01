# ODS change detection

The `ods-change-detection.yml` GitHub workflow runs the monthly ODS
reconciliation pass (07:00 UTC on the 1st of the month) and opens a GitHub
issue listing what has changed in ODS since the last run. This gives the team a
human-in-the-loop review step before any structural write touches the temporal
layer, and surfaces mergers, acquisitions, re-parentings, and status changes
that ODS has published without anyone having to watch the API manually.

The detection and reporting is done by a single command — the unified
reconciliation engine, `reconcile_ods` (see [ods-sync.md](ods-sync.md)). The
monthly job runs:

```
python manage.py reconcile_ods --mode incremental --dry-run --queue --upload-blob
```

- `--mode incremental` reconciles only what changed since the last successful
  run (a self-adjusting `/sync` window; see [ods-sync.md](ods-sync.md)).
- `--dry-run` writes no temporal rows.
- `--queue` populates the `PendingOdsChange` review queue in the production
  database, so the detected structural changes are waiting in the admin for a
  human to **Approve & apply** or **Dismiss**.
- `--upload-blob` prints the categorised report between the sentinel markers and
  uploads it to Azure Blob Storage, which is what drives the GitHub issue.

The report is **categorised** — actionable items grouped by level and change
class, with pre-2020 legacy succession references collapsed into a single count
(no more hundreds of `predecessor not in database` lines). An empty report means
no changes, and no issue is opened.

> **History.** The job previously ran `ods_change_report`, which ran three
> separate dry-run checks (`cron`, `backfill_successions --entity trust`,
> `backfill_successions --entity icb`). The single `reconcile_ods` pass covers
> those checks plus roster/status reconciliation and child re-pointing. The
> legacy `cron` and `ods_change_report` commands have been removed.

## Why the job runs in Azure

`reconcile_ods` compares the NHS ODS API against the **production** database,
which is only reachable from inside the Azure Container Apps environment.
GitHub-hosted runners cannot reach the database, so the command runs in an
**Azure Container Apps Job** that uses the same image and runtime secrets as the
live app. The GitHub workflow is only the scheduler and the issue creator:

```mermaid
graph TD
    A[GitHub Actions schedule<br/>07:00 UTC on the 1st] --> B[Azure OIDC login]
    B --> C[az containerapp job start]
    C --> D[Container Apps Job<br/>reconcile_ods --mode incremental<br/>--dry-run --queue --upload-blob]
    D --> K[Fills PendingOdsChange<br/>review queue in prod DB]
    D --> E[Uploads categorised report<br/>to blob storage]
    E --> F[Workflow downloads report<br/>from blob storage]
    F --> G{Report non-empty?}
    G -- yes --> H[GitHub issue: ODS changes detected]
    G -- no --> I[No issue]
    D -. job failed .-> J[Workflow fails:<br/>check Azure portal logs]
    F -. blob download failed .-> J
```

Each monthly run therefore does two things at once: it **fills the review
queue** (`--queue`) and **raises the notification issue** (`--upload-blob`). A
reviewer then works the `PendingOdsChange` changelist in the admin.

The command the job runs is **re-asserted by the workflow on every run** (an
`az containerapp job update --yaml` step before the job is started), so the
workflow YAML is the source of truth for the monthly command rather than the
out-of-band Azure job definition. A job that predates the `reconcile_ods`
migration (and still carried the legacy `ods_change_report` command) is healed
automatically on the next run; setting the same command is a no-op. This needs
the GitHub OIDC identity to have the **Container Apps Jobs Contributor** role on
the job (already required to start it). The CLI's YAML update also reads the
job's secrets to preserve them, so the identity needs
`Microsoft.App/jobs/listSecrets/action` permission.

## How the report reaches the issue

`--upload-blob` goes through the shared helper
`general_functions/ods_report_blob.py` (`emit_report` + `upload_report`). It
prints the report between the `<<<ODS_REPORT_START>>>` / `<<<ODS_REPORT_END>>>`
sentinel markers on stdout (so it is also readable in the job's console logs)
and uploads it to Azure Blob Storage using managed-identity auth. The GitHub
workflow downloads the blob and opens an issue if the report is non-empty.

If detection raises, the `OdsSyncRun` row is marked `failed`, the command exits
non-zero, and the job execution is marked `Failed`. The workflow then fails with
a meaningful error — no issue is posted. Check the job's console logs in the
Azure portal.

## One-off job setup

Create the job in the same Container Apps environment as the live app, with the
same runtime secrets and env vars (Container Apps secrets are per app/job, so
the values are copied from the live app):

```bash
# 1. Read the live app's secret values and env-var bindings
az containerapp secret list \
    --name <live-app-name> --resource-group <resource-group> -o json
az containerapp show \
    --name <live-app-name> --resource-group <resource-group> \
    --query "properties.template.containers[0].env" -o table

# 2. Create the job with the same values. The live image is in Azure
#    Container Registry (s/ci pushes to <registry>.azurecr.io), so the job
#    needs pull credentials — prefer a managed identity with the AcrPull
#    role over registry admin credentials.
az containerapp job create \
    --name ods-change-detection \
    --resource-group <resource-group> \
    --environment <container-apps-environment> \
    --image <registry>.azurecr.io/<live-app-name>-django:<current-live-sha> \
    --registry-server <registry>.azurecr.io \
    --registry-identity <managed-identity-resource-id> \
    --trigger-type Manual \
    --replica-timeout 1800 \
    --cpu 1.0 --memory 2Gi \
    --secrets <same name>=<same value> ... \
    --env-vars <VAR>=secretref:<same secret-name> ... \
        ODS_REPORT_STORAGE_ACCOUNT_NAME=<storage-account-name> \
        ODS_REPORT_CONTAINER_NAME=ods-change-reports \
    --command "python" "manage.py" "reconcile_ods" \
    --args=--help
```

The initial `--help` argument prevents an accidental reconciliation if the job
is started before the workflow runs. The workflow replaces the command and
clears these arguments before starting the job. Do not start it manually before
that first workflow run.

The env vars the job needs (from `settings.py` and `ods_update.py`):
`RCPCH_NHS_ORGANISATIONS_SECRET_KEY`, `POSTGRES_DB`, `POSTGRES_USER`,
`POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`, `NHS_ODS_API_URL`,
plus the report upload vars `ODS_REPORT_STORAGE_ACCOUNT_NAME` (required),
`ODS_REPORT_CONTAINER_NAME` (default `ods-change-reports`) and
`ODS_REPORT_BLOB_NAME` (default `ods-change-report.md`). HTTP-only settings
(`DJANGO_ALLOWED_HOSTS`, CSRF origins) must also be set correctly on the
job — Django's system checks run before the command and will fail the job
if they're misconfigured (e.g. `CSRF_TRUSTED_ORIGINS` entries missing the
`https://` scheme trigger `4_0.E001`, an Error-level check).

> **Note:** Container Apps secrets and env vars are scoped per app/job —
> they are **not** shared across a Container Apps environment. The job needs
> its own copy of every value; the commands above read them from the live
> app so nothing is retyped.

Prerequisites:

- **A storage account for the report** — the job uploads the report to a blob
  container (`ods-change-reports`) and the workflow downloads it. The job's
  managed identity needs the **Storage Blob Data Contributor** role on the
  account, and the GitHub OIDC identity (the one behind `AZURE_CLIENT_ID`) needs
  **Storage Blob Data Reader**. Without this role the workflow fails at the
  download step with a meaningful error.
- **The job needs ACR pull credentials** — the live image is private. Give a
  managed identity the `AcrPull` role on the registry and pass it via
  `--registry-identity`, or use registry admin credentials via
  `--registry-username` / `--registry-password`.
- **The GitHub OIDC identity needs job permissions** — the workflow starts and
  monitors the job and `s/ci` updates its image, so the identity behind
  `AZURE_CLIENT_ID` needs the **Container Apps Jobs Contributor** role, scoped
  to the job (or its resource group). Without it the workflow fails with
  `AuthorizationFailed` on `Microsoft.App/jobs/start/action`.
- The job is triggered `Manual` and started by the GitHub workflow — the
  schedule lives in `ods-change-detection.yml`, not in Azure.

### Keeping the job image in sync

`s/ci` updates the job's image to the same immutable `sha-<commit>` tag as the
live app on every deploy, so detection always runs the code that is in
production. If the job does not exist yet, the deploy skips the sync rather than
failing.

## Manual run

```bash
# Start the job on demand (e.g. after a suspected ODS incident)
az containerapp job start \
    --name ods-change-detection \
    --resource-group <resource-group>

# Follow the execution status
az containerapp job execution list \
    --name ods-change-detection \
    --resource-group <resource-group> -o table
```

Or use the **Run workflow** button on the `ods-change-detection` workflow in the
Actions tab (`workflow_dispatch`).

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Workflow fails at "Download report from blob storage" | Missing `Storage Blob Data Reader` role for the GitHub OIDC identity on the storage account, or the `ODS_REPORT_STORAGE_ACCOUNT_NAME` repo variable is not set. |
| Workflow fails at "Wait for job execution to finish" | The Azure job failed. Check the job's console logs in the Azure portal (Container Apps environment -> Jobs -> ods-change-detection -> Executions). |
| Job log shows "ODS_REPORT_STORAGE_ACCOUNT_NAME is not set" | `ODS_REPORT_STORAGE_ACCOUNT_NAME` env var not set on the job — `--upload-blob` fails loudly instead of silently skipping the upload. |
| Job log shows "SystemCheckError: System check identified some issues" | A Django system check is failing at startup (e.g. `4_0.E001` — `CSRF_TRUSTED_ORIGINS` values must start with `http://` or `https://`). This kills `manage.py` before the command runs. Check `DJANGO_CSRF_TRUSTED_ORIGINS` and `DJANGO_ALLOWED_HOSTS` on the job's env vars. |
| Workflow fails at "Start ODS change detection job" | The job does not exist (create it — see one-off setup) or its name does not match `ods-change-detection`. |
| Workflow shows status "unknown" | The `az containerapp job execution show` output was corrupted by stderr warnings mixed into the JSON. Fixed by capturing stdout and stderr separately. |
| Issue opened but no rows in the review queue | The job ran without `--queue`. The workflow now re-asserts `--queue` via `az containerapp job update --yaml` before each run, so this should self-heal; if it persists, check that the enforce-command step succeeded. |
