# Configuration Settings

Settings bind from `appsettings.json`, environment-specific JSON files, environment variables, and command-line arguments. ASP.NET Core environment variables replace `:` with `__`, for example `Blog:AllowAdministration` becomes `Blog__AllowAdministration`. Environment variables normally override JSON settings.

The values below are the shipped values in `src/OnkelMato.BlogEngine.Web/appsettings.json`. C# option classes contain different fallback defaults for a few settings, so configure behavior explicitly and use the shipped appsettings as the baseline for this runnable application.

## ConnectionStrings

| Key | Shipped value | Meaning |
| --- | --- | --- |
| `DefaultProvider` | `sqlite` | Provider name: `sqlite` or `mssql`. |
| `DefaultConnection` | `Data Source=/data/blogs.db;` | Provider-specific connection string. |

Example SQL Server configuration:

```json
{
  "ConnectionStrings": {
    "DefaultProvider": "mssql",
    "DefaultConnection": "Server=sql;Database=BlogEngine;User Id=...;Password=...;Encrypt=True;"
  }
}
```

Keep database credentials in deployment secrets. The app applies pending Entity Framework migrations at startup. SQLite database files and Data Protection keys should be persisted across container replacement.

## Blog

| Key | Shipped value | Meaning |
| --- | --- | --- |
| `BlogUniqueId` | `null` | Selects the blog by GUID. Set it when a database contains multiple blogs or when pinning a specific blog. |
| `EnableBlogSelection` | `false` | Enables session/query-based blog selection for the website. |
| `Language` | `de-DE` | Primary language setting. |
| `AllowAdministration` | `false` | Enables post/image/blog administration and REST/MCP write operations. There is no built-in authentication. |
| `AllowBlogCreation` | `false` | Allows a selected blog ID to be created by the selector flow. |
| `AllowBlogDeletion` | `false` | Enables blog deletion in blog administration. |
| `PostsPerPage` | `15` | Website page size. Must be positive. |
| `EnableRssFeed` | `true` | Registers the RSS feed endpoint. |
| `EnableRestEndpoints` | `false` | Maps REST endpoints under `/api/blogs`. |
| `EnableMcpServer` | `false` | Registers and maps the MCP endpoint at `/mcp`. |

On an empty database with no configured blog ID, startup creates one blog and stores its generated ID in runtime options. For a database with multiple blogs, configure `BlogUniqueId` or enable blog selection. REST and MCP requests include a blog ID explicitly.

## SystemConfig

| Key | Shipped value | Meaning |
| --- | --- | --- |
| `DataProtectionKeysPath` | `/data/keys/` | Filesystem path used to persist ASP.NET Core Data Protection keys. Persist this directory if encrypted cookies or protected data must survive restarts. |
| `SearchServerUrl` | empty | Reserved setting; search indexing is not implemented. |

## ImportExport

| Key | Shipped value | Meaning |
| --- | --- | --- |
| `ValidateCertificates` | `true` | Requires a valid signature for signed JSON import. It also controls TLS verification in the remote push client; remote pull currently accepts any TLS certificate. |
| `JwtPublicCertificates` | `[]` | Public certificates trusted to verify JWT and signed JSON imports. |
| `JwtPrivateCertificates` | `[]` | Private PEM key files used to sign JWT exports. Keep these secret. Public and private entries for a signer must use the same array index. |
| `EnableJwtImport` | `true` | Displays JWT import. A matching trusted public certificate is still required. |
| `EnableJwtExport` | `false` | Enables signed JWT export. |
| `EnableJsonFileImport` | `false` | Enables JSON file import in the UI. |
| `EnableJsonStringImport` | `false` | Enables JSON text import in the UI and JSON import through REST/MCP. |
| `EnableJsonExport` | `false` | Enables JSON export in the UI and REST/MCP. |
| `EnableSyncToRemote` | `false` | Enables push of a signed JWT to a remote instance. |
| `RemoteSyncUrl` | empty | Present in appsettings as the intended push target, but the current options class and export page use `RemoteBlogUrl`. Set `ImportExport__RemoteBlogUrl` for the current implementation. |
| `EnableBlogExportSync` | `false` | Enables responding to remote pull requests at `/Export?formType=jsonSync`. |
| `EnableBlogImportSync` | `false` | Enables the UI to pull from a remote instance. |
| `BlogSyncSecret` | empty | Shared secret checked by the source during pull export. |

Import/export pages are controlled by their own settings and are not protected by `Blog:AllowAdministration`. REST/MCP import and export operations additionally require administration enabled. Treat any enabled import/export path as reachable to clients that can access the app.

## Configuration examples

Enable administrative editing on an isolated development instance:

```sh
Blog__AllowAdministration=true
```

Enable read-only REST and MCP integrations:

```sh
Blog__EnableRestEndpoints=true
Blog__EnableMcpServer=true
```

Configure a persistent SQLite database and a trusted import certificate in a container:

```sh
-e ConnectionStrings__DefaultProvider=sqlite \
-e 'ConnectionStrings__DefaultConnection=Data Source=/data/blog.db' \
-e ImportExport__JwtPublicCertificates__0=/run/secrets/blog-export.crt
```

For complete certificate and transfer behavior, see [Import, Export, and Sync](Import-Export-Concept.md). For deployment examples, see [Start as Docker Container](Start-as-Docker-Container.md).
