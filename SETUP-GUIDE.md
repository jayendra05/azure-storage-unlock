# Setup guide — Azure Storage Account Unlock (Client Secret version)

This guide uses Service Principal client-secret authentication. It does not require GitHub OIDC or federated credentials.

## 0. Security

A client-secret value was previously shared in the conversation. Treat it as exposed: revoke it in Microsoft Entra ID and create a fresh secret. Do not reuse the exposed value. Never share the new value in chat or commit it to GitHub.

## 1. Create a GitHub account and repository

1. Go to https://github.com/ and sign up or sign in.
2. Click **+** (top right) → **New repository**.
3. Name it `azure-storage-unlock`.
4. Choose **Private** and create it.

## 2. Upload the project

1. Download and extract this ZIP.
2. Install GitHub Desktop from https://desktop.github.com/ and sign in.
3. In GitHub Desktop choose **File → Clone Repository**, then clone `jayendra05/azure-storage-unlock`.
4. Copy the extracted project contents into the cloned repository folder, including the hidden `.github` folder.
5. In GitHub Desktop, enter a commit summary such as `Use service principal client secret authentication`.
6. Click **Commit to main**, then **Push origin**.

The workflow file must be at `.github/workflows/unlock-storage.yml`.

## 3. Create a fresh Azure client secret

1. Open https://portal.azure.com/.
2. Go to **Microsoft Entra ID → App registrations → jayendra-personal** (or the app matching your Client ID).
3. Open **Certificates & secrets → Client secrets**.
4. Revoke/delete the previously exposed secret.
5. Click **New client secret**, enter a description such as `GitHub Actions`, choose an expiry, and click **Add**.
6. Copy the **Value** immediately. Do not copy **Secret ID**. The Value is shown only once.

## 4. Add three GitHub repository secrets

In GitHub open the repository → **Settings → Secrets and variables → Actions → New repository secret**.

Create:

| Secret name | Value |
|---|---|
| `AZURE_CLIENT_ID` | Application (client) ID |
| `AZURE_TENANT_ID` | Directory (tenant) ID |
| `AZURE_CLIENT_SECRET` | Fresh client secret **Value** |

Do not create an OIDC federated credential for this version. Do not put the client secret in any repository file.

## 5. Azure RBAC permissions

The Service Principal needs these Azure Resource Manager actions:

- `Microsoft.Storage/storageAccounts/read`
- `Microsoft.Resources/subscriptions/resourceGroups/read`
- `Microsoft.Authorization/locks/read`
- `Microsoft.Authorization/locks/delete`

The included `azure-role-definition.json` is a custom role definition template. Replace `YOUR-SUBSCRIPTION-ID` in its `AssignableScopes` with the actual subscription ID before an Azure administrator creates it.

To assign it, use the **Enterprise application/service principal Object ID**, not the App Registration Object ID:

```bash
az role definition create --role-definition ./azure-role-definition.json

az role assignment create \
  --assignee-object-id YOUR-SERVICE-PRINCIPAL-OBJECT-ID \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Lock Operator - Limited" \
  --scope "/subscriptions/YOUR-SUBSCRIPTION-ID"
```

The role assignment must be at Subscription scope if the workflow is allowed to delete Subscription-level locks. This permission can delete any management lock in that subscription, not just locks affecting this Storage Account. If that is too broad, do not grant subscription-scope lock deletion and remove Subscription-scope lock handling from the workflow.

The person creating the role and assignment needs appropriate Azure role-administration permissions. Allow time for RBAC propagation.

## 6. Protect the deletion job

1. In the repository, go to **Settings → Environments**.
2. Click **New environment**.
3. Name it exactly `azure-lock-approval`.
4. Configure **Required reviewers** and add a trusted reviewer, if supported by your GitHub plan/repository settings.
5. Save.

If required reviewers are not available for your repository, do not use `REMOVE` against production until you have another reliable approval control. The `REMOVE` input is an explicit request, not a substitute for independent approval.

## 7. Run the workflow

1. Open the repository → **Actions**.
2. Select **Unlock Azure Storage Account**.
3. Click **Run workflow**.
4. Enter:
   - Subscription ID (pre-filled with the supplied subscription; verify it).
   - Resource Group name.
   - Storage Account name.
   - Optional exact lock name. Leave blank to select all applicable locks.
   - Confirmation: first choose `NO - inspect only`.
5. Click **Run workflow**.

Review the run summary before considering deletion. A Subscription-level lock may affect many resources across the subscription.

For deletion, rerun with `REMOVE`. The deletion job waits for the `azure-lock-approval` environment reviewer before it starts.

## 8. View logs

Open **Actions → selected run → job → step** to see logs. The run Summary contains the lock table and verification result.

## 9. Troubleshooting

| Error | What to check |
|---|---|
| `AADSTS7000215` / invalid client secret | GitHub secret must contain the secret **Value**, not Secret ID. Check for whitespace and expiry. |
| `AADSTS700016` / application not found | Verify Client ID and Tenant ID belong to the same Entra tenant. |
| `AuthorizationFailed` | Confirm the Service Principal has the custom role actions at the needed scope. |
| Storage Account not found | Verify subscription, resource group, and account name. |
| No locks found | Check the Azure portal Locks blade at Storage Account, Resource Group, and Subscription; confirm optional lock-name filter. |
| Deletion job waits | A reviewer must approve the `azure-lock-approval` environment deployment. |
| Workflow missing in Actions | Check that the YAML is committed on `main` at `.github/workflows/unlock-storage.yml`. |

## 10. Security notes

Client-secret authentication is simpler to set up than OIDC but less secure because the credential is long-lived. Restrict repository administration, rotate the secret before expiry, and revoke it immediately if exposed. Never print it or place it in workflow logs or files.

Azure management locks are inherited from parent scopes. This workflow lists locks affecting the Storage Account, derives the original scope from each lock resource ID, and deletes using that original ID. It does not attempt to delete an inherited lock directly from the Storage Account.
