# wpf

WPF desktop application for "Invo", an inventory and invoicing client. The solution `wpf.sln` contains a single project, `wpf/wpf.csproj`, targeting .NET Framework 4.5.1.

## What it does

The application opens a login window and, after authentication, presents product and report windows:

- **Login** (`MainWindow.xaml`): reads an email and password, checks that the email exists in `dbo.site_login`, retrieves the stored password hash, and verifies it with `BCrypt.Net.BCrypt.Verify`. The verified email is stored in the user setting `user_login`. A "Test" button opens a navigation window.
- **Products** (`Products.xaml`): shows a product grid with name, amount, and price columns, plus buttons for adding a product, removing a product, and opening reports.
- **Add Product** (`addProducts.xaml`): accepts a product name, amount, and wholesale price and calls the `dbo.insertProduct` stored procedure, passing the stored `user_login` value.
- **Reports** (`Reports.xaml`): displays a MetroChart pie chart bound to `FakeChart`, a view model that supplies fixed sample categories.
- **Test window** (`testWindow.xaml`): buttons that navigate between the login, products, add-product, and report windows.

Database access is direct ADO.NET (`System.Data.SqlClient`) in the `SQL/` directory. Classes there wrap queries and stored procedures:

- `AbstractedSQL.cs` - base class holding the connection string.
- `checkEmail.cs` - verifies that a login exists in `site_login`.
- `getHash.cs` - selects `user_password` for a login.
- `insertUser.cs` - calls the `dbo.insertUser` stored procedure.
- `insertProduct.cs` - calls the `dbo.insertProduct` stored procedure.
- `showProducts.cs` - selects products from `dbo.Product`.
- `disable_product.cs` - calls the `dbo.update_enable` stored procedure.
- `productModel.cs`, `productType.cs` - data holder classes.
- `SqlExtensions.cs` - `IsAvaliable()` connection check.

## Layout

- `wpf.sln` - Visual Studio solution, format version 12.00 (Visual Studio 2015).
- `wpf/App.xaml`, `wpf/App.xaml.cs` - application definition; startup window is `MainWindow.xaml`.
- `wpf/MainWindow.xaml(.cs)` - login window.
- `wpf/Products.xaml(.cs)` - product list window.
- `wpf/addProducts.xaml(.cs)` - new product form.
- `wpf/Reports.xaml(.cs)` - chart report window.
- `wpf/testWindow.xaml(.cs)` - window navigation helper.
- `wpf/Displays/FakeChart.cs` - sample chart data.
- `wpf/SQL/` - SQL Server access and query wrappers. Contains `AbstractedSQL queries.zip`.
- `wpf/Properties/` - assembly info, resources, and application/user settings.
- `wpf/packages.config` - NuGet package list.
- `wpf/App.config` - application configuration and connection string.

## Requirements

- Windows with .NET Framework 4.5.1.
- Visual Studio 2015 or an MSBuild installation capable of building the old-style WPF project format.
- NuGet packages listed in `wpf/packages.config`:
  - `BCrypt.Net` 0.1.0
  - `ModernUICharts.WPF.Beta` 0.9.1
- A SQL Server database containing `dbo.site_login`, `dbo.Product`, and the stored procedures `dbo.insertUser`, `dbo.insertProduct`, and `dbo.update_enable`.

## Build / Run

The repository has no build script, Makefile, or build instructions. Building requires restoring the NuGet packages and compiling `wpf.sln` with Visual Studio or MSBuild on Windows. The project references package assemblies from a sibling `..\packages\` directory, the standard NuGet `packages.config` layout.

Running the application requires the configured SQL Server databases to be reachable; the startup window is the login form.

## Tests

No test project or test files are present.

## Status / Notes

- The product list in `Products.xaml.cs` is populated with one hard-coded sample row. The database-backed `showProducts` and `disable_product` calls are commented out, so listing and removing products are not wired to the database. The "Search" button in `Products.xaml` has no click handler.
- `Reports.xaml` is bound to `FakeChart`, so the chart shows fixed sample data rather than database values.
- `showProducts.cs` assigns `temp.ID`, but `productModel.cs` does not declare an `ID` property. Several files (`AbstractedSQL.cs`, `getHash.cs`, `insertUser.cs`) use `System.Web`, which the project file does not reference. The project as committed is therefore not expected to compile without changes.
- Database credentials are hard-coded in `wpf/App.config`, `wpf/Properties/Settings.settings`, `wpf/Properties/Settings.Designer.cs`, and `wpf/SQL/AbstractedSQL.cs`. The two locations point to different Azure SQL databases. These credentials should be rotated and removed before any use.
- No LICENSE or COPYING file is present in the repository.
