# Lasting Media WordPress Snapshot

This folder contains a public-facing snapshot of `lastingmedia.com` for redesign reference.

## What Is Included

- `api/root.json` - WordPress REST API root response.
- `api/pages.json` - Public page records exposed by WordPress.
- `api/posts.json` - Public post records exposed by WordPress.
- `api/media-page-1.json` and `api/media-page-2.json` - Public media library metadata.
- `static/index.html` - Rendered homepage HTML.
- `static/pages/` - Rendered HTML for 36 public pages.
- `static/posts/` - Rendered HTML for 7 public posts.
- `static/media/` - 152 public media originals downloaded from WordPress.
- `page-inventory.tsv` - Quick page inventory.
- `post-inventory.tsv` - Quick post inventory.
- `media-inventory.tsv` - Quick media inventory with source URLs.

## WordPress / Elementor Notes

This is not a full WordPress theme, plugin, or Elementor export. A public crawl can only retrieve browser-facing output: rendered HTML, public REST API content, and public media files.

To recreate or migrate the live Elementor site exactly, we would need one of these:

- A WordPress admin export.
- Elementor page/template exports.
- A full site backup from the host.
- SFTP/SSH access to the WordPress installation.

For the redesign, this snapshot is enough to inventory content, pull current imagery/logos/video assets, and understand the existing page structure before building a modern replacement.
