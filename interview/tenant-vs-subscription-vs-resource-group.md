# Tenant vs management group vs subscription vs resource group

**Question.** What's the difference between a tenant, a management group, a subscription and a resource group?

![Tenant, management group, subscription, resource group](../images/tenant-subscription-resource-group.jpg)

| Box | What it's for | One line |
|---|---|---|
| Tenant | Identity | Your Entra ID directory: who your users and apps are |
| Management group | Governance | Holds subscriptions, so one policy or role covers them all |
| Subscription | Billing and limits | Separate subscriptions often mean separate bills or environments |
| Resource group | Lifecycle | Resources that live and die together. Delete the group, and everything inside goes |

**A good follow-up answer.** Roles and policies assigned at a higher level are inherited below it. An Owner role on a management group reaches every subscription and resource group under it, which is why access at that level should be rare.

Video version: https://www.youtube.com/shorts/OUYopzDeFWQ
