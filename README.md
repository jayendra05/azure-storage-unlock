# Azure Storage Account Unlock

A manually triggered GitHub Actions workflow that inspects Azure management locks affecting one Storage Account and, after an explicit request and GitHub Environment approval, removes the selected lock resources at their **original scopes**.

## What it does

- Uses Azure CLI and `azure/login@v2`.
- Uses GitHub OIDC (federated identity); no client secret is required.
- Accepts subscription ID, resource group, Storage Account, and optional exact lock name.
- Inspects locks at the Storage Account, its Resource Group, and its Subscription.
- Reports lock name, type, scope, and notes in the GitHub Actions run summary.
- Only selects `CanNotDelete` and `ReadOnly` locks at those exact scopes.
- Deletes the lock resource ID, which means an inherited lock is deleted at its original parent scope.
- Verifies that every selected lock is gone.

## Important behavior

- Leave `Lock Name` blank to select **all applicable locks** found at the three inspected scopes. A subscription-level lock can affect many resources, not just this Storage Account. Review the summary carefully.
- Enter an exact lock name to limit the operation to that one name.
- Choose `NO - inspect only` for a non-destructive inspection.
- Choose `REMOVE` to request deletion. The removal job also waits for approval from a reviewer configured on the `azure-lock-approval` GitHub Environment.
- This workflow does not remove locks at unrelated child-resource scopes.
- A lock can still prevent changes even if another lock was removed. Run inspection again after removal.

## Files

- `.github/workflows/unlock-storage.yml` — complete workflow.
- `SETUP-GUIDE.md` — step-by-step setup for a first-time GitHub user.

Start with `SETUP-GUIDE.md`. Do not add Azure credentials to any file in this repository.


## Preconfigured Azure subscription

The manual Subscription ID input is pre-filled with the Azure for Students subscription ID supplied for this setup: `6717d4f6-3a6e-4188-b2b8-d91c4de6e2e4`. The Application (client) ID and Tenant ID remain GitHub Actions secrets; no client secret is used.
