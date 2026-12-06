# Setup guide: Azure Storage Account Unlock

This guide assumes you are new to Git, GitHub, and GitHub Actions. You do not need to install Git on your computer: you can create the repository and files directly on the GitHub website.

## 0. Security first

A client-secret **value** was included in the earlier request. Treat it as exposed and revoke it. The Azure portal's `Value` column showing `-` is normal after the secret is created: Azure only displays the secret value once. The **Secret ID is not the secret value** and cannot be used to sign in. This workflow uses OIDC and does not need any client secret.

1. Open the Azure portal: https://portal.azure.com/
2. Search for **App registrations** and open the application used by this workflow.
3. Open **Certificates & secrets** → **Client secrets**.
4. Delete/revoke the exposed secret. Create a replacement only if another application still needs password-based authentication.
5. Do not put the old or replacement secret in this repository.

This project uses OIDC, so it does not need `AZURE_CLIENT_SECRET`. The Application (client) ID and Tenant ID are identifiers, not passwords, but store them as GitHub Actions secrets as instructed below.

## 1. Create a GitHub account

1. Visit https://github.com/
2. Click **Sign up**.
3. Enter an email address, create a password, choose a username, and complete verification.
4. Verify your email if GitHub asks you to.

## 2. Create the repository

1. Sign in to GitHub.
2. Click the **+** icon in the top-right corner.
3. Choose **New repository**.
4. Repository name: `azure-storage-unlock`.
5. Choose **Private** (recommended).
6. You may select **Add a README file**.
7. Click **Create repository**.

A repository is simply the project folder stored on GitHub. A commit is a saved change.

## 3. Create the workflow file and folders

GitHub creates folders automatically when you create a file using a path.

1. Open your new repository.
2. Click **Add file** → **Create new file**.
3. In **Name your file...**, enter exactly:
   `.github/workflows/unlock-storage.yml`
4. Open the `unlock-storage.yml` file included in this ZIP with a text editor, copy its entire contents, and paste them into GitHub's editor.
5. Scroll down to **Commit changes**.
6. Use a message such as `Add Azure storage unlock workflow`.
7. Choose **Commit directly to the main branch**, then click **Commit changes**.

The leading dot in `.github` is intentional. The workflow must be under `.github/workflows/` for GitHub Actions to discover it.

## 4. Configure Azure OIDC (recommended authentication)

OIDC lets GitHub request a short-lived Azure token. No long-lived client secret is stored in GitHub.

### 4A. Identify the Azure app and service principal

In Azure portal:

1. Open **Microsoft Entra ID**.
2. Open **App registrations**.
3. Find the application whose Application (client) ID matches the app you intend to use.
4. Record its **Application (client) ID** and **Directory (tenant) ID**.
5. Open **Enterprise applications**, find the matching service principal, and confirm it belongs to the expected tenant.

The Object ID is not used by this workflow. Do not confuse the app registration's Object ID with the service principal's Object ID.

### 4B. Create two federated credentials

The workflow has two Azure-authenticated jobs: discovery runs on the `main` branch, while deletion runs in a protected GitHub Environment. Create **both** federated credentials on the same App Registration.

In App registrations → your app → **Certificates & secrets** → **Federated credentials** → **Add credential**:

**Credential 1 — branch used by discovery**

- Federated credential scenario: GitHub Actions deploying Azure resources (or equivalent GitHub option)
- Organization: your GitHub username or organization
- Repository: `azure-storage-unlock`
- Entity type: Branch
- Branch: `main`
- Name: `github-main-discovery`

**Credential 2 — protected environment used by deletion**

- Add another federated credential.
- Organization: same GitHub username or organization
- Repository: `azure-storage-unlock`
- Entity type: Environment
- Environment name: `azure-lock-approval`
- Name: `github-azure-lock-approval`

Use the issuer `https://token.actions.githubusercontent.com` and audience `api://AzureADTokenExchange`.

**Important for repositories created after July 15, 2026:** GitHub uses immutable OIDC subject claims by default for newly created repositories. The subject includes numeric owner and repository IDs. To get these IDs, open these URLs in a browser while signed in (replace `YOUR-GITHUB-OWNER`):
- `https://api.github.com/users/YOUR-GITHUB-OWNER` — find the numeric `id`.
- `https://api.github.com/repos/YOUR-GITHUB-OWNER/azure-storage-unlock` — find the numeric `id`.

