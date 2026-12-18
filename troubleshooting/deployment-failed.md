# Azure deployment failed: checklist

The top error is usually "see inner details". Find the real one first.

- [ ] **Read the inner error.** Resource group → Deployments → the failed deployment → Operation details. Or run `az deployment operation group list -g <rg> -n <deployment>`. The first failed operation holds the real cause.
- [ ] **Quota exceeded.** Errors like `QuotaExceeded` or `OperationNotAllowed` mean the subscription limit for that VM size or region is used up. Check with `az vm list-usage -l <region>` and ask for more quota or pick another size.
- [ ] **SKU not available in the region.** Check `az vm list-skus -l <region> --size <name>` for restrictions. Try another zone, size or region.
- [ ] **Blocked by Azure Policy.** `RequestDisallowedByPolicy` names the policy. Fix the template to comply, or ask for an exemption.
- [ ] **Resource provider not registered.** `MissingSubscriptionRegistration` means you need `az provider register --namespace <Microsoft.X>`.
- [ ] **Name already taken.** Storage accounts, web apps and Key Vaults need globally unique names. Soft-deleted vaults also keep their name until purged.
- [ ] **Permissions.** The identity running the deployment needs rights on every resource group it touches, plus role assignment rights if the template creates roles.
- [ ] **Dependency order.** Add `dependsOn` or reference the other resource so Azure creates them in the right order.
- [ ] **Parameter or API version problem.** Run a what-if first: `az deployment group what-if`. Validate with `az deployment group validate`.
- [ ] **Subnet or network conflict.** Overlapping address ranges, a subnet that is delegated to something else, or a subnet in use will fail the deployment.
