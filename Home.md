# Blog Engine Wiki

Onkel Mato Blog Engine is an ASP.NET Core blogging application built with Razor Pages. It supports multiple blogs, Markdown posts, SQLite or SQL Server storage, optional REST and MCP interfaces, RSS, and signed or unsigned import/export.

## Start here

- [Getting Started](Getting-Started.md) — run locally or with Docker and create the first blog.
- [Configuration Settings](Configuration-Settings.md) — configuration reference and deployment notes.
- [Administration and Content](Administration-and-Content.md) — posts, images, publication, menus, and blogs.
- [Architecture](Architecture.md) — projects, request flow, repositories, and database model.

## Deployment and integrations

- [Start as Docker Container](Start-as-Docker-Container.md) — container setup, persistence, databases, and proxy guidance.
- [REST API and MCP](REST-API-and-MCP.md) — endpoint reference and access requirements.
- [Import, Export, and Sync](Import-Export-Concept.md) — JSON/JWT formats, signatures, and transfers.
- [Architecture Decisions](Architecture-Decisions.md) — current design choices and implementation constraints.

## Project documentation

The source repository's [README](https://github.com/OnkelMato/BlogEngine/blob/main/README.md) and detailed docs for [Docker](https://github.com/OnkelMato/BlogEngine/blob/main/docs/docker.md), [REST and MCP](https://github.com/OnkelMato/BlogEngine/blob/main/docs/rest-and-mcp.md), and [import/export](https://github.com/OnkelMato/BlogEngine/blob/main/docs/import-export.md) are the implementation reference. This wiki summarizes those docs alongside the current code. Where older wiki examples disagree with the shipped configuration, use the current appsettings and source documentation.