For a personal account, use these exact subject patterns, replacing the owner name and both numeric IDs:
- Credential 1: `repo:YOUR-GITHUB-OWNER@OWNER_ID/azure-storage-unlock@REPO_ID:ref:refs/heads/main`
- Credential 2: `repo:YOUR-GITHUB-OWNER@OWNER_ID/azure-storage-unlock@REPO_ID:environment:azure-lock-approval`

If your GitHub repository is using the older, non-immutable subject format, the subjects instead are:
- `repo:YOUR-GITHUB-OWNER/azure-storage-unlock:ref:refs/heads/main`
- `repo:YOUR-GITHUB-OWNER/azure-storage-unlock:environment:azure-lock-approval`

Use the subject format that GitHub actually sends for your repository. Subject matching is exact and case-sensitive. The Azure portal's GitHub credential wizard may not offer the newer immutable format; if so, create the federated credential using the manual issuer/subject/audience fields.

### 4C. Give the service principal the required Azure permissions

The workflow must read the Storage Account and management locks, and delete management locks. The relevant Azure Resource Manager actions are:

- `Microsoft.Storage/storageAccounts/read`
- `Microsoft.Resources/subscriptions/resourceGroups/read`
- `Microsoft.Authorization/locks/read`
- `Microsoft.Authorization/locks/delete`

A custom role is preferable to giving the identity Owner or Contributor. The role below contains only these actions. Because the workflow also checks and may delete a Subscription-scope lock, the role assignment must be made at the subscription scope if subscription locks are in scope.

Example custom role definition (replace the subscription ID and role name as needed):

```json
{
  "Name": "Storage Lock Operator - Limited",
  "IsCustom": true,
  "Description": "Read Storage Accounts and resource groups; read and delete Azure management locks.",
  "Actions": [
    "Microsoft.Storage/storageAccounts/read",
    "Microsoft.Resources/subscriptions/resourceGroups/read",
    "Microsoft.Authorization/locks/read",
    "Microsoft.Authorization/locks/delete"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/YOUR-SUBSCRIPTION-ID"
  ]
}
```

An Azure administrator can create and assign this role using Azure CLI. First sign in to the correct tenant and subscription. Then obtain the **service principal Object ID** from the Application (client) ID and use it in the assignment:

```bash
az login --tenant cde94195-18ae-421b-b772-b3b6a96f00cc
az account set --subscription 6717d4f6-3a6e-4188-b2b8-d91c4de6e2e4

# This returns the Enterprise Application (service principal) Object ID.
SP_OBJECT_ID=$(az ad sp show \
  --id 4a53a3e4-aeb5-4790-9ebc-a0357e53cd27 \
  --query id -o tsv)
echo "$SP_OBJECT_ID"

# Create the custom role (use the included azure-role-definition.json).
az role definition create --role-definition ./azure-role-definition.json

# Assign the role at subscription scope because subscription-level locks are in scope.
az role assignment create \
  --assignee-object-id "$SP_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Lock Operator - Limited" \
  --scope "/subscriptions/6717d4f6-3a6e-4188-b2b8-d91c4de6e2e4"
```

**Important:** The Object ID you pasted (`6e6ff72e-9b7b-4ad7-9905-90ae56b2cebf`) appears in the App Registration details. Do not assume it is the service principal Object ID needed for RBAC. The command above retrieves the correct Enterprise Application Object ID. The person creating the custom role and assignment needs permission to do so (for example, a role-administration permission). Allow a few minutes for role assignment propagation.

**Least-privilege note:** `Microsoft.Authorization/locks/delete` at subscription scope can delete any management lock in that subscription. This is necessary if the workflow is allowed to remove subscription-level locks. If subscription locks must never be removed, remove subscription scope from the workflow and assign the custom role only at the resource-group scope; do not grant subscription-scope lock deletion.

## 5. Add GitHub repository secrets

In your GitHub repository:

1. Click **Settings**.
2. In the left sidebar, expand **Secrets and variables**.
3. Click **Actions**.
4. Under **Repository secrets**, click **New repository secret**.

Create these two secrets using the identifiers you supplied:

| Secret name | Value |
|---|---|
| `AZURE_CLIENT_ID` | `4a53a3e4-aeb5-4790-9ebc-a0357e53cd27` |
| `AZURE_TENANT_ID` | `cde94195-18ae-421b-b772-b3b6a96f00cc` |

Your Azure for Students subscription ID is `6717d4f6-3a6e-4188-b2b8-d91c4de6e2e4`. It is pre-filled as the default in the workflow's Subscription ID input. You can leave it as-is when running the workflow, or change it if you later use another subscription.

Do **not** create a client-secret secret for this OIDC workflow. Do not put the client secret, secret ID, or any password in YAML, README, or workflow inputs.

