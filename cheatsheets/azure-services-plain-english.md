# Every Azure service you need, in plain English

Azure has hundreds of services. Most projects use these twenty.

![Twenty Azure services in plain English](../images/azure-services-plain-english.jpg)

| Service | In plain English | Reach for it when |
|---|---|---|
| Virtual Machines | A computer you rent | You need full control of the OS (and you'll patch it) |
| App Service | Hosts a web app or API | You want to deploy code, not manage servers |
| Functions | Runs code when something happens | An HTTP call, queue message or timer should trigger a small job |
| AKS | Managed Kubernetes | You already run Kubernetes, or need its ecosystem |
| Container Apps | Containers without a cluster | You want containers that scale, even to zero, without running Kubernetes |
| Blob Storage | Stores any file | Images, backups, logs, exports |
| Azure SQL | Managed SQL Server database | A normal app with tables and joins |
| Cosmos DB | Global NoSQL database | JSON data, any scale, users in many regions |
| Virtual Network | Your private network | Anything that shouldn't be on the public internet |
| Entra ID | Knows who you are | Users, groups and app identities |
| RBAC | Decides what you can do | Giving a person or app a role on a scope |
| Key Vault | The safe for secrets | Keys, secrets and certificates |
| Front Door | Global entry point with CDN and firewall | Users around the world hit one name |
| Load Balancer | Spreads traffic inside a region | TCP and UDP traffic (use Application Gateway for HTTP routing) |
| Service Bus | Queues between apps | One app hands work to another reliably |
| Event Grid | Reacts to events | "A blob was uploaded" should start something |
| API Management | Gateway for your APIs | Keys, rate limits and versions in one place |
| Azure Monitor | Logs, metrics and alerts | Seeing what broke |
| Foundry | AI models and agents | Building AI features on Azure |
| Bicep | Infrastructure as code | Building all of the above from files, not clicks |

Video version: https://www.youtube.com/shorts/r-Jjgq2zIyI
