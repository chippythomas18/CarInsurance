# Car Insurance

A small ASP.NET Core MVC app for creating insurance quotes and viewing them in the Admin page.

## What you need

- .NET 8 SDK
- SQL Server LocalDB (included with many Visual Studio installations)

The app is currently configured to use a local database named `CarInsuranceDb`.

## Run it

1. Clone the repository and open a terminal in the project folder:

   ```powershell
   git clone https://github.com/chippythomas18/CarInsurance.git
   cd CarInsurance
   ```

2. Restore the project packages:

   ```powershell
   dotnet restore
   ```

3. Create or update the local database:

   ```powershell
   dotnet ef database update
   ```

4. Start the website:

   ```powershell
   dotnet run
   ```

5. Open the local address printed in the terminal. Visit `/Insuree` to manage insurees or `/Insuree/Admin` to view quotes.

If `dotnet ef` is not available, install the EF Core command-line tool:

```powershell
dotnet tool install --global dotnet-ef
```

If you do not have SQL Server LocalDB, install it or update the `CarInsurance` connection string in `appsettings.json` to point to a SQL Server instance you have access to.
