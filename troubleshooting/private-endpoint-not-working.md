# Private Endpoint not working: checklist

Go down the list in order. Most cases are DNS.

- [ ] **Connection not approved.** In the private endpoint, check the connection state. "Pending" means the resource owner still has to approve it.
- [ ] **Name still resolves to a public IP.** From the app or VM, run `nslookup <name>`. For a private endpoint it should return a private address. If it returns a public one, DNS is the problem.
- [ ] **No private DNS zone.** Each service has its own zone name, for example `privatelink.blob.core.windows.net` or `privatelink.vaultcore.azure.net`. Create it and add a DNS zone group to the endpoint so the record is created for you.
- [ ] **Zone not linked to the network.** The private DNS zone must have a virtual network link to the network that does the lookup. Spoke networks need their own link, or a shared resolver.
- [ ] **Custom DNS server in the way.** If the network uses its own DNS servers, they must forward `privatelink` queries to Azure DNS at 168.63.129.16, or to a Private DNS Resolver.
- [ ] **On-premises clients.** They need a conditional forwarder to Azure for the public zone name, for example `blob.core.windows.net`, pointing at a resolver in Azure.
- [ ] **Public access still on.** If the service allows public network access, clients that skip the private path still reach it. If you turned it off, anything not on the private path is now blocked. Decide which you want.
- [ ] **Firewall or NSG.** NSG rules don't apply to private endpoints unless network policies are enabled for the subnet. Check route tables and any firewall in the path too.
- [ ] **Wrong sub-resource.** One storage account needs a separate endpoint for blob, file, queue and table. Make sure you created the one the app uses.
- [ ] **Old DNS cache.** After changes, flush the client cache with `ipconfig /flushdns` on Windows, or restart the app.
