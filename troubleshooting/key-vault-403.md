# Key Vault 403 Forbidden: checklist

Go down the list in order. Most cases stop at one of the first four.

Full guide with every command: https://azurecloudinaminute.substack.com/p/key-vault-403-forbidden

## Roles

- [ ] **Owner or Contributor isn't enough.** On an RBAC vault, reading secrets needs a data role such as Key Vault Secrets User. Check `enableRbacAuthorization` on the vault, then assign the data role at the vault scope.
- [ ] **Wrong permission model.** RBAC vaults need role assignments. Access-policy vaults need access policies. Granting the other kind does nothing.
- [ ] **Right role, wrong object type.** Secrets, keys and certificates have separate roles. Key operations need Crypto User. Key Vault Reader shows names, not values.
- [ ] **Role assigned a minute ago.** Wait several minutes and retry. Through an Entra group, a managed identity can take hours to pick it up.

## Access policies

- [ ] **A template redeploy wiped them.** Policies added by hand disappear when the vault is redeployed from a template that doesn't list them. Put every policy in the template, or move to RBAC.
- [ ] **Policy on the wrong object.** Find the object ID in the failed request. A policy that shows as "Unknown" points at an identity that no longer exists.

## Identity

- [ ] **The app uses a different identity.** Decode the app's token and compare `oid` and `appid` with the identity you granted.
- [ ] **App Service Key Vault references.** They use the system-assigned identity unless you set `keyVaultReferenceIdentity` to a user-assigned one.
- [ ] **Subscription moved tenants.** The vault still has the old tenant ID. Set the new one with `az keyvault update`, then recreate the access.
- [ ] **It's 401, not 403.** That's a token problem. The token needs the audience `https://vault.azure.net` and must come from the vault's tenant.

## Network and secret

- [ ] **Firewall.** The error says `ForbiddenByFirewall`. Run `nslookup <vault>.vault.azure.net` from the app to see whether it resolves to a private or public IP. Allow the app's network or use a private endpoint.
- [ ] **Secret disabled.** A disabled secret can't be read by anyone. Expiry doesn't block reads.
