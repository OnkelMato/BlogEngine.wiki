# Import, Export, and Sync

Import/export moves a `BlogExportModel` between Blog Engine instances. A full export contains blog metadata, posts, tags, and image bytes. Partial exports contain a post (plus its referenced images) or an image. Binary image data is encoded as base64 in JSON. Post and image GUIDs are preserved and used as identity during import.

Imports upsert matching IDs. A full import updates the blog title and description, then imports the posts and images present in the document. Records missing from the document are not deleted. The UI's **Clear Blog before Sync** option removes current posts and images before import; use it deliberately. Custom CSS is not present in the export format.

## Available formats

- **JSON**: plain export. Import may use a JSON text field or file when enabled. When `ValidateCertificates=true`, JSON must have a matching detached RSA SHA-256 signature.
- **JWT**: JSON is placed in a string payload and signed with RS256. Imports always verify the JWT using one of `JwtPublicCertificates`, even if `ValidateCertificates=false`.
- **Remote push**: creates a signed JWT and uploads it to the target import page. The source needs a matching private key; the target needs the corresponding trusted public certificate and JWT import enabled.
- **Remote pull**: the target requests JSON from the source's `/Export?formType=jsonSync&secret=...` endpoint. The source requires `EnableBlogExportSync` and the shared secret; target UI requires `EnableBlogImportSync`.

Settings and defaults are listed in [Configuration Settings](Configuration-Settings.md). JSON/JWT feature flags are independent. REST/MCP import and export also require administration enabled and their corresponding JSON flags.

## Signature behavior

The public certificate configured on the receiving instance must match the private signer. These are content-signing certificates, not HTTPS certificates. A public CA chain is not needed because trust is established by explicitly listing certificates in `JwtPublicCertificates`.

For signed JSON, the signature is base64 RSA SHA-256 with PKCS#1 v1.5 padding over the exact UTF-8 bytes of the JSON text. Whitespace or line ending changes invalidate it. Sign and transfer the file without editing it:

```powershell
.\certs\SignExport.ps1 `
  -certpath .\blog-export.crt `
  -certkeypath .\blog-export.key `
  -path .\blog-export.json
```

Or create a keypair for content signing:

```sh
openssl genrsa -out blog-export.key 3072
openssl req -new -x509 \
  -key blog-export.key \
  -out blog-export.crt \
  -days 3650 \
  -subj '/CN=Blog Engine export signer'
```

Keep the private key only on the trusted signing/export system. Mount key and certificate as secrets or read-only files; do not use sample key material from the repository in production.

## Important implementation notes

- Import/export pages are governed by `ImportExport:*` and are not protected by `Blog:AllowAdministration`. Protect any enabled path at a trusted network boundary.
- The current JSON file import handler validates bound text fields rather than the uploaded file contents. For signed JSON, use JSON text import or the REST/MCP JSON import route.
- Remote pull currently accepts any TLS server certificate, regardless of `ValidateCertificates`, and places the shared secret in the URL query string. Use pull only between trusted instances on a protected network.
- Push validates the remote TLS certificate only when `ValidateCertificates=true`.
- The shipped defaults enable JWT import but disable all JSON import/export and JWT export. JWT import still requires a public certificate.

For the API request shape, signing details, and transfer diagrams, see the project [Import/export documentation](https://github.com/OnkelMato/BlogEngine/blob/main/docs/import-export.md). The export model is in `src/OnkelMato.BlogEngine.Core/Repository/Model/BlogExportModel.cs`.
