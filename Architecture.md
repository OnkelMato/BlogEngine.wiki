# Architecture

## Projects

| Project | Responsibility |
| --- | --- |
| `OnkelMato.BlogEngine.Core` | Domain models, configuration, Entity Framework contexts and migrations, repositories, blog selection services, RSS provider. |
| `OnkelMato.BlogEngine` | Razor Pages for administration, import/export, and shared engine registration. |
| `OnkelMato.BlogEngine.REST` | Optional REST controllers and route registration. |
| `OnkelMato.BlogEngine.MCP` | MCP tools, resources, resource templates, and server registration. |
| `OnkelMato.BlogEngine.Web` | Runnable website; composes Razor Pages, REST/MCP, RSS, SEO routes, and database startup. |
| `OnkelMato.BlogEngine.Signing` | Command-line utility for signing export documents. |

## Startup and request path

The Web project reads configuration, configures persistent Data Protection keys, registers the database provider and repositories, then maps the Razor Pages and enabled integrations. Startup applies pending EF Core migrations and ensures that a selected blog exists. An empty database without a configured ID gets a new blog.

The web UI resolves the current blog through `IBlogIdProvider`. The default provider reads `Blog:BlogUniqueId`; optional selection uses session state and a `blogid` query value. Repositories scope post and image queries to that resolved blog. REST/MCP routes take a blog ID explicitly and operate on it directly.

```mermaid
flowchart LR
  Web[Web host] --> Pages[Razor Pages]
  Web --> Rest[Optional REST]
  Web --> Mcp[Optional MCP]
  Pages --> Services[Blog ID provider and services]
  Rest --> Repos[Repositories]
  Mcp --> Repos
  Services --> Repos
  Repos --> Db[EF Core context]
  Db --> Sqlite[(SQLite)]
  Db --> SqlServer[(SQL Server)]
```

## Data model

- **Blog**: unique public GUID, title, description, custom CSS, creation/update timestamps.
- **Post**: unique GUID scoped to a blog, title, Markdown preview and body, display state, publication and update timestamps, order, tags, optional header image.
- **Post image**: unique GUID scoped to a blog, binary image data, name, content type, alt text, publication state, timestamps.
- **Post tags**: text labels attached to posts.

Database entities use integer primary keys internally and GUIDs for API/import identity. Blog titles are unique in the current schema; post titles and image names are unique within a blog. SQLite and SQL Server have separate migration sets.

## Repository responsibilities

`BlogEngineReadRepository` provides read operations scoped to the current blog. Public post queries include only Blog, BlogAndMenu, and BlogAndFooter states. Menu and footer queries use their corresponding state combinations. `BlogEngineEditRepository` handles post and image edits; `BlogEngineMgmtRepository` handles blog management; `BlogEngineImportExportRepository` applies transfers.

Repositories share the same scoped EF Core context and are registered through `IBlogEngineRepositoryFactory`. Core is intended to be embedded in the Web composition or consumed by the integration projects.

## Rendering and routes

Post preview and body fields are Markdown rendered to HTML with Markdig. The Web host adds the SEO-friendly post route `/Post/{titleStub}/{id}`. The RSS provider emits published posts as SyndicationFeed items and converts Markdown content and summaries to HTML.

## Schema changes

Add migrations separately for each database context and output directory, then commit both migration sets:

```sh
dotnet ef migrations add MigrationName \
  --context SqlServerBlogEngineContext \
  --output-dir Migrations/SqlServerMigrations

dotnet ef migrations add MigrationName \
  --context SqliteBlogEngineContext \
  --output-dir Migrations/SqliteMigrations
```

Use the source [README](https://github.com/OnkelMato/BlogEngine/blob/main/README.md) and [REST/MCP docs](https://github.com/OnkelMato/BlogEngine/blob/main/docs/rest-and-mcp.md) for implementation details.
