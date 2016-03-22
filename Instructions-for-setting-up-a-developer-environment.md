To use BankManager you need to do set up a developer environment.<br>
Here is instructions how to do that:<br>
1. Download and install Microsoft Visual Studio 2015 - https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx;<br>
2. Download and install Microsoft SQL Server and SQL Server Management Studio - https://www.microsoft.com/en-gb/download/details.aspx?id=42299. Choose Express and MgmtStudio from list of downloads;<br>
3. Run SQL Server Management Studio;<br>
4. Go to folder Database and open files Create.sql, Drop.sql, Insert.sql, procs.sql;<br>
5. Run (button Execute) files in next order: Create -> procs -> Insert;<br>
6. Go to folder BankManager and open file App.config using Visual Studio 2015;<br>
7. In block connectionStrings change the value of connectionString(set name of your Server);<br>
8. Run BankManager.sln. Press button Start(Passwords and logins you can read in insert.sql file);
