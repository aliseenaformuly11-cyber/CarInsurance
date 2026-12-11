# Car Insurance — Entity Framework Assignment Part 3

Submission project for Ali Seena Formuly. ASP.NET Core MVC with Entity Framework Core and SQLite.

## Run

Install the .NET 8 SDK, then run:

```sh
dotnet restore
dotnet run --project CarInsurance.csproj --urls http://localhost:5080
```

Open http://localhost:5080. The SQLite database is created automatically in App_Data and persists between runs.

## Requirements implemented

- InsureeController calculates and saves quotes on the server.
- Base premium: $50/month. Age 18 or younger adds $100; ages 19–25 add $50; ages 26 and older add $25.
- Cars before 2000 or after 2015 add $25.
- Porsche adds $25; a Porsche 911 Carrera adds another $25.
- Each speeding ticket adds $10. DUI increases the subtotal by 25%, followed by a 50% increase for full coverage.
- The Create form contains no Quote input, and client-supplied quotes are not trusted.
- /Insuree/Admin displays stored quotes, first names, last names, and email addresses.
- Create, Details, Edit, Delete and Index views are included.

## Verification

```sh
dotnet build CarInsurance.csproj
dotnet run --project Tests/CarInsurance.Tests.csproj
```

Tests cover age and car-year boundaries, birthdays, Porsche matching, tickets, percentage surcharges, rounding, database persistence and controller operations.

## Scope

Local coursework demonstration; administrative routes have no authentication. Use fictional data. Database files and build output are excluded from Git.

## Project origin

Reused from [Mohammadomerformuly/CarInsurance](https://github.com/Mohammadomerformuly/CarInsurance), originally [Fariha729/CarInsurance](https://github.com/Fariha729/CarInsurance). This fork preserves the original source history.
