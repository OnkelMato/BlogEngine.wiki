# Architecture Decisions and Constraints

This page records behavior visible in the current implementation. It is intended to help operators and contributors understand why configuration, persistence, and integration behavior is structured as it is.

## Explicit blog identity

Content is scoped to a blog. The website selects a current blog through `IBlogIdProvider`; integrations include the blog ID in each route or tool call. This keeps REST/MCP calls deterministic even when the browser's session selects another blog.

When a database contains multiple blogs, configure `Blog:BlogUniqueId` or enable web blog selection. Relying on automatic initialization is appropriate only for a single-blog empty database.

## Two database migration tracks

SQLite and SQL Server are both supported, so each has its own EF Core context and migration directory. Schema changes must produce migrations for both contexts. The app applies pending migrations at startup; coordinate migrations carefully when multiple app instances start against one database at the same time.

## Database-backed image bytes

Image bytes are stored in the database with image metadata rather than in a separate object store. This keeps exports self-contained and lets image records move with posts, at the cost of database growth as media accumulates.

## GUID identity and upsert imports

GUIDs provide stable IDs for posts and images across instances. Imports use those IDs to update or create records. A normal import does not delete records absent from the source; a clear-before-sync operation is an explicit replacement-style step.

## Markdown storage

Post preview and body are stored as Markdown, then rendered by the website and RSS provider. REST/MCP expose the Markdown data, allowing clients to render it according to their own needs.

## Optional integration surfaces

REST and MCP can be enabled independently, allowing a minimal website deployment to avoid mapping APIs it does not use. Neither integration adds authentication, so network access is the access boundary when administration is enabled.

## Configuration caveats to keep in mind

- Shipped values in Web `appsettings.json` are the runtime baseline. Some option class defaults differ; set important behavior explicitly.
- `SystemConfig:SearchServerUrl` is reserved and search indexing is not implemented.
- `ImportExport:RemoteSyncUrl` appears in shipped configuration, while the options class and current page use `RemoteBlogUrl`. The current push URL should be set as `ImportExport:RemoteBlogUrl`.
- The sample Compose file enables administration and disables certificate validation. It is a development setup.
- The import/export format omits custom CSS.

## Contributing schema changes

Add a migration for each provider:

```sh
dotnet ef migrations add MigrationName \
  --context SqlServerBlogEngineContext \
  --output-dir Migrations/SqlServerMigrations

dotnet ef migrations add MigrationName \
  --context SqliteBlogEngineContext \
  --output-dir Migrations/SqliteMigrations
```

See [Architecture](Architecture.md) for the project layout and [Configuration Settings](Configuration-Settings.md) for the deployed option values.
