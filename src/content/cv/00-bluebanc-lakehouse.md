---
title: A lakehouse, from proof of value to production
org: BlueBanc
period: Nov 2026 to present
order: 0
summary: >-
  Leading the data function at a business-banking platform: maturing a proof-of-value lakehouse on AWS, choosing between Snowflake and Athena over the same Iceberg tables, and carrying data governance, data integrity, ledgering, and reconciliation through upcoming bank and processor migrations. In progress.
---

BlueBanc is a platform for modern business banking: banking, card issuing, and payment infrastructure for agencies, marketplaces, and fintechs, with accounts and cards through a partner bank, API access to more than 30 BINs, and 50-plus agencies and platforms on it by the company's own count. I joined in November 2026 to lead the data function. What I inherited: a proof-of-value lakehouse on AWS, S3 and Glue with Athena, MWAA, and QuickSight over Iceberg v2 tables, delivered by a consulting partner and lightly used, beside the reporting layer the company actually runs on, Metabase over RDS Postgres for operational, risk, and billing needs, which has hit its limits. The backend is MongoDB Atlas. In progress: trialing Snowflake against Athena over the same Iceberg tables and deciding where the lakehouse lands, data governance, data integrity, ledgering, and reconciliation work ahead of bank and processor migrations, and the enablement that lets the rest of the company use the result, accelerated by AI. A write-up follows when there is something finished to show.
