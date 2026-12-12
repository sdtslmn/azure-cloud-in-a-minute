# A web app that survives a zone failure on Azure, and what it costs

From the How to Design series. The goal: one Azure availability zone goes down and the app keeps serving users.

## The design

- Three availability zones.
- **Application Gateway v2 with WAF**, zone-redundant, three or more instances.
- **App Service Premium v3 with zone redundancy**, sized so two zones can carry the peak on their own.
- **Azure SQL Database with zone redundancy**, and retries in the app for the short failover.
- **NAT gateway StandardV2** (zone-redundant) for outbound traffic.
- **Zone-redundant storage (ZRS)** for files.
- **Key Vault**, read with a managed identity.

## The hidden single points

- A Standard NAT gateway is zonal. If its zone fails, everything behind it loses outbound access, even in the healthy zones. StandardV2 is zone-redundant.
- LRS storage keeps data in one datacenter. ZRS writes it to three zones before confirming.
- Look for anything zonal, or anything that lives in a single datacenter.

## The monthly bill

East US, pay-as-you-go list prices checked in November 2026, 730 hours:

- **About $1,671 a month** for the zone-redundant design: Application Gateway WAF v2 with 3 instances, 6 × P1v3 Linux, SQL Database General Purpose 2 vCores zone-redundant with 100 GB, NAT gateway StandardV2, 100 GB Hot ZRS.
- **About $1,194 a month** for the same app in one zone.
- **The zones add about $477 a month.**

Prices change. Check them in the Azure pricing calculator before you rely on these numbers.

Full write-up: https://azurecloudinaminute.substack.com/p/survive-zone-failure-azure-whole-design
