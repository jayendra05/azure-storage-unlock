# Azure Storage Account Unlock

This repository contains a manually triggered GitHub Actions workflow that inspects management locks affecting one Azure Storage Account and, after an explicit request and protected-environment approval, removes selected locks at their original scopes.

## Authentication

This version uses Azure Service Principal authentication with a client secret stored in GitHub Actions Secrets. It does not use OIDC or federated credentials.

Create these GitHub repository secrets:

- `AZURE_CLIENT_ID` — Entra application (client) ID.
- `AZURE_TENANT_ID` — Entra directory (tenant) ID.
- `AZURE_CLIENT_SECRET` — newly generated client secret **Value**, not Secret ID.

Never put the secret in YAML, README files, workflow inputs, or commits. Revoke any previously exposed secret and generate a fresh one.

## Workflow

1. Manually trigger `Unlock Azure Storage Account`.
2. Enter subscription ID, resource group, Storage Account, optional lock name.
3. First select `NO - inspect only` and review the run summary.
4. For deletion, rerun with `REMOVE`. The deletion job waits for approval through the `azure-lock-approval` GitHub Environment.
5. The workflow verifies that selected locks are gone.

A blank lock name selects all applicable `CanNotDelete` and `ReadOnly` locks found affecting the Storage Account at its own, Resource Group, or Subscription scope. Parent-scope locks are deleted using their original lock resource IDs.

See `SETUP-GUIDE.md` for complete instructions and `azure-role-definition.json` for the custom Azure role definition.
