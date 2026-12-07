# CQRSDemoApp

A sample ASP.NET Core MVC application for managing football players. It demonstrates a CQRS-style organization of player operations using MediatR, with Entity Framework Core and SQLite for persistence.

## Technology

- ASP.NET Core MVC targeting .NET 6
- MediatR for dispatching player commands and queries
- Entity Framework Core 6 with SQLite

## Prerequisites

- .NET 6 SDK

## Run locally

From the repository root, restore dependencies and start the application:

```bash
dotnet restore
dotnet run --project CQRSDemoApp.csproj
```

Open the local URL printed by `dotnet run` in a browser. The default MVC route opens the Home page; player management is available at `/Player`.

## Database

The default connection string is configured in `appsettings.json`:

```text
DataSource=./Data/FootBall.db
```

The project includes an initial Entity Framework Core migration in `Migrations/`. Apply the migrations to the configured SQLite database before using it if the database has not yet been initialized. The application does not automatically apply migrations on startup.

If the EF Core command-line tool is not installed, install it with:

```bash
dotnet tool install --global dotnet-ef --version 6.0.16
```

Then apply the migrations from the repository root:

```bash
dotnet ef database update --project CQRSDemoApp.csproj
```

## Project layout

- `Controllers/` — MVC controllers, including the player UI controller
- `Features/Players/Commands/` — create, update, and delete player operations
- `Features/Players/Queries/` — player lookup operations
- `Services/` — player persistence service
- `Data/` — Entity Framework Core database context
- `Models/` — player, team, match, and position entities
- `Migrations/` — database schema migrations
- `Views/` — Razor views

## License

No license is currently specified in this repository.
