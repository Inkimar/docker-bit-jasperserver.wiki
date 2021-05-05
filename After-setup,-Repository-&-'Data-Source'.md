# Repository

## Create a new directory

1. Right-click on 'root'-folder -> 'Add Folder'
2. NAME = 'RCReports'
3. Right-click on 'root'-folder -> 'Add Resource' -> 'Data Source'

### New form -> 'Data Source'

1. JDBC
2. JDBC DRIVER -> 'NOT INSTALLED MS SQL SERVER 2005 ' [Add Driver ...)
3. -> Choose from -> https://docs.microsoft.com/en-us/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server?view=sql-server-ver15 
4. -> unpack zip and choose -> mssql-jdbc-9.2.1.jre8 
5. JDBC DRIVER -> press [UPLOAD]-button
6. URL (required) -> jdbc:sqlserver://localhost:1433;databaseName=dbname 
7. -> replace 'localhost' and 'dbname'
8. use user ****** with psw *****
9. Press press [TEST CONNECTION]-button -> IF OK -> 'connection passed' (in green-colour)
10. save the db-connection with a name (i.e **'RINGdb05**').
