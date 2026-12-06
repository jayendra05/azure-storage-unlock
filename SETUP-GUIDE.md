# Setup guide — Break an Azure Blob Container Lease

This workflow is for an **Azure Blob Storage container lease**. It does not remove Azure Resource Manager `CanNotDelete` or `ReadOnly` locks, and it does not break an individual blob lease.

A container lease controls operations such as deleting the container. Breaking a lease ends the lease; it does not delete the container or its blobs.

## 0. Security

A client-secret value was previously shared in the conversation. Treat it as exposed: revoke it in Microsoft Entra ID and create a fresh secret. Do not reuse the exposed value. Never share the new value in chat or commit it to GitHub.

## 1. Upload this project to GitHub

1. Download and extract this ZIP.
2. Open GitHub Desktop and sign in.
3. Clone your existing repository `jayendra05/azure-storage-unlock` using **File → Clone Repository**.
4. Copy the extracted project files into the cloned repository folder, including the hidden `.github` folder.
5. The workflow file must be at `.github/workflows/break-container-lease.yml`.
6. In GitHub Desktop, commit the changes with a message such as `Replace ARM lock workflow with container lease break`.
7. Click **Push origin**.

The old management-lock workflow should be removed from `.github/workflows/` or it may continue to appear as a separate workflow in GitHub Actions.

## 2. Create a fresh client secret

1. Open https://portal.azure.com/.
2. Go to **Microsoft Entra ID → App registrations → your application**.
3. Open **Certificates & secrets → Client secrets**.
4. Revoke/delete the previously exposed secret.
5. Click **New client secret**, enter a description such as `GitHub Actions`, choose an expiry, and click **Add**.
6. Copy the **Value** immediately. Do not copy **Secret ID**. Azure shows the Value only once.

## 3. Configure GitHub repository secrets

In GitHub: repository → **Settings → Secrets and variables → Actions → New repository secret**.

Create:

| Secret name | Value |
|---|---|
| `AZURE_CLIENT_ID` | Application (client) ID |
| `AZURE_TENANT_ID` | Directory (tenant) ID |
| `AZURE_CLIENT_SECRET` | Fresh client secret **Value** |

Do not put the secret in YAML, README files, workflow inputs, or chat.

## 4. Assign permissions to the Service Principal

For Entra ID authentication to Blob Storage, the workflow needs the data-plane permission to read the container and perform the container lease operation.

The included `azure-container-lease-role.json` is a custom role template with these two actions:

- `Microsoft.Storage/storageAccounts/blobServices/containers/read`
- `Microsoft.Storage/storageAccounts/blobServices/containers/lease/action`

Replace `YOUR-SUBSCRIPTION-ID` in the JSON `AssignableScopes` with the subscription ID, then an Azure administrator can create the role:

```bash
az role definition create --role-definition ./azure-container-lease-role.json
```

Assign the role at the **specific container scope** (recommended). The scope format is:

```text
/subscriptions/SUBSCRIPTION_ID/resourceGroups/RESOURCE_GROUP/providers/Microsoft.Storage/storageAccounts/STORAGE_ACCOUNT/blobServices/default/containers/CONTAINER_NAME
```

Example command (replace all uppercase placeholders):

```bash
az role assignment create \
  --assignee-object-id SERVICE_PRINCIPAL_OBJECT_ID \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Container Lease Breaker - Limited" \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/RESOURCE_GROUP/providers/Microsoft.Storage/storageAccounts/STORAGE_ACCOUNT/blobServices/default/containers/CONTAINER_NAME"
```

Use the **Enterprise application / Service Principal Object ID**, not the App Registration Object ID. The person creating the custom role and assignment needs role-administration permissions. Allow several minutes for RBAC propagation.

Alternative: the built-in **Storage Blob Data Contributor** role includes the required container lease permission, but it grants broader container/blob data permissions. If using it, assign it at the individual container scope rather than the whole Storage Account. Microsoft documents `Microsoft.Storage/storageAccounts/blobServices/containers/lease/action` and identifies Storage Blob Data Contributor as the least-privileged built-in role for container lease operations.

## 5. Protect the break operation with approval

1. In the GitHub repository, open **Settings → Environments**.
2. Click **New environment**.
3. Name it exactly `azure-container-lease-approval`.
4. Configure **Required reviewers** and add a trusted reviewer, if supported by your GitHub plan/repository settings.
5. Save.

If required reviewers are unavailable, do not run the `BREAK` option against production until you have another approval control. The workflow input is an explicit request, not a substitute for independent approval.

## 6. Run an inspection first

1. Open the repository → **Actions**.
2. Select **Break Azure Blob Container Lease**.
3. Click **Run workflow**.
4. Enter:
   - Subscription ID: pre-filled with the supplied subscription; verify it.
   - Resource Group: exact resource group.
   - Storage Account name: exact storage account.
   - Container name: exact Blob container name (not a blob/file name).
   - Confirmation: `NO - inspect only`.
5. Click **Run workflow**.
6. Open the run Summary and verify the account, container, lease state and lease status.

## 7. Break the lease

After confirming the correct container:

1. Run the workflow again.
2. Enter the same target details.
3. Select `BREAK`.
4. Review and approve the deployment to `azure-container-lease-approval`.
5. The workflow runs `az storage container lease break` with a zero-second proposed break period and then verifies the container lease state.

Breaking a lease ends the existing lease. It does not delete the container or blobs. A client that depended on the lease may fail or need to acquire a new lease. Coordinate with the workload owner before breaking a production lease.

## 8. View logs

Open **Actions → selected run → job → step**. The run Summary shows the target container and lease properties before and after the operation.

## 9. Troubleshooting

| Error | What to check |
|---|---|
| `AuthorizationPermissionMismatch` or `AuthorizationFailed` | Assign the custom role or Storage Blob Data Contributor at the target container scope; wait for RBAC propagation. |
| `ContainerNotFound` | Check Storage Account name and exact container name. |
| `AuthenticationFailed` | Check the three GitHub secrets; `AZURE_CLIENT_SECRET` must contain the secret Value, not Secret ID. |
| `AADSTS7000215` | Client secret Value is wrong, expired, or copied incorrectly. Generate a new one if necessary. |
| Lease state is `breaking` | A break is already in progress. Wait and inspect again. |
| Lease state is `available` or `broken` | There is no active lease to break; the workflow correctly does not issue another break. |
| Workflow not visible | Confirm the workflow file is committed on the default branch under `.github/workflows/`. |

## 10. Important distinction

- **Container lease:** use this workflow and `az storage container lease break`.
- **Blob lease:** requires a blob name and `az storage blob lease break`; this workflow does not handle blob leases.
- **Azure Resource Manager lock:** `CanNotDelete` or `ReadOnly`; a different workflow using `az lock delete` is required.
- **Immutability policy or legal hold:** separate data-protection controls; breaking a lease will not remove them.
