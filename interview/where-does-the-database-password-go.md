# Your app connects to Azure SQL. Where does the password go?

**Question.** Your app connects to Azure SQL. Where do you put the database password: in the app settings, in Key Vault, or nowhere?

![Managed identity to Azure SQL](../images/database-password.jpg)

**Best answer: nowhere.** Give the app a managed identity. Azure issues it a token from Entra ID, Azure SQL trusts Entra ID, and the app signs in with that token. There's no password to leak and nothing to rotate.

**Key Vault is the second-best answer.** If some service really needs a secret, store it in Key Vault and read it with the same managed identity. The app settings never hold the value.

**In practice**

1. Turn on a managed identity for the App Service, Function or Container App.
2. Set a Microsoft Entra admin on the Azure SQL server.
3. Create a database user for the identity and grant it only the roles it needs.
4. Use a connection string with Entra authentication instead of a user name and password.

Source: Microsoft Learn, "Connect to Azure SQL with a managed identity".

Video version: https://www.youtube.com/shorts/5Gr40NlHPeM