The subscription ID is pre-filled in the workflow's manual input as `6717d4f6-3a6e-4188-b2b8-d91c4de6e2e4`; it is not a GitHub secret. You can leave the default unchanged when triggering the workflow.

## 6. Protect the deletion job with an approval

1. In the repository, click **Settings**.
2. Open **Environments** (under the Code and automation section, depending on GitHub's current layout).
3. Click **New environment**.
4. Name it exactly `azure-lock-approval`.
5. Open its protection rules.
6. Enable **Required reviewers** and add yourself or another trusted administrator/reviewer.
7. Save the protection rules.

On GitHub plans where required reviewers are unavailable for private repositories, use a plan/repository configuration that supports environment protection rules, or keep the workflow in inspection-only mode until an appropriate approval gate is available. The workflow's `REMOVE` input is an additional explicit intent check, not a substitute for a protected reviewer gate.

## 7. Run the workflow

1. Open the repository.
2. Click the **Actions** tab.
3. In the left workflow list, click **Unlock Azure Storage Account**.
4. Click **Run workflow**.
5. Select branch `main`.
6. Enter:
   - **Azure Subscription ID** — subscription GUID.
   - **Resource Group Name** — exact resource group name.
   - **Storage Account Name** — exact Storage Account name.
   - **Lock Name** — optional. Enter the exact lock name to select only that lock. Leave blank to select all applicable locks at the three checked scopes.
   - **Confirmation** — choose `NO - inspect only` first.
7. Click the green **Run workflow** button.

### Recommended first run

Always run once with `NO - inspect only`. Open the run and inspect its **Summary**. Check the lock name, lock type, scope, and notes.

If the result is correct, run it again with `REMOVE`. The deletion job pauses at the `azure-lock-approval` environment until a required reviewer approves it. Review the discovery summary before approving.

A subscription-level lock can affect many resources across the subscription. Removing it may unlock resources other than the Storage Account. Do not approve that deletion unless you understand and accept its wider impact.

## 8. View logs and results

1. Click **Actions**.
2. Click the workflow run (the newest run is usually at the top).
3. Click the job name to expand its steps.
4. Select a step to view its logs.
5. Open the run's **Summary** for the lock table and final verification result.

A successful deletion run ends with a summary stating that all selected locks were removed and verified. A dry run states that no locks were deleted.

## 9. Common errors

| Error | What to check |
|---|---|
| `AADSTS...` / federated credential error | Check both federated credentials, exact GitHub owner/repository, branch `main`, environment name, issuer, audience, and case-sensitive subject. |
| `No subscriptions found` / subscription error | Confirm the subscription ID is correct and the service principal has the role assignment in that subscription. |
| `AuthorizationFailed` | The service principal needs the required custom role actions at the scope being inspected or changed. |
| Storage Account not found | Check subscription, resource group, and Storage Account spelling. Names are not interchangeable. |
| No applicable locks found | The account may have no management locks at those three scopes, or the lock name filter may not match. Check Azure portal → Storage Account / Resource Group / Subscription → Locks. |
| Deletion job waits | This is expected. A required reviewer must approve the `azure-lock-approval` environment deployment. |
| Lock still exists after deletion | Check the failed delete step, whether another lock exists at a parent scope, and whether the identity has `Microsoft.Authorization/locks/delete`. Re-run inspection. |
| Workflow does not appear in Actions | Confirm the file is committed to `main` at `.github/workflows/unlock-storage.yml`, and that Actions are enabled for the repository. |

## 10. Password-based service-principal authentication (not recommended)

A client-secret login can be used with `azure/login`, but it requires storing `AZURE_CLIENT_SECRET` as a GitHub repository secret and passing it to the login action. This is less secure because the secret is long-lived and must be rotated. This project intentionally does not implement that method. Prefer OIDC and revoke any secret value that was exposed.

## 11. Scope and safety notes

Azure management locks are ARM management-plane controls. `CanNotDelete` blocks deletion; `ReadOnly` blocks changes. A lock at a parent scope is inherited by child resources. To remove an inherited lock, delete the lock resource at the scope where it was created.

This workflow queries the exact Storage Account, Resource Group, and Subscription scopes. It filters to lock resources at those exact scopes and only selects `CanNotDelete` or `ReadOnly`. It does not search every resource in the subscription or remove locks on unrelated child resources.

The workflow's automatic mode selects every applicable lock found at those three scopes. Use the exact lock-name input to narrow the selection, and always inspect the run summary before approving deletion.
