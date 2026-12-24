# Administration and Content

Administration is provided by Razor Pages in the `OnkelMato.BlogEngine` project and composed by the runnable `OnkelMato.BlogEngine.Web` project. Set `Blog:AllowAdministration=true` to expose editing links and enable post, image, and blog management features. The app does not provide user accounts or role-based access control; protect this setting at a trusted network boundary.

## Posts

A post has a title, Markdown preview, optional Markdown body, publication timestamp, ordering value, optional header image, tags, and a display state. The public index renders the preview as HTML. The post page renders the full body as HTML using Markdig. Posts are ordered by `Order`, then by newest `PublishedAt` first.

The post administration pages support listing, creating, viewing, editing, and deleting posts. Draft posts use the `None` state. Public listing and detail pages hide drafts; when administration is enabled, the website can show a draft in its post detail view.

### Display states

| State | Where it appears |
| --- | --- |
| `None` | Draft / not published |
| `Blog` | Blog index |
| `Menu` | Navigation menu |
| `Footer` | Footer |
| `BlogAndMenu` | Blog index and menu |
| `BlogAndFooter` | Blog index and footer |
| `LinkAndMenu` | Menu link |
| `LinkAndFooter` | Footer link |

The `Link` bit is reserved for use in combination. State values are bit flags stored as `0`, `1`, `2`, `8`, `3`, `9`, `6`, and `12` respectively. The public REST API accepts these numeric values.

Tags are attached to posts. The index can be filtered by tag, and the REST/MCP read interfaces expose tags from published blog posts.

## Images

Images are stored as bytes in the database with a name, media type, optional alt text, publication state, and timestamps. The image administration pages support upload, editing metadata, inspection, and deletion. Newly uploaded images default to unpublished. Public image routes hide unpublished images; admin routes can access them. A post can reference a header image belonging to the same blog.

## Blog settings and multiple blogs

Blog administration includes listing and editing blog metadata (title, description, and custom CSS). Creation and deletion have separate controls: `Blog:AllowBlogCreation` and `Blog:AllowBlogDeletion`. The selected site blog is controlled by `Blog:BlogUniqueId`, or by the session-based selector when `Blog:EnableBlogSelection` is enabled. REST/MCP always identify a blog in their URL or tool argument.

## Public website behavior

- The home page shows published blog posts and supports pagination and a tag filter.
- Post URLs use the SEO-friendly route `/Post/{titleStub}/{id}`.
- Menu and footer entries are based on the display state and order.
- RSS is enabled by default through `Blog:EnableRssFeed`; it emits up to 25 recent published posts with Markdown converted to HTML.
- Blog description and custom CSS are part of blog metadata. Custom CSS is not included in import/export documents.

For programmatic content management, see [REST API and MCP](REST-API-and-MCP.md). For moving content between instances, see [Import, Export, and Sync](Import-Export-Concept.md).
