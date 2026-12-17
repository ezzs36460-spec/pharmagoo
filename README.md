# PharmaGo

Desktop pharmacy management app built with C# and Windows Forms, with a SQL Server database behind it.

## What it does
- Sign up and sign in
- Reset a password
- Dashboard for managing the pharmacy's data
- Products grouped by category, plus customers and suppliers in the database

## Built with
- C# and .NET 9 (Windows Forms)
- SQL Server, with Entity Framework Core (database first)
- Visual Studio

## Running it
1. Open `pharmago.sql` in SQL Server Management Studio and run it. It creates the `pharmago` database with the Users, Categories, Products, Customers and Suppliers tables and some sample rows.
2. Open `PharmaGo.slnx` in Visual Studio and build it.
3. The app connects to a local SQL Server instance with `Server=.;Database=pharmago;Trusted_Connection=True;TrustServerCertificate=True;`. If your instance is different, change it in `Models/PharmagoContext.cs`.

## Notes
This is a second-year university project, built to practise database design and desktop UI work. It stores passwords as plain text and includes sample logins, so it is not meant to be used with real data.

![PharmaGo](logo%28PharmaGo%29.jpg)
