# Global preferences

## XAMPP / Apache `.htaccess` (avoid 500 errors)

When creating `.htaccess` for XAMPP/Apache projects, **wrap every module-dependent directive in an `<IfModule>` guard** so a missing module can never 500 the whole site:

- `RewriteEngine` / `RewriteRule` → `<IfModule mod_rewrite.c> … </IfModule>` (this is the most common cause of "Internal Server Error" on XAMPP — `mod_rewrite` is sometimes disabled).
- `Header set …` → `<IfModule mod_headers.c>`
- `ExpiresByType …` → `<IfModule mod_expires.c>`
- `AddOutputFilterByType` (deflate) → `<IfModule mod_deflate.c>`

**Never put `<Directory>` in an `.htaccess`** — it's only valid in server/vhost config and will itself cause a 500. To protect a folder, drop an `.htaccess` *inside* that folder with `Require all denied` (Apache 2.4) instead.

Only truly always-safe directives (e.g. `DirectoryIndex`) may be left unguarded.
