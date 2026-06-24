# Hasnaa Portfolio

This repository contains the source for Hasnaa Hussein's portfolio site built with Eleventy and Netlify CMS.

Quick start (local):

1. Install dependencies:

```
npm install
```

2. Run dev server:

```
npm run dev
```

3. Build for production:

```
npm run build
```

Netlify deployment:

1. Create a new site on Netlify and connect this GitHub repo.
2. Set build command: `npm run build`, publish directory: `_site`.
3. Enable Identity and Git Gateway in Netlify settings.
4. Visit `https://<your-site>/.netlify/admin/` to log in and manage posts.

Notes:
- Posts are stored as Markdown files in `src/posts/`.
- Each post has a `lang` frontmatter (ar or en). The site provides `/` (Arabic) and `/en/` (English) listing pages.
