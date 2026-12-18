# AKS ImagePullBackOff: checklist

Start with the exact message: `kubectl describe pod <pod>` and read the Events at the bottom.

- [ ] **Typo in the image name or tag.** Compare it with `az acr repository show-tags --name <acr> --repository <repo>`. A missing tag gives "not found".
- [ ] **Cluster can't pull from the registry.** Attach it: `az aks update -n <aks> -g <rg> --attach-acr <acr>`. This gives the kubelet identity the AcrPull role.
- [ ] **Check the role.** Make sure the cluster's kubelet identity has AcrPull on the registry. Look for `unauthorized` in the events.
- [ ] **Private registry or firewall.** If the registry uses a private endpoint or a firewall, the cluster's network must be allowed and DNS must resolve the private name.
- [ ] **Image from another registry.** Docker Hub limits anonymous pulls. Use an image pull secret, or import the image into your registry with `az acr import`.
- [ ] **Wrong pull secret.** If you use `imagePullSecrets`, check that the secret is in the same namespace as the pod and that its credentials still work.
- [ ] **Architecture mismatch.** An image built for arm64 won't run on amd64 nodes, and the reverse. Build for the node's platform.
- [ ] **Nodes can't reach the registry.** Check outbound rules, a user-defined route or a firewall that blocks the registry address.
- [ ] **Registry name has a typo.** Use the full login server, for example `<name>.azurecr.io`.
