# Start as a Docker Container

## Published image

The Web project is published as `thomasley/onkelmatoblogengineweb`. The container listens on port `8080`. Persist `/data`, which holds the default SQLite database and Data Protection keys.

```sh
docker volume create blogengine-data

docker run -d \
  --name onkelmato-blog \
  --restart unless-stopped \
  -p 8080:8080 \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e ConnectionStrings__DefaultProvider=sqlite \
  -e 'ConnectionStrings__DefaultConnection=Data Source=/data/blog.db' \
  -e Blog__AllowAdministration=false \
  -e ImportExport__ValidateCertificates=true \
  -v blogengine-data:/data \
  thomasley/onkelmatoblogengineweb:latest
```

Visit `http://localhost:8080`. Migrations run at startup. When the database is empty and `BlogUniqueId` is not configured, startup creates the initial blog. To use a known blog ID, set `Blog__BlogUniqueId` to its GUID.

## Compose file in this repository

From the BlogEngine repository root:

```sh
docker compose -f docker/docker-compose.yaml up -d
```

The checked-in Compose file maps port `8080` and stores data in `docker/.data`. It explicitly enables unauthenticated administration and disables certificate validation for signed JSON imports. Use it only on a trusted development network, or change those values before deployment. `Blog__CreateBlogIfNotExist` in that file is not a supported option and has no effect; blog initialization is handled by application startup.

## Optional API endpoints

REST and MCP are disabled by default:

```sh
-e Blog__EnableRestEndpoints=true
-e Blog__EnableMcpServer=true
```

REST is rooted at `/api/blogs`, and MCP uses `/mcp`. Editing operations require `Blog__AllowAdministration=true`. The application has no built-in user login, so put administrative instances behind an access-controlled network or proxy. Import/export pages have separate feature flags and are not disabled by `AllowAdministration`; review [Configuration Settings](Configuration-Settings.md).

## Database providers

SQLite example:

```sh
-e ConnectionStrings__DefaultProvider=sqlite \
-e 'ConnectionStrings__DefaultConnection=Data Source=/data/blog.db'
```

For SQL Server, set the provider to `mssql` and supply a SQL Server connection string as `ConnectionStrings__DefaultConnection`. Both providers have migrations in the Core project.

## Build the image locally

The Dockerfile expects `src` as its build context:

```sh
docker build \
  -f src/OnkelMato.BlogEngine.Web/Dockerfile \
  -t onkelmatoblogengineweb:local \
  src
```

## Host and proxy

The sample configuration sets `AllowedHosts` to `*`. For a public service, configure the expected host names and a trusted reverse proxy. Terminate TLS at the proxy or configure HTTPS for the container. REST and MCP do not add authentication. See [REST API and MCP](REST-API-and-MCP.md) and the project [Docker documentation](https://github.com/OnkelMato/BlogEngine/blob/main/docs/docker.md).
