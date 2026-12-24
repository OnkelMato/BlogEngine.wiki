# Getting Started

## Requirements

- .NET 10 SDK for local development.
- SQLite (included through the application provider) or a reachable SQL Server database.
- Docker for container deployment.

## Run from source

From the `BlogEngine` repository root:

```sh
dotnet run --project src/OnkelMato.BlogEngine.Web
```

The Web project defaults to SQLite. Its shipped connection string points to `/data/blogs.db`; for a local development run, provide a writable path, for example:

```sh
ConnectionStrings__DefaultConnection='Data Source=./blogengine.db' \
  dotnet run --project src/OnkelMato.BlogEngine.Web
```

The app applies pending migrations at startup. If the database is empty and no blog ID is configured, it creates one blog with a generated GUID. Development settings may enable administration and import/export, so run those settings only in a trusted local environment.

## First use

Open the app's local URL. With the default production-like configuration, public pages are read-only. To edit content, set `Blog:AllowAdministration=true` in a trusted environment. There is no built-in user authentication. Create and manage posts through the Admin pages once administration is enabled.

To keep using the same blog across instances, set `Blog:BlogUniqueId` to its GUID. The GUID is also the identifier used by REST and MCP routes. If there are multiple blogs, select one explicitly or enable `Blog:EnableBlogSelection` for the website's selector flow.

## Run with Docker

See [Start as Docker Container](Start-as-Docker-Container.md) for a persistent-volume run command, database configuration, API setup, and proxy guidance.

## Feature guides

- [Administration and Content](Administration-and-Content.md)
- [Configuration Settings](Configuration-Settings.md)
- [REST API and MCP](REST-API-and-MCP.md)
- [Import, Export, and Sync](Import-Export-Concept.md)
