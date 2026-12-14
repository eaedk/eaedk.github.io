# eaedk.github.io

Personal site of Esaïe Alain-Emmanuel KOUPOH, served by GitHub Pages (Jekyll): https://eaedk.github.io

- `index.html`: the home page (profile, selected work, expertise, teaching, open source, competitions, writing, news, videos, credentials, contact).
- `_posts/`: articles, listed on `/blog.html` (`_pages/blog.html`) and in `/feed.xml`; layout `_layouts/post.html`.
- `assets/home/`: shared stylesheet, portrait and icons.
- `_layouts/page.html`: layout for inner pages; `_layouts/redirect.html` for moved addresses.
- `_pages/privacy-policy.html`, `_pages/terms-of-service.html`: policies of the data354 WhatsApp assistant. Their URLs must not change.
- `_pages/about.html`, `tags.html`: redirect to the home page; `archive.html` redirects to `/blog.html`. `404.html`: page for removed addresses.

Local preview: `bundle exec jekyll serve` (Ruby 3 and Jekyll).
