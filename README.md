# Azure Blob Container Lease Break

This GitHub Actions project inspects and, after explicit confirmation plus protected-environment approval, breaks the lease on one named Azure Blob Storage container.

This is **not** an Azure Resource Manager management-lock remover. It operates on the Blob data plane using `az storage container lease break`.

## Workflow inputs

- Subscription ID (pre-filled with the subscription supplied by the repository owner; verify before running)
- Resource Group (for target identification and role-assignment scope)
- Storage Account name
- Exact Blob Container name
- Confirmation: `NO - inspect only` or `BREAK`

The workflow inspects the lease state first. It only attempts a break when the state is `leased` or `expired`. If the state is `breaking`, `broken`, or `available`, it reports that no break operation is needed.

## Authentication

Uses a service principal client secret stored in GitHub Actions Secrets:

- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_CLIENT_SECRET`

Never commit a client secret. Revoke any previously exposed secret and create a new one.

## Required Blob data permission

The identity needs permission to read the target container and perform the container lease action. The included custom role grants:

- `Microsoft.Storage/storageAccounts/blobServices/containers/read`
- `Microsoft.Storage/storageAccounts/blobServices/containers/lease/action`

Assign the custom role at the **individual container scope** if possible. See `SETUP-GUIDE.md`.

## Files

- `.github/workflows/break-container-lease.yml` — workflow
- `SETUP-GUIDE.md` — beginner setup and usage instructions
- `azure-container-lease-role.json` — least-privilege custom role template
