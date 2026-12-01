# gui-uxdoccom.github.io

The home page for my GitHub Pages sites: a single static page that lists my projects and links to where you can find me.

Live at [gui-uxdoccom.github.io](https://gui-uxdoccom.github.io/).

## What is here

- `index.html`: the page. Plain HTML and CSS with no build step. Its only script is Umami, which counts visits anonymously without cookies.
- `robots.txt`: tells search engines they may read every page, and where the sitemap is. It only works at the root of a domain, which is why it lives in this repo and covers the project sites too.
- `sitemap.xml`: the addresses of this page and each project site.
- `llms.txt`: a plain-text summary of the projects for AI tools.

## Adding a project

1. Add a list item to the "Projects" list in `index.html`, copying an existing one.
2. Add the project's address to `sitemap.xml` and a line to `llms.txt`.

## Running it locally

Open `index.html` in a browser. There is nothing to install, no Docker setup and no environment variables.

## Deploying

GitHub Pages publishes the `main` branch automatically, usually within a minute of a push. To undo a bad change, revert the commit and push again.
