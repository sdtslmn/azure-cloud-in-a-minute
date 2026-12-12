# Which Azure database should you use?

![Which Azure database](../images/which-azure-database.jpg)

| Your need | Pick |
|---|---|
| A normal app with tables and joins | Azure SQL Database |
| You prefer open source | Azure Database for PostgreSQL or MySQL |
| A global app, any scale, JSON data | Cosmos DB |
| A cache for very fast reads | Azure Managed Redis |
| Analytics on huge amounts of data | Microsoft Fabric |
| Logs and telemetry | Azure Data Explorer |
| Cheap key-value storage | Table Storage |
| Moving an existing SQL Server with all its features | Azure SQL Managed Instance |

Two questions decide most cases:

1. Do you need joins and transactions across many tables? Start with Azure SQL or PostgreSQL.
2. Will you always look data up by a key, at a scale or spread one server can't handle? Look at Cosmos DB.

Video version: https://www.youtube.com/shorts/vkOGvl_KUa8
