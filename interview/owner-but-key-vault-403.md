# You're Owner on a Key Vault. Why does reading a secret return 403?

**Question.** You're Owner of a Key Vault, network access is open, and reading a secret returns 403 Forbidden. Why?

![Manage the vault vs read the secrets](../images/owner-but-key-vault-403.jpg)

**Answer.** Owner manages the vault itself: create, delete, settings, access. With the Azure RBAC permission model, reading secrets is a data plane permission, and Owner doesn't include it. You need a data role such as **Key Vault Secrets User**.

**The trap.** Owner can grant itself that role. It just doesn't have it by default.

**Wrong answers people give**

- "The secret is disabled." A disabled secret fails with its own message saying it's disabled, and only for that one secret.
- "Sign in again." A fresh token doesn't add a permission you don't have.

**Fix**

```bash
az role assignment create \
  --role "Key Vault Secrets User" \
  --assignee <your-user-or-app-object-id> \
  --scope <key-vault-resource-id>
```

Role assignments can take a few minutes to apply.

Full guide with the other 11 causes of a Key Vault 403: https://azurecloudinaminute.substack.com/p/key-vault-403-forbidden

Source: Microsoft Learn, "Provide access to Key Vault keys, certificates, and secrets with Azure role-based access control".
