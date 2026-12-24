# REST API and MCP

Both interfaces are hosted by the Web project and are disabled by default. Enable them independently with `Blog:EnableRestEndpoints` and `Blog:EnableMcpServer`. Restart the app after changing settings. There is no built-in authentication.

Public reads require only the interface to be enabled. REST writes, admin reads, and MCP editing/import/export tools also require `Blog:AllowAdministration=true`. Keep that setting off on a public instance unless access is restricted at a trusted proxy or network boundary.

## REST API

Base path: `/api/blogs`. Unknown blog IDs return `404`; admin operations return `403` when REST is enabled but administration is off.

### Public reads

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/api/blogs` | List blog IDs and public metadata. |
| `GET` | `/api/blogs/{blogId}` | Blog metadata, including CSS. |
| `GET` | `/api/blogs/{blogId}/posts?page=1&pageSize=12&tag=...` | Paged published posts. Page numbering starts at 1; page size is 1–100. |
| `GET` | `/api/blogs/{blogId}/posts/{postId}` | One published post. Drafts return `404`. |
| `GET` | `/api/blogs/{blogId}/posts/menu` | Posts assigned to the menu. |
| `GET` | `/api/blogs/{blogId}/posts/footer` | Posts assigned to the footer. |
| `GET` | `/api/blogs/{blogId}/tags` | Tags used by published posts. |
| `GET` | `/api/blogs/{blogId}/images/{imageId}` | Published image bytes with the stored content type. |

Post bodies contain Markdown; the API does not render them to HTML. Public listing/detail include Blog, BlogAndMenu, and BlogAndFooter states.

### Administration

Every route below requires administration enabled:

| Method | Route | Description |
| --- | --- | --- |
| `PUT` | `/api/blogs/{blogId}` | Update blog title, description, CSS. |
| `GET` | `/api/blogs/{blogId}/admin/posts` | List all posts, including drafts. |
| `GET` | `/api/blogs/{blogId}/admin/posts/{postId}` | Read any post. |
| `POST` / `PUT` / `DELETE` | `/api/blogs/{blogId}/posts[/{postId}]` | Create, update, or delete a post. |
| `GET` | `/api/blogs/{blogId}/admin/images` | List image metadata. |
| `GET` | `/api/blogs/{blogId}/admin/images/{imageId}` | Read image metadata. |
| `GET` | `/api/blogs/{blogId}/admin/images/{imageId}/content` | Read image bytes, including unpublished images. |
| `POST` / `PUT` / `DELETE` | `/api/blogs/{blogId}/images[/{imageId}]` | Upload, update, or delete an image. |
| `GET` | `/api/blogs/{blogId}/admin/export` | Export JSON. |
| `POST` | `/api/blogs/{blogId}/admin/import` | Import JSON. |

Example post payload:

```json
{
  "title": "A post title",
  "mdPreview": "A short Markdown preview",
  "mdContent": "Full Markdown content",
  "showState": 1,
  "publishedAt": "2026-12-24T10:00:00Z",
  "order": 1000,
  "headerImageId": null,
  "postTags": ["travel", "notes"]
}
```

`showState` numeric values are `0` None, `1` Blog, `2` Menu, `3` BlogAndMenu, `6` LinkAndMenu, `8` Footer, `9` BlogAndFooter, and `12` LinkAndFooter. A header image must belong to the same blog. Image uploads use `multipart/form-data` fields `File`, `Name`, optional `ContentType`, optional `AltText`, and `IsPublished`.

Example public request:

```sh
curl 'http://localhost:8080/api/blogs' -H 'Accept: application/json'
```

## MCP

MCP uses Streamable HTTP at `/mcp`, for example `http://localhost:8080/mcp`. The server runs statelessly. MCP clients discover tools and resources using standard MCP methods.

| Tool | Purpose | Access |
| --- | --- | --- |
| `list_blogs` | List blog IDs and public metadata. | MCP enabled |
| `get_blog` | Read one blog. | MCP enabled |
| `list_posts`, `get_post`, `list_tags` | Read published posts and tags. | MCP enabled |
| `list_images`, `get_image` | Read image metadata/content. Unpublished images need admin access. | MCP enabled |
| `list_admin_posts` | List posts including drafts. | Administration |
| `update_blog` | Update title, description, CSS. | Administration |
| `create_post`, `update_post`, `delete_post` | Manage posts. | Administration |
| `upload_image`, `update_image`, `delete_image` | Manage images. | Administration |
| `export_blog`, `import_blog` | Export or import data. | Administration and matching ImportExport setting |

All blog-specific tools require a `blogId` argument. `export_blog` requires `EnableJsonExport`; `import_blog` requires `EnableJsonStringImport`. Certificate verification follows the import settings described in [Import, Export, and Sync](Import-Export-Concept.md).

### MCP resources

Direct resources are `blogengine://help` and `blogengine://blogs`. Blog-scoped resource templates are `blogengine://blogs/{blogId}`, `blogengine://blogs/{blogId}/posts/{postId}`, and `blogengine://blogs/{blogId}/images/{imageId}`. Draft posts and unpublished images are available only when administration is enabled.

The source's [REST and MCP reference](https://github.com/OnkelMato/BlogEngine/blob/main/docs/rest-and-mcp.md) tracks the integration implementation.
