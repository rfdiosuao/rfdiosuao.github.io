<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

# Yuhang's Personal Website 🚀

A responsive personal portal with a profile homepage, Markdown blog, downloadable resource center, administrator interface, Supabase synchronization, and background audio.

## Features

- Responsive profile homepage for desktop, tablet, and mobile
- Markdown-based public blog
- Searchable resource center with downloads
- Hidden `/admin` entry for article and resource management
- Supabase-backed synchronization across devices
- Optional background music player

## Technology

- HTML5, CSS Grid/Flexbox, and modern JavaScript
- Supabase/PostgreSQL
- Marked.js for Markdown rendering
- Font Awesome icons
- GitHub Pages hosting

## Deploy

1. Fork or clone the repository.
2. Enable GitHub Pages from the `main` branch in **Settings → Pages**.
3. Create a Supabase project and apply the repository's table schema.
4. Open `/admin`, configure the project URL and public anon key, and verify read/write policies.

Treat the administrator interface and database policies as security boundaries. Never embed service-role keys or other privileged credentials in a client-side site.

## Layout

```text
admin/       administrator entry
images/      static images
music/       background audio
index.html   page structure
script.js    application and database logic
styles.css   visual system and responsive layout
```

## License

The original README declares MIT licensing. Add or verify a repository license file before redistribution.
