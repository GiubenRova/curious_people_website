# Curious People UK — The Screen

Static site for GitHub and Cloudflare Pages. Serve the repository root over HTTP (VS Code Live Server or `python3 -m http.server 8000`). Opening the HTML directly from Finder will not load JSON in most browsers.

## Add a film

1. Put images in `assets/images/` or a new `assets/films/<id>/` folder.
2. Duplicate the existing object in `films.json`, separating objects with a comma. Use a unique URL-friendly `id`, title, year and real image paths. Replace all copied content. Set `featured: true` to show it in the manually operated home carousel; set `featured: false` for catalog only. Set `published: false` to hide drafts everywhere. JSON order controls display order. No HTML changes needed.
3. Optional fields: duration, genre, type, country, language, status, poster, logline, synopsis, stills (array of image paths), trailer, video, sections (array of objects with title, text array and credits array of role/name objects), festivals and awards (arrays of strings). Empty optional media fields are hidden. Trailer/video accept YouTube, Vimeo, direct MP4/WebM/Ogg or a normal external link. Only use publicly authorised videos.
4. Commit and push. Your existing Cloudflare deployment should publish the changes. The direct URL for new films is `film.html?id=<id>`; the existing `saddled.html` route is retained. Overlay links also lead to direct film pages. No placeholder productions appear in the catalog.

## Add news

Add an object in `news.json` with `date` in YYYY-MM-DD format, `title` and `body`. News is sorted newest first.

## Deployment

Copy the contents of this folder into the existing repository, preserving its `.git` folder and existing Cloudflare settings. No build step is required. Check the preview before pushing. Fonts load from Google Fonts with local fallback. The two old placeholder film pages are retained as neutral links to the catalog. Original images are retained. Ko-fi is a direct link rather than a third-party widget.

## SEO and social previews

Public static pages have canonical URLs, Open Graph and Twitter Card metadata. The company preview uses the original social-preview.jpg; Saddled uses social-saddled.jpg. Both are 1200 × 630 JPEG. The sitemap lists the six public pages, preserving /saddled. Check all canonical URLs return HTTP 200 on your Cloudflare deployment, especially /saddled. The two old placeholder pages are noindex and excluded. For future films, add the public URL to sitemap.xml and create a static HTML entry point with film-specific metadata (or use server-rendered metadata) for reliable social previews; JavaScript alone is insufficient for many sharing crawlers. The generic film.html template is unchanged. Never store confidential drafts in public JSON.
